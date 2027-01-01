# ai-review-hub

A shared GitHub Actions workflow by [Dreath22](https://github.com/Dreath22) that reviews code changes with AI.

Any repository can call this workflow with a few lines of YAML. The review setup lives in this repo, so one change here applies to all repositories that use it.

## Contents

| File | What it does |
| --- | --- |
| [.github/workflows/reusable-review.yml](./.github/workflows/reusable-review.yml) | The shared workflow. It checks changes for secrets, then runs the AI reviewer. |
| [.pr_agent.toml](./.pr_agent.toml) | The reviewer config: model, fallback models, and review options. |
| [.github/workflows/ai-review.yml](./.github/workflows/ai-review.yml) | The caller workflow for this repo. It is also a copy-ready example for other repos. |

## What it does

1. **Secret scan.** On a push or pull request, the workflow gets the added lines and fails if they look like a secret. It looks for these patterns:
   - Google API keys (`AIza...`)
   - OpenAI keys (`sk-...`)
   - GitHub tokens (`ghp_...`)
   - Private keys (`-----BEGIN ... PRIVATE KEY-----`)

   The scan fails closed: if a ref cannot be fetched or the diff fails, the gate fails.
2. **AI review.** If the scan passes, the workflow runs [PR-Agent](https://github.com/qodo-ai/pr-agent) with the config from this repo. PR-Agent posts its review as a comment on the pull request. The workflow loads `.pr_agent.toml` from this repo as an extra config, and it ignores `.pr_agent.toml` files in the reviewed repository, so a pull request cannot change the reviewer's model or settings. Push events run the secret scan only; they do not run the AI review.
3. **Model fallback.** The reviewer tries Gemini first, then the fallback list in `.pr_agent.toml`:
   - `gemini/gemini-3.5-flash`
   - `gemini/gemini-3.5-flash-lite`
   - OpenRouter `:free` models from providers that do not train on your data (only if `OPENROUTER_API_KEY` is set)

   If a model is rate-limited or has an error, the next model in the list is used.
4. **Unsupported events.** Callers that use `pull_request_target` or another event outside `pull_request`, `push`, and `issue_comment` fail with a clear error.

## Setup in your repo

1. Add the API keys as repository secrets. Go to **Settings > Secrets and variables > Actions > New repository secret**.
   - `GEMINI_API_KEY`: for the primary Gemini models. Get one from [Google AI Studio](https://aistudio.google.com/apikey).
   - `OPENROUTER_API_KEY`: for the fallback models. Get one from [OpenRouter](https://openrouter.ai/keys). This is optional. When you set it, code diffs can be sent to the listed third-party free-tier providers. Only set it if your policy allows that.
   - You can add both, or only one.
2. Add a caller workflow at `.github/workflows/ai-review.yml` in your repo:

```yaml
name: AI Review
on:
  push:
    paths-ignore:
      - '.github/**'
      - '**.md'
  pull_request:
    types: [opened, reopened, ready_for_review, synchronize]
  issue_comment:
    types: [created]
permissions:
  issues: write
  pull-requests: write
  contents: read
jobs:
  review:
    uses: Dreath22/ai-review-hub/.github/workflows/reusable-review.yml@main
    secrets: inherit
```

3. Commit and push the workflow file. The next matching push, pull request, or PR comment starts a review.

If you do not want the workflow to run on pushes, remove the `push:` block. If you want to skip some paths, edit `paths-ignore`.

## When the review runs

| Event | AI review runs when |
| --- | --- |
| Pull request | The PR is opened, reopened, or marked ready for review, and the PR comes from the same repository |
| New commits on a PR | The PR gets a new commit (`synchronize`), and the PR comes from the same repository |
| Push | Never. The workflow runs the secret scan only |
| PR comment | Someone comments on a pull request |

The workflow skips the AI step in these cases:

- The sender is a bot.
- A pull request comes from a fork. The workflow needs no secret to scan, but the automatic AI step is skipped for forks so that repository secrets are not exposed.
- The event is not `pull_request`, `push`, or `issue_comment`. These events fail with an error. `pull_request_target` is rejected on purpose.

The secret scan runs on pushes and pull requests, including fork pull requests. If the scan fails, the workflow stops and the AI step does not run.

## Secrets and permissions

| Secret | Needed for | Required |
| --- | --- | --- |
| `GEMINI_API_KEY` | Gemini models | No |
| `OPENROUTER_API_KEY` | OpenRouter fallback models | No |

- The caller workflow uses `secrets: inherit` to pass its repository secrets to the shared workflow.
- The caller workflow must give `issues: write`, `pull-requests: write`, and `contents: read`. The reviewer uses `GITHUB_TOKEN` from the caller to post comments. Inside the shared workflow, the secret scan job gets only `contents: read`, and the review job gets only the permissions it needs.
- If the AI step fails (for example, if both API keys are missing), the workflow fails. Check the step log for the reason.
- The secret scan only matches a few common key patterns. It does not replace a full secret scanner.

## Review settings

`.pr_agent.toml` controls the review for every repo that calls this workflow:

- `model`: the first model to try.
- `fallback_models`: the list of models to try after a rate limit or provider error. The workflow removes the `openrouter/...` entries when `OPENROUTER_API_KEY` is not set.
- `verbosity_level`: how much detail the review shows. The current value is `1`.
- `use_repo_settings_file` and `use_global_settings_file`: both `false`, so only this hub config controls the reviewer.
- `repo_context_files` and `repo_context_from_default_branch`: read instruction files (`AGENTS.md`, `CLAUDE.md`) from the default branch, not from the pull request.
- `[github_action_config]`: runs the review on `opened`, `reopened`, `ready_for_review`, and on `synchronize` (new commits) with `/review`.
- `[pr_reviewer]`: score review and security review are on, tests review is off.
- `[pr_code_suggestions]`: `num_code_suggestions_per_chunk` is `4`.

## Folder layout

```
ai-review-hub/
├── README.md
├── .pr_agent.toml                    <- reviewer config used by all callers
└── .github/
    └── workflows/
        ├── ai-review.yml             <- example caller, used by this repo
        └── reusable-review.yml       <- shared workflow called by other repos
```

## Update the workflow

1. Edit the files in this repo and push to `main`.
2. Callers use `@main`, so the next run in each repo uses the new version. No change is needed in the caller repos.

## Notes

- The shared workflow pins PR-Agent to a fixed commit for stability.
- Reviews are posted with the caller repo's `GITHUB_TOKEN`, so no extra GitHub token is needed.
- Fork pull requests get the secret scan but not the automatic AI review.
