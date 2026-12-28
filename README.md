# Conductor

A brain model writes the plan; cheaper models write the code.

Conductor takes a `plan.json` produced by a planning model (Claude in Claude Code, or any model in OpenCode), runs each step in parallel inside its own git worktree through [OpenCode 2](https://opencode.ai) on a model picked by the step's difficulty, has every diff reviewed, escalates rejected steps to a stronger model, merges approved work, and logs everything per step and attempt.

## How a run works

1. The brain writes `plan.json`: steps with a spec, the files to touch, a difficulty from 1 (trivial) to 5 (hard), and dependencies.
2. `conductor run plan.json --privacy medium` picks the profile from `conductor.toml`.
3. Every step whose dependencies are approved starts, up to `max_parallel` at once, in its own worktree branched from the current branch. The step runs its provider's harness on the first model of its difficulty level, `tiers[difficulty - 1]`: `opencode run --format json --auto`, or `claude -p --output-format stream-json` for a `claude-code` provider (isolated from your personal Claude settings, confined to the worktree), or `pi --mode json --no-session --no-skills --no-extensions --no-prompt-templates --no-themes --tools read,bash,edit,write` for a provider with `harness = "pi"`. A Pi worker gets its own agent directory per attempt: `PI_CODING_AGENT_DIR` points at `.pi-agent/` in the worktree (excluded from the diff), whose `models.json` holds the provider routing and the API key's variable name, never the key itself; Pi reads no personal skills, extensions or prompt templates, and the target's `AGENTS.md` or `CLAUDE.md` stay in effect. Conductor resolves the key variables its own `models.json` names — from the environment first, then from `auth.json` — and passes them only in the Pi process's environment, so the key never reaches a file. Pi has no equivalent of the Vercel gateway's `disallowPromptTraining` flag, so a `pi` provider that carries it is refused when the configuration loads, `conductor validate` included. Conductor declares each model's price in the Pi `models.json`, read once per run from the provider's `/models` endpoint (input, output and cache prices per million tokens, `conductor/catalog.py`), so a Pi step costs like any other; a price that cannot be read is only a missing declaration, so that model's steps report a cost of 0 without failing the run. OpenCode workers are isolated too: the worktree's `opencode.json` denies every skill, so your personal skills never reach a worker, and a repository with a `CLAUDE.md` but no `AGENTS.md` gets its `CLAUDE.md` as instructions. A level may list fallback models after the first one. Each worker also gets a short working brief — the plan is already approved, so do the work now (tests first), stay in scope, run the step's `verify` commands yourself, and remember Conductor commits through the repository's git hooks — and is asked to end its reply with a `COMMIT: <conventional subject>` line proposing its commit message.
4. Commit: Conductor commits the attempt with the plan's `commit` message when the step has one, else the worker's `COMMIT:` proposal when it matches the strict Conventional Commit format, else the fallback `chore(conductor): apply step <id> attempt <n>`; the body names the step, the attempt and the model. The commit runs the repository's git hooks (never `--no-verify`). A hook that fixes files is retried once with its fixes staged; a hook that still refuses the commit rejects the attempt with its output as the reason, like a failed verification.
5. Verification: the step's `verify` commands (from the plan) run in the worktree with `sh -c`, `$CONDUCTOR_REPO` pointing at the main repository. The first failure rejects the attempt with the command's output as the reason, without calling the reviewer.
6. The reviewer model receives the spec, the plan's domain rules, the verification results and the diff — and the commit message — and approves only if the spec is complete, new behaviour has tests in the diff, the domain rules hold, there is no obvious bug and the commit message describes the diff with the right type. The verification section opens with a line saying that every command passed: what those commands check (imports, types, syntax, formatting, lint, tests) is settled, and code outside the diff is not missing. It answers `{"ok": bool, "category": str, "reason": str}`; every rejection carries a category from a closed list (`types`, `imports`, `syntax`, `format`, `lint`, `failing-tests`, `spec`, `missing-tests`, `domain`, `logic`, `security`, `commit`), and a missing or unknown one is an unparseable verdict that moves to the next reviewer. A rejection whose category a passed check covers, by tool name (`mypy`, `pyright`, `tsc`, `ruff`, `flake8`, `pylint`, `eslint`, `black`, `prettier`, `pytest`, `jest`, `vitest`; `ruff format` counts as a formatter only), is recorded as `suspicious` in the attempt file. When a rejection is suspicious, the next reviewer of the profile's `reviewer` list is asked once for a second opinion: if it approves, the step is approved, the first reviewer's verdict is kept in the attempt's `review_fallbacks` and the second opinion in `second_opinion`; otherwise the rejection stands, with the reason of the last usable verdict, and the step escalates. With a single reviewer, or for a rejection that is not suspicious, nothing changes. `reviewer` may also list fallbacks.
7. Rejected: the step restarts on the first usable model of the next difficulty level with the reason in the prompt, possibly on a different provider. Rejected on level 5: `failed`, and its dependents are `skipped`.
   - Model or provider error: the step never escalates on an error. OpenCode retries rate limits, server and network errors by itself; after `retry.transient_attempts` of those retries (default 3, per profile) Conductor stops the worker. A transient error or an unsuitable model (context exceeded, unknown model, or a model the provider refuses because it is not available in the region or for the account) moves to the next model of the same level, on a fresh worktree; an unusable provider (bad key, no credit) is excluded for the rest of the run. When no model of the level is left, the step is `unavailable`; an unclassified error ends it as `failed` at once. Each fallback is its own attempt, with the classified error in its `error`.
   - Reviewer error: an HTTP or network failure, a missing key or an unparseable verdict moves to the next reviewer without costing the worker a level, and an unusable reviewer provider is excluded for the run (separately from the workers, whose keys live in OpenCode). The failed reviewers are listed in the attempt's `review_fallbacks`. When every reviewer fails, the diff goes to the brain as `needs_brain_review`, with the error in `review.error`; the run goes on and the step is never approved.
8. Question: when the spec leaves open a decision with different consequences, the worker stops before changing files and ends its reply with a `QUESTION:` block. The step becomes `needs_answer` (not reviewed, not escalated, nothing merged), the question is in `run.json`, and its dependents are `skipped`. The brain answers it, or asks the user, and reruns the step with `answers`.
9. Approved: the branch is merged into the current branch, unless that branch is `main` or `develop`: Conductor never merges into them, so the step becomes `needs_merge`, its worktree is removed and its branch kept for a merge by hand (the command is in `detail`), and its dependents are `skipped`. Start runs from a feature branch to have approved steps merged. A conflict, or a hook refusing the merge commit `chore(conductor): merge <branch>`, is reported as `conflict` and the branch is kept for the brain. An unexpected error inside a step ends that step as `failed` and the run goes on.
10. `.conductor/runs/<timestamp>/run.json` summarises the run, records the brain's session (`--session`, default `$OPENCODE_SESSION_ID`) and totals the subscription estimate of the attempts apart from the billed cost; `step-<id>/attempt-<n>.json` holds the prompt, the full OpenCode event transcript, the diff, any hook output that refused the commit (`commit_rejection`) and the reviewer's verdict of every attempt.
11. Progress is printed to stderr: a live-updating line on terminals (showing done/running/waiting counts, elapsed time, and an estimated time left based on the mean duration of attempts so far), or one line per finished step when redirected.

## Autonomy

`conductor run --autonomy ask|guided|free` sets the run's autonomy ceiling; without it the profile's `autonomy` applies (default `free`). A step may lower it with `"autonomy"`, never raise it: `conductor validate` and `conductor run` reject a step above the ceiling (`validate --autonomy` checks against a given ceiling, otherwise against the default profile's).

A step with `"stop_after": true` is never merged, at any autonomy level: once approved it becomes `needs_merge` with its branch kept (`git merge --no-ff <branch>` by hand), and the steps that depend on it are `skipped`. Use it to check a result before the rest of the plan runs, then run the remaining steps again.

At every level, workers are held to fixed denials that no permission approval can lift:

- no `git push`, no publishing (`npm`, `pnpm`, `yarn`, `poetry`, `twine`, `uv`, `cargo`), no `gh release` or `gh pr merge`;
- no checkout, switch, forced branch move or ref update of `main` or `develop`;
- for OpenCode, no edit by absolute or home path, so no file tool writes outside the worktree.

**Per-level behaviour:**

- `free` — grants full autonomy: OpenCode runs with `--auto` (confirm-class actions inside the worktree are auto-approved). Merge is automatic after verification and review.
- `guided` — unlike `free`, OpenCode runs without `--auto`: a permission request is denied and recorded in the attempt, and the worker continues without it. Merge is automatic after verification and review.
- `ask` — any doubt or permission request pauses the step as `needs_decision`; the brain answers (or asks the user) and the step is rerun. Merges are manual (by hand). Escalation is capped at one tier above the starting difficulty level.

The level changes how a refusal is handled, not the harness configuration: Claude Code always runs with `--permission-mode acceptEdits` and Pi always loads the Conductor extension.

**Fixed denial enforcement per harness:**

- OpenCode: `tool.use` policies in the worktree's `opencode.json` (apply after agent rules and saved approvals, so `--auto` cannot lift them).
- Claude Code: `--disallowedTools` deny rules, with `--permission-mode acceptEdits` confining edits inside the worktree.
- Pi: Conductor-owned extension loaded with `-e` that denies the same command patterns.

The denials match command text, so a command written another way (`sh -c '...'`, a script) can still get through; the sandbox of #39 is the real boundary.

## Privacy levels

| Level | Data | Models |
|---|---|---|
| `low` | providers may train on prompts | free models (OpenRouter `:free`, rate limited) |
| `medium` | paid, providers that do not retain or train (`data_collection = "deny"`) | cheapest paid models anywhere |
| `high` | EU data residency (`eu.openrouter.ai`, Business plan) | fewer, pricier models |

Levels are just named profiles in `conductor.toml`; add your own for other providers.

## Billing

| Command | Shows |
|---|---|
| `conductor billing` | credits left on every provider configured in `conductor.toml` |
| `conductor billing project` | what the current repository has cost, run by run |
| `conductor billing projects` | what the last 30 days have cost, split by project (`--days N` changes the period) |

Every attempt records what the worker spent (from OpenCode's `step_finish` events) and what the reviewer spent (when the provider reports `usage.cost`, as OpenRouter does); `run.json` totals them per step, per model and per run. Each finished run is also appended to `~/.local/share/conductor/ledger.jsonl`, which is what `billing projects` reads. Runs made before this feature show as `unknown` in `billing project` and are missing from `billing projects`.

Balances come from the provider behind each profile's `base_url`:

| Provider | What is shown | Needs |
|---|---|---|
| OpenRouter | purchased credits minus usage | a management key; with a normal key, the key's own limit and usage |
| Vercel AI Gateway | credit balance and total used | the gateway API key |
| Scaleway Generative APIs | consumption of the current month in EUR (pay as you go, no prepaid balance) | `SCW_ORGANIZATION_ID`, and a key allowed to read billing |

Other providers are listed with "no balance API known". Amounts are never converted between currencies.

Whether Conductor pays off is measured with the protocol in [docs/measurements.md](docs/measurements.md), which also holds the results.

## Statistics

`conductor stats [--repo PATH]` reads the run logs under `.conductor/runs` of a repository and reports, per run and per step: the status, the attempts, the models, the cost, whether the step was approved on the first try, the hand commits (human commits on the step's files since the run finished), the tokens of the workers and reviewers (input, output, reasoning, cache read and cache written, with the share read from the cache) and the brain's token usage. Every harness reports what its provider gives: OpenCode's `step_finish` events carry input, output, reasoning and the cache, Claude Code reports usage only at the end of the run and Pi's `turn_end` events carry everything but the reasoning. A value nobody reported prints `n/a`, never `0`, so "no cache" and "the provider does not report it" stay apart. It backs the measurement protocol in [docs/measurements.md](docs/measurements.md).

```
$ conductor stats
run 2026-11-13T15-32-28  privacy dogfood  finished 2026-11-13T15:32:37+00:00
  step hello-script  approved  attempts 1  first try yes  models claude-code/sonnet  cost 0.0000 USD  subscription 0.0497 USD  hand commits 0  tokens in 4952 out 306 reasoning 100 cache read 8768 (64%)
  total  cost 0.0000 USD  subscription 0.0497 USD
  tokens claude-code/sonnet  in 4952 out 306 reasoning 100 cache read 8768 cache write 0 cache share 64%
  brain ses_abc  claude-agent/opus  replies 12  output 3400  reasoning 900  input 50  cache write 12000  cache read 45000
```

## Setup

`conductor setup` is a terminal UI for `conductor.toml`, meant to be reopened whenever a provider changes its catalog or prices. Conductor ships three complete profiles (`low`, `medium`, `high`), so the UI opens on something that already works: you change a model, not the structure. The shipped ladders pick the strongest model per dollar at each difficulty level (SWE-bench Verified and Pro, plus measured cost per task); the reasoning is in decision 008. Every paid level and reviewer also falls back on a second provider that keeps the profile's data policy — the DeepSeek API for `low`, Vercel AI Gateway without prompt training for `medium`, Scaleway in Paris for `high` — so an OpenRouter outage does not stop a run (decision 014). Those fallbacks need `DEEPSEEK_API_KEY`, `AI_GATEWAY_API_KEY` or `SCALEWAY_API_KEY`; without the key a fallback is simply skipped. In the difficulty editor, `R` opens the per-model routing: each model of the levels and the reviewer with its request options as JSON, edited in place (`(default)` when it has none, `d` clears them); a model outside the profile is refused. Pinning an upstream with `only` or `order` does not bypass `data_collection = "deny"`: if the pinned provider does not respect the policy, the request fails instead of reaching it (decision 009).

- profiles per privacy level: the three built-in ones plus any you add, with one marked as default;
- per profile: **five difficulty levels**, each a model or an ordered list of a model and its fallbacks (`f`/`F` add a fallback from the catalog or typed, `x` drops the last one), and the reviewer (a model, a list — `v` adds a fallback, `V` clears them — or `brain`; a model reviewer needs an `https` base URL, because Conductor sends it the API key);
- providers: OpenRouter, OpenRouter EU, Vercel AI Gateway, Scaleway, OpenCode Zen, DeepSeek, or one typed by hand, each with its own `base_url` and key variable. A profile may use several of them, so level 1 can run on OpenRouter, level 3 on Scaleway and level 5 on Vercel. A provider may instead name a `harness` (default `opencode`; `claude-code` runs the Claude subscription through Claude Code) and then has neither `base_url` nor a key; it is not billed and cannot review;
- models: picked from the providers' own catalogs, filtered by typing, or an id typed by hand;
- API keys: type one and it is stored, masked, in `~/.local/share/conductor/auth.json` (mode `600`).

A model id is `<provider>/<model>`, and the provider is the one declared in the same profile, which is how a rejected step can escalate onto another provider. `conductor.toml.example` shows the format.

### Upstream routing on a gateway

OpenRouter picks an upstream provider for each model. To pin one for a single model, add a table inside the provider; the key is the model id without the provider prefix:

```toml
[privacy.medium.providers.openrouter.models."deepseek/deepseek-v4.1-flash"]
request_options = { provider = { order = ["relace"], allow_fallbacks = true } }
```

These options are merged over the provider's `request_options` (the model wins) and apply to both the worker and the reviewer when that model is chosen. The slug comes from `https://openrouter.ai/api/v1/models/<author>/<model>/endpoints` (`relace`, `deepinfra`, `morph`, ...). Prefer `order` with fallbacks over `only` with `allow_fallbacks = false`: Conductor stops the worker after the retry limit and never escalates on an error, so a single pinned upstream turning down requests turns into an `unavailable` step. The provider's own `request_options` are also written at provider level in each worktree's `opencode.json`, and OpenCode's small model (titles, summaries) is pinned to the first model of level 1, so requests OpenCode makes on its own keep the profile's data policy. Pinning does not bypass `data_collection = "deny"`: if the pinned upstream does not meet the policy, the request is refused.

Keys are read from the environment first and from that file second. Saving rewrites the file and keeps the previous one as `conductor.toml.bak`; comments written by hand are lost, which is why the generated file carries a warning. The UI needs an interactive terminal; `--config` chooses another file.

## Move the settings to another machine

Settings belong to the installation, not to the repository. Profiles, providers, the five levels, reviewers and per-model routing travel as a file:

```bash
conductor config export ./conductor-settings.toml   # or with no path: ./conductor-settings.toml
conductor config import ./conductor-settings.toml   # keeps the previous file as .bak
conductor config path                               # which file is in use
```

The exported file carries a `[conductor]` table with `schema`, `version` and `exported_at`, followed by the configuration itself, so it stays readable and diffable. **API keys are never exported**: keys live in `~/.local/share/conductor/auth.json` or in the environment. After an import, Conductor lists the variables that are still missing.

An import replaces the configuration; the previous file is kept next to it with a `.bak` suffix. A file with a newer `schema` is refused instead of being half-read.

## Install

```bash
npm i -g @opencode/cli@latest
opencode auth login            # the provider used in your profiles, e.g. OpenRouter
pipx install /path/to/conductor
conductor setup               # edit the built-in profiles, writes ~/.config/conductor/conductor.toml
```

Refresh the model lists from the command line with `python scripts/list-models.py --privacy medium`, or inside `conductor setup`.

## Use from a brain

- **Claude Code**: copy `integrations/claude-code/conductor/` to `~/.claude/skills/conductor/`. The skill declares itself for multi-step changes, so it can load without being named; it stays out of one-line fixes and exploratory work.
- **OpenCode**: copy `integrations/opencode/conductor.md` to `~/.config/opencode/command/conductor.md`. A command is always explicit: invoke it with `/conductor`.

Both tell the brain to write `plan.json`, call `conductor run`, read `run.json`, and deal with `failed`, `unavailable`, `needs_answer`, `conflict` and `needs_brain_review` steps (set `reviewer = "brain"` in a profile to review diffs yourself instead of paying a reviewer model).

No skill can force the agent to delegate. To make it reliable, add a line to the repository's instructions (for example `CLAUDE.md`):

```markdown
Multi-step changes (two or more steps, or several files) go through the `conductor` skill: write `plan.json`, run `conductor run`, then review `run.json`. Keep one-line fixes local.
```

## Plan format

```json
{
  "goal": "one line",
  "rules": ["Order totals never go negative"],
  "rules_file": "docs/domain-rules.md",
  "verify": ["$CONDUCTOR_REPO/.venv/bin/pytest -q"],
  "verify_timeout": 600,
  "steps": [
    {"id": "core", "title": "...", "spec": "detailed instructions", "files": ["a.py"], "difficulty": 1, "depends_on": []},
    {"id": "cli", "spec": "...", "difficulty": 2, "depends_on": ["core"], "commit": "feat(cli): add stats",
     "answers": [{"question": "Exit code on bad input?", "answer": "2, message on stderr"}]}
  ]
}
```

`difficulty` is 1 to 5 and picks the level of the chosen profile. `rules`, `rules_file`, `verify` and `verify_timeout` are optional: `verify` applies to every step unless a step sets its own (`[]` drops it), and `rules_file` is read from the repository when the run starts. `answers` is optional: the brain adds it when it reruns a step that stopped with a question, and the worker receives it in its prompt. A step may also name its subject with the optional `commit` field (a Conventional Commit subject, validated by `conductor validate`); otherwise the worker proposes one on a `COMMIT:` line, and Conductor falls back to `chore(conductor): apply step ...` when none is usable. Check it with `conductor validate plan.json`; when a `conductor.toml` is found (or given with `--config`), it also warns about levels and reviewers that rely on a single provider. It warns about steps that can run in parallel and list the same files (directories and globs included), the usual cause of merge conflicts; add a `depends_on` or split the files.

## Development

Which worker model Conductor should pay for is measured with the rerunnable benchmark in [benchmarks/README.md](benchmarks/README.md): each candidate runs real tasks of this repository through Conductor with a fixed reviewer, is scored with hidden tests, and reports solved tasks, cost and reviewer accuracy per model.

```bash
python3 -m venv .venv && .venv/bin/pip install -e .[dev]
.venv/bin/pytest
pre-commit run --all-files
```

`scripts/replay-review.py` replays a recorded attempt through the reviewer several times, to test reviewer prompts and models against a real rejection (it reads the run's plan two directories up, sends the same review request again and again, and prints one line per verdict plus a summary; never the API key):

```bash
python scripts/replay-review.py .conductor/runs/<ts>/step-<id>/attempt-1.json [--privacy medium] [--config PATH] [--reviewer MODEL] [--times 5]
```
