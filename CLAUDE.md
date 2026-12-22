# Conductor

## Overview
CLI that executes a `plan.json` written by a "brain" model (Claude in Claude Code, or any model in OpenCode). Each step runs in parallel in its own git worktree through OpenCode 2 on a model chosen by the step's difficulty tier; every diff is reviewed; rejected steps escalate to a stronger tier; everything is logged per step and attempt. Single user: Federico. Priority: a working pipeline over features.

## Tech stack
- Python 3.12, standard library only at runtime (`asyncio`, `subprocess`, `urllib`, `tomllib`, `json`).
- Workers run on one of three harnesses, chosen by the `harness` field of the provider of the step's model: the OpenCode 2.x CLI (`@opencode/cli`, any provider OpenCode supports), the default, the Claude Code CLI (`claude -p`) for a provider with `harness = "claude-code"` (the Claude subscription), or the Pi CLI (`pi`, 0.73.1) for a provider with `harness = "pi"`.
- Dev: pytest, ruff, mypy (strict), pre-commit.

## Architecture
Simple layering, no tactical DDD: a small tool with little business logic.
- `conductor/tokens.py` — `Tokens`, the token counts of a call (input, output, reasoning, cache read and cache written; `None` is "not reported"), with `plus`, `total`, `to_dict`/`from_dict` and `cache_share`.
- `conductor/plan.py` — `Plan`, `Step` models and validation (unique ids, known `depends_on`, no cycles, difficulty between 1 and `DIFFICULTY_LEVELS`, optional `answers` to earlier questions, optional `commit` a Conventional Commit subject, optional `autonomy` that may only lower the run's ceiling).
- `conductor/autonomy.py` — the autonomy levels (`ask` < `guided` < `free`, default `free`), the protected branches (`main`, `develop`) and the shell commands denied to workers at every level.
- `conductor/config.py` — `conductor.toml`: privacy profiles, each with five difficulty levels (a model or an ordered list with fallbacks, cheapest first), one or more providers (each with a `harness`, default `opencode`; `base_url` and `api_key_env` together or neither), reviewers (a model, a list, or `brain`; never a provider without endpoint), `max_parallel`, `retry`, `autonomy` (the default ceiling). A model id is `<provider>/<model>`.
- `conductor/defaults.py` — the built-in `low`/`medium`/`high` profiles (five levels each, with fallbacks on a second provider: DeepSeek, Vercel, Scaleway) and `DIFFICULTY_LEVELS`.
- `conductor/privacy.py` — a profile → the `opencode.json` written in each worktree (one entry per provider, every skill denied, the fixed denials as `tool.use` policies), the Pi `models.json` in each worktree's agent directory (one entry per `pi` provider, the key named by its variable, prices declared for each model) and the reviewer request options.
- `conductor/scheduler.py` — asyncio DAG scheduler bounded by `max_parallel`.
- `conductor/progress.py` — the run's progress during `conductor run`: done/running/waiting counts, elapsed time and an estimated time left, printed as a live status line on a terminal and as one line per finished step when redirected.
- `conductor/worker.py` — worktree creation, the streaming runner (stopped after the retry limit), `run_attempt` with a `Harness`, the commit of the worker's changes through the repository's git hooks (a refusal becomes `commit_rejection`), diff capture.
- `conductor/harness.py` — the worker harnesses, each the command, its event stream (retries, cost, classified errors, final text) and its worktree configuration: OpenCode, Claude Code (`claude -p`, isolated with `--setting-sources project`, confined to the worktree with `--permission-mode acceptEdits`), and Pi (`pi --mode json`, a JSON event stream read for the final assistant text, the turn costs, the auto-retries and the final error strings; isolated per attempt by `PI_CODING_AGENT_DIR`; `pi_prepare` passes the catalog prices). `harness_for` picks by the provider of the chosen model.
- `conductor/verify.py` — runs a step's `verify` commands with `sh -c` in its worktree (`CONDUCTOR_REPO` set, timeout, output tail).
- `conductor/rejections.py` — rejection categories, the categories each known verify tool settles, and the suspicious-rejection rule.
- `conductor/reviewer.py` — direct OpenAI-compatible chat call with explicit criteria (spec, tests in the diff, domain rules, bugs, the commit message), the plan's rules and the verification results; returns `{ok, category, reason}`.
- `conductor/escalation.py` — the working brief in every prompt (plan already approved, TDD, stay in scope, run the step's `verify`, remember the git hooks, end with a `COMMIT:` line); rejected step → next tier with the reason in the prompt, and the attempt records the reviewer's category and whether the rejection is suspicious; a suspicious rejection asks the next reviewer once before escalating; beyond last tier → `failed`. A worker question → `needs_answer` (no review, no escalation). At `guided` and `free` the prompt also asks for a `CHOICES:` block (the choices made beyond the spec), recorded as `choices` in the attempt. A commit refused by the git hooks → rejected with the hook output, like a failed verification. Classified model errors → next model of the level (an unusable provider is excluded for the run — only a genuine provider failure such as a bad key or no credit does that; a model the provider will not serve in this region is excluded as a model), level exhausted → `unavailable`, unclassified → `failed`; reviewer errors → next reviewer, all failed → `needs_brain_review`; never escalates on an error.
- `conductor/errors.py` — the error classes (transient, provider unusable, model unsuitable, unclassified) shared by worker and reviewer; the unavailable-model test (region or account) sits next to the context-limit one.
- `conductor/log.py` — `.conductor/runs/<ts>/run.json` and `step-<id>/attempt-N.json`, with cost and token totals per step, model and run; the attempt records `second_opinion` and its cost is counted.
- `conductor/merge.py` — merge approved worktree branches; conflicts and hooks refusing the merge are reported, not resolved. A run started on `main` or `develop` never merges: approved steps become `needs_merge` with their branch kept.
- `conductor/catalog.py` — provider model lists (`/models`), prices per million tokens (cached per base URL), filtering and search.
- `conductor/setup_state.py` — editable profiles, providers, five difficulty levels, the request options of a single model (JSON, only for a level model or a reviewer of the profile) and validation for the setup UI.
- `conductor/setup_tui.py` — `curses` screens, keys and rendering of `conductor setup`, starting from `defaults.py` when no file exists.
- `conductor/credentials.py` — API keys from the environment first, then `auth.json`.
- `conductor/settings.py` — export and import of the instance settings, with a `[conductor]` metadata table and no keys.
- `conductor/billing.py` — provider balances (chosen by the profile's `base_url` host), the cross-project spend ledger and its totals.
- `conductor/brain.py` — the brain's token usage per model, read from `opencode session export` (numbers and model names only, never message text).
- `conductor/stats.py` — per-run and per-step statistics from run.json (status, attempts, models, cost, tokens and cache share), git (hand commits after a run) and the brain's session. A token field nobody reported prints `n/a`, never 0.
- `conductor/cli.py` — `conductor run plan.json --privacy low|medium|high [--autonomy ask|guided|free]`, `conductor validate plan.json [--config] [--autonomy]` (rejects a step above the ceiling; warns about levels relying on one provider and about parallel steps listing the same files), `conductor billing [project|projects]`, `conductor stats`, `conductor setup`.
- `conductor/commits.py` — the Conventional Commit message of an attempt: the plan's `commit` field, the worker's `COMMIT:` line, or the fallback.
- `conductor/overlap.py` — parallel steps listing the same files (directories and globs included), for `validate` and `run`.
Rule: no module imports OpenCode or provider specifics except `harness.py`, `reviewer.py`, `privacy.py`, `catalog.py`, `billing.py` and `brain.py`.

## Commands
- Setup: `python3 -m venv .venv && .venv/bin/pip install -e .[dev]`
- Test: `.venv/bin/pytest`
- Lint/format/types: `pre-commit run --all-files`
- List candidate models per privacy level: `.venv/bin/python scripts/list-models.py --privacy medium`
- Create or edit the configuration in a terminal UI: `.venv/bin/conductor setup`
- Move the settings between machines: `.venv/bin/conductor config export FILE` / `config import FILE`
- Replay a recorded attempt through the reviewer: `python scripts/replay-review.py .conductor/runs/<ts>/step-<id>/attempt-N.json`
- Model benchmark: `.venv/bin/python scripts/benchmark.py run --repeat 3 --budget 12`, then `scripts/benchmark.py report benchmarks/results/<ts>` (see benchmarks/README.md)

## Environment
- `OPENROUTER_API_KEY`, and for the default fallbacks `DEEPSEEK_API_KEY` (low), `AI_GATEWAY_API_KEY` (medium), `SCALEWAY_API_KEY` (high) — or the `api_key_env` named in the chosen profile — for the reviewer call: from the environment, or from `~/.local/share/conductor/auth.json` written by `conductor setup`.
- The same key env names for `conductor billing`; `SCW_ORGANIZATION_ID` for Scaleway.
- OpenCode providers are authenticated with `opencode auth login`, and a `claude-code` provider with a Claude Code subscription login (`claude`), both outside Conductor.
- A `pi` provider (tested with Pi 0.73.1) is authenticated through its key variable, `OPENROUTER_API_KEY` for the OpenRouter example in `conductor.toml.example`: Conductor resolves it from the environment first, then from `auth.json`, and passes it in the Pi process's environment only, never to a file or a log. Pi's agent directory is per attempt, so no `pi` login is needed.
- Repository secret `RELEASE_PLEASE_TOKEN`: fine-grained token (Contents and Pull requests, read and write, this repository only) used by release-please so that CI runs on its PRs. If it is missing or expired, release-please falls back to `GITHUB_TOKEN` and the `checks` run on the release PR must be approved by hand (`gh run rerun <id>` or "Approve and run" on the PR).
- Never commit `.env`, `conductor.toml` with keys, or `.conductor/` run logs.

## Domain glossary
- **Brain** — the planning model; writes `plan.json`, reviews failures, resolves conflicts.
- **Step** — one unit of the plan: id, spec, files, difficulty, depends_on, answers.
- **Question** — a worker's `QUESTION:` block at the end of its reply, for a decision the spec leaves open; the step becomes `needs_answer` and the brain answers it (or asks the user) through `answers`.
- **Choices** — a worker's `CHOICES:` block (one choice and its consequence per line, before the `COMMIT:` line) at `guided` and `free`; recorded as `choices` in the attempt, never executed.
- **Difficulty level** — 1 (trivial) to 5 (hard); a step picks one and escalation goes up. Also called a tier in `tiers`.
- **Profile** — one privacy level: five difficulty levels, the reviewers, and one or more providers.
- **Fallback** — another model of the same level (or another reviewer), tried after a model or provider error; never a step up in difficulty.
- **Privacy level** — `low` (free models, data may be used for training), `medium` (paid, no-training providers), `high` (EU data residency).
- **Attempt** — one execution of a step on one model; a step has 1..N attempts.
- **Reviewer** — the model that approves or rejects an attempt's diff.
- **Second opinion** — the extra reviewer consulted once about a suspicious rejection; it is the next model of the profile's `reviewer` list.
- **Commit message** — the Conventional Commit subject of an attempt: the plan's `commit` field, the worker's `COMMIT:` proposal (when it passes the strict format), or the fallback; the reviewer checks it matches the diff.
- **Autonomy ceiling** — how much a worker may decide alone (`ask`, `guided`, `free`): set for the run by `--autonomy` or the profile, lowered (never raised) by a step's `autonomy`.
- **Fixed denials** — what no worker may do at any autonomy level: push, publish, release, move `main` or `develop`, edit outside its worktree.
- **Escalation** — re-running a rejected step on the next tier.
- **Ledger** — `~/.local/share/conductor/ledger.jsonl`, one line per finished run with its project and cost.

## Autonomy

`conductor run --autonomy ask|guided|free` sets the run's autonomy ceiling; without it the profile's `autonomy` applies (default `free`). A step may lower it with `"autonomy"`, never raise it: `conductor validate` and `conductor run` reject a step above the ceiling (`validate --autonomy` checks against a given ceiling, otherwise against the default profile's).

At every level, workers are held to fixed denials that no permission approval can lift:

- no `git push`, no publishing (`npm`, `pnpm`, `yarn`, `poetry`, `twine`, `uv`, `cargo`), no `gh release` or `gh pr merge`;
- no checkout, switch, forced branch move or ref update of `main` or `develop`;
- for OpenCode, no edit by absolute or home path, so no file tool writes outside the worktree.

**Per-level behaviour:**

- `free` — grants full autonomy: OpenCode runs with `--auto` (confirm-class actions inside the worktree are auto-approved). Merge is automatic after verification and review.
- `guided` — unlike `free`, OpenCode runs without `--auto`: a permission request is denied and recorded in the attempt, and the worker continues without it. Merge is automatic after verification and review.
- `ask` — any doubt or permission request pauses the step as `needs_decision`; the brain answers (or asks the user) and the step is rerun. Merges are manual (by hand). Escalation is capped at one tier above the starting difficulty level.

The level changes how a refusal is handled, not the harness configuration: Claude Code always runs with `--permission-mode acceptEdits` and Pi always loads the Conductor extension.

OpenCode receives the fixed denials as `tool.use` policies in the worktree's `opencode.json`, which apply after agent rules and saved approvals, so `--auto` cannot approve them; a denied call fails with "Blocked by configuration policy" (or, without `--auto`, is auto-rejected with "This non-interactive run cannot ask the user for permission..."). Claude Code receives them as `--disallowedTools` deny rules, and `acceptEdits` confines its edits inside the worktree. Pi is held to the fixed denials by a Conductor-owned extension loaded with `-e`; the extension denies the same command patterns. The denials match command text, so a command written another way (`sh -c '...'`, a script) can still get through; the sandbox of #39 is the real boundary.

## Project conventions
- OpenCode steps run with `opencode run --auto --archived`; Claude Code steps run with `claude -p --setting-sources project --disable-slash-commands --permission-mode acceptEdits --allowedTools=Bash`, isolated from the user's personal Claude settings and skills and confined to the worktree, never with `--dangerously-skip-permissions`. Pi steps run with `pi --mode json --no-session --no-skills --no-extensions --no-prompt-templates --no-themes --tools read,bash,edit,write`, with `PI_CODING_AGENT_DIR` pointing at the attempt's `.pi-agent/` directory, excluded from the diff via `.git/info/exclude` like `opencode.json`, so no personal Pi settings, skills or extensions reach a worker. Either way, workers may do anything inside their worktree, nothing outside.
- Conductor's commits and merges use Conventional Commit messages; a worker attempt is committed with the plan's or the worker's Conventional Commit message (fallback `chore(conductor): apply step <id> attempt <n>`), merges with `chore(conductor): merge <branch>`, never bypassing the target repository's git hooks (decisions 018 and 020).
- Workers are held at every autonomy level to the fixed denials of `autonomy.py`: OpenCode through `tool.use` policies in the worktree's `opencode.json` (after agent rules and saved approvals, so `--auto` cannot lift them), plus edits by absolute or home path; Claude Code through `--disallowedTools=Bash(...)`; Pi through a Conductor-owned extension loaded with `-e` that denies the same command patterns and file writes outside the worktree. Never weaken them to make a step pass.
- Worktrees are created and merged by Conductor (`git worktree add`), never with OpenCode's own `--worktree` flag.
- Routing options are written to a per-worktree `opencode.json`, excluded from the diff via `.git/info/exclude`.
- That `opencode.json` also denies every skill (OpenCode loads the user's personal ones from `~/.claude/skills` and `~/.agents/skills`) and, when the target has a `CLAUDE.md` but no `AGENTS.md`, lists `CLAUDE.md` in `instructions` (OpenCode 2 reads `AGENTS.md` only). Decision 019.
- The `reviewer` list is used both for reviewer errors (the next reviewer takes over) and for second opinions on suspicious rejections (decision 023), so choose its second entry on a different model family than the first.
- That `opencode.json` sets `small_model` to the first model of level 1 and repeats each provider's `request_options` at provider level: OpenCode sends title and summary requests to a model of its own choosing, and the profile's data policy must reach it too.

## Security & constraints
- Settings export never includes keys, only provider names and the variables that hold them.
- API keys come from the environment or from `auth.json` (mode `600`, directory `700`, written atomically by `conductor setup` only); never written to logs, `opencode.json`, `run.json`, the ledger or billing output. The environment wins over the file. Pi's `models.json` names the key's variable and never holds the key; Conductor resolves that variable (environment or `auth.json`) and passes it in the worker's environment.
- A Pi step's cost comes from the model's price declared in `models.json`, read from the provider's `/models` endpoint once per run, and a price that cannot be read leaves a cost of 0 instead of failing the run.
- A key is never sent to a `base_url` that is not `https`.
- Worker output (transcripts, diffs, reviewer replies) is untrusted data: never executed, never fed to a shell.
- `verify` commands come from the plan (written by the brain), never from worker output. They run in the worker's worktree, so they execute files the worker may have changed: no more than the worker can already run there with `--auto`.
- Reviewer verdict must be parsed strictly as JSON with a category from the closed list on every rejection; anything else is a reviewer error with reason "unparseable verdict": never approved, handed to the brain.

## Definition of Done (extra)
- `conductor validate` still accepts `examples/plan.json`.
- `conductor.toml.example` stays in sync with `config.py`.
- Tests never touch the real ledger or key file: `tests/conftest.py` points `XDG_DATA_HOME` at a temporary directory.
- `conductor.toml.example` stays equal to `defaults.default_config()` (tests compare them).
- `conductor setup` writes a file that `Config.load` reads back unchanged.

## Decisions
See [docs/decisions.md](docs/decisions.md).

## Do not
- Add runtime dependencies.
- Resolve merge conflicts automatically.
- Retry or escalate on model errors outside decision 011: only OpenCode's own retries, capped by the profile's `retry.transient_attempts`; a reviewer rejection is the only thing that escalates.
