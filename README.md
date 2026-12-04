# Mouthfeel

Temporary output styles for coding agents.

Mouthfeel lets you switch one conversation into a practical communication mode such as `senior` or `mentor`, or a more theatrical voice such as `sailor`, `glados`, or `jane-austen`. The selection survives resume and compaction, affects only direct chat prose, and stays out of code, commands, generated files, quotes, errors, tool output, and unattended work.

It ships native packages for Claude Code, Codex, Pi, OpenCode, and Antigravity. There is no Mouthfeel installer CLI.

The `0.9.x` series is for refining prompts and intensity. The [installation guide](docs/install.md) covers release archives, updates, removal, and host limitations. Until the first release is published, use the local installs below.

## Commands

Every host accepts the same arguments. Claude uses `/mouthfeel:use`, Codex uses `$mouthfeel:use`, and Pi, OpenCode, and Antigravity use `/mouthfeel`; `:use` is the plugin skill namespace on Claude and Codex, not an extra action.

```text
<profile> [1|2]      activate for future replies; default intensity is 1
surprise [1|2]       select one random fun profile and keep it active
intensity <1|2>      change the active intensity
status               show the active profile
list                 list profiles
untranslate          rewrite only the previous styled reply in the host baseline
off                  disable Mouthfeel
```

Only one profile can be active. V1 does not support stacking or per-turn shuffle.

## Roster

| Profile | What it changes |
|---|---|
| `junior` | Makes hidden premises, causal links, definitions, and concrete examples explicit. |
| `senior` | Compresses aggressively relative to the host baseline and assumes technical fluency. |
| `po` | Explains user-visible behavior, impact, and tradeoffs without requiring implementation knowledge. |
| `mentor` | Builds one useful mental model and extracts a reusable lesson or learning trail. |
| `valley-girl` | Animated conversational rhythm, evaluative asides, and socially framed transitions. |
| `sailor` | A wizened sailor instructing a green crewmate with affectionate exasperation. |
| `brogrammer` | Capable, frat-adjacent swagger that treats good engineering as competitive status. |
| `cowboy` | Measured Western cadence, short statements, and practical frontier judgment. |
| `hemingway` | Concrete verbs, plain words, restrained confidence, and short declarative prose. |
| `jane-austen` | Balanced clauses, social observation, and dry judgments about software behavior. |
| `holden-caulfield` | Digressive skepticism, plainspoken judgment, and resistance to phony ceremony. |
| `glados` | Clinical precision, test language, and controlled condescension. |
| `sopranos` | Plainspoken ensemble grievance, crew dynamics, and at most one semantically apt short reference. |
| `jesse-pinkman` | Rough, reactive cadence with a perceptive explanation underneath it. |
| `columbo` | Polite self-effacement that circles back to the one detail that does not fit. |

## Examples

With `senior 1`:

> `ls` serially reconciles every project against its Markdown or SQLite source before querying the shared index. Because the index is derived state, unchanged `--all-projects` runs still scale with project count and source size.
>
> Add per-project freshness fingerprints to skip reconciliation. Reusing one index connection is a secondary optimization.

With `sailor 1`:

> Right, deckhand, pay attention. `cadet ls --all-projects` is in. It gathers active tasks from every project and groups them properly, because apparently checking projects one at a time was becoming an expedition.
>
> Need completed and terminal tasks too? Add the second `--all`. Yes, the two flags mean different things. Try to contain your surprise.

The full approved examples live in [`evals/references/approved-intensity-2.md`](evals/references/approved-intensity-2.md); they were approved on the old three-level scale, where intensity 2 corresponds to today's intensity 1. The evaluation corpus keeps examples and research out of runtime context.

## Build and install locally

Requires Node.js 22.19 or newer and npm.

```sh
npm ci
npm run check
```

The build writes five installable packages under `dist/`.

### Claude Code

```sh
claude plugin marketplace add ./dist/claude
claude plugin install mouthfeel@mouthfeel
```

Use `/mouthfeel:use sailor 1` in a new session.

During local development, rebuild and update the installed plugin with a unique cache-busted version in one command:

```sh
npm run dev:claude
```

The command restores the canonical generated manifest after updating. Run `/reload-plugins` in Claude Code or start a new session to load the update.

### Codex

```sh
codex plugin marketplace add ./dist/codex
codex plugin add mouthfeel@mouthfeel
```

Use `$mouthfeel:use sailor 1` in a new thread.

During local development, rebuild and reinstall with a unique cache-busted version in one command:

```sh
npm run dev:codex
```

The command restores the canonical generated files after installation. Start a new thread to load the updated plugin.

### Pi

```sh
pi install ./dist/pi/mouthfeel
```

During local development, rebuild and install the global package in one command:

```sh
npm run dev:pi
```

The command publishes the completed build to a stable development package at `$PI_CODING_AGENT_DIR/dev-packages/mouthfeel` (or `~/.pi/agent/dev-packages/mouthfeel`) and registers it globally. Running it from any checkout updates that same package. Restart Pi to load the latest build.

Use `/mouthfeel sailor 1`.

### OpenCode

During local development, rebuild and install the global plugin in one command:

```sh
npm run dev:oc
```

The command respects `OPENCODE_CONFIG_DIR` and `XDG_CONFIG_HOME`, then installs `mouthfeel.js` in the resolved OpenCode plugin directory. Restart OpenCode to load the update. Once published, add `@nielsmadan/opencode-mouthfeel` to the `plugin` array in `opencode.json`.

Use `/mouthfeel sailor 1`. This adapter uses OpenCode’s experimental system-prompt and compaction hooks, so compatibility is version-sensitive.

### Antigravity

```sh
agy plugin install ./dist/antigravity/mouthfeel
```

Use `/mouthfeel sailor 1`. The adapter restores state through a conversation sidecar and a `PreInvocation` hook. Command recognition reads Antigravity’s JSONL transcript and is therefore best-effort across transcript format changes.

## State and privacy

Mouthfeel stores only activation state—either an active profile id and intensity or an off marker—plus a last-reply flag, schema version, and timestamp. It never stores response or transcript content. Sidecars use hashed session ids, atomic writes, user-only permissions, symlink checks, an 8 KiB size cap, and 90-day pruning. Pi uses native custom session entries instead.

New conversations start with Mouthfeel off. On Claude Code, Codex, and OpenCode, selecting a profile or using `surprise` produces a brief greeting in the chosen voice; substantive replies are still affected prospectively. Changing intensity affects future replies only. `untranslate` is one-shot and leaves the active profile in place.

Claude Code and Codex inject the complete profile card when a profile is selected or restored after resume or compaction. Each card supersedes earlier Mouthfeel cards, and `off` persists a baseline-voice revocation through those transitions. Claude Code adds a compact reminder on every active ordinary turn so long tool-heavy replies retain the profile throughout their core explanation. Codex ordinary turns stay quiet; its cards instead carry a priority note stating that the voice is part of the reply specification, which keeps long structured replies from drifting back to the baseline. On either host, a profile with a phrase bank adds matching candidates to the reminder only when the prompt strongly matches them.

## Development

Development checks and release tooling require Python 3.9+ in addition to Node/npm.
Run `npm run setup` after cloning to install locked dependencies and Git hooks.
It runs `npm run doctor` to validate the local setup.

- Canonical profile sources: `profiles/<id>/`
- Shared controller and storage: `src/core/`
- Host adapters: `src/adapters/` and `src/runtime/`
- Generated packages: `dist/`
- Sanitized evaluation cases: `evals/cases/`
- Direct host-smoke prompts: `evals/host-cases/`
- Seeded workspaces for tool-using cases: `evals/fixtures/`
- Live-session eval harness: `harness/`
- Package generation and dev-install scripts: `scripts/`

`npm run eval:prepare` produces the 60-job two-anchor matrix under the ignored `evals/runs/` directory. `npm run eval:prepare -- --all` includes all six synthetic cases. The host-smoke prompts exercise rebuilt plugins in real agent sessions, where host instructions can weaken or distort a profile. See [`evals/RUBRIC.md`](evals/RUBRIC.md).

`npm run eval:hosts` drives those host-smoke cases through real Claude Code, Codex, and Pi sessions via [`harness/`](harness/) and files per-job outputs under `evals/runs/host-smoke/`; add `--control` to capture the unstyled output for each case. `npm run eval:baseline -- --name=<name> <run-dirs...>` snapshots a sweep into `evals/baselines/<name>.jsonl`. `npm run eval:review -- --baseline=<name> <run-dirs...>` builds the local Voice Lab page — the original output beside both intensities per arm, with changed-vs-baseline chips and per-output feedback — and `npm run eval:serve` hosts it at `http://127.0.0.1:4173`, writing feedback to `evals/feedback/feedback.json`. Claude's per-output evaluations live in `evals/feedback/claude-notes.json` (override with `--notes=<file>`) and render under each translation with a one-click Agree button that saves `rating: "agree"` as feedback. Feedback saved before a cell's current reply was generated appears as a read-only "earlier feedback" comment; saving new feedback archives it into the row's `history` instead of overwriting it.

Mouthfeel was informed by existing output-style and persona tools; [`docs/precedents.md`](docs/precedents.md) records what it reuses and deliberately changes.

## Releases

### Prepare locally

```sh
npm run release:prepare -- --tag v0.9.0
```

This runs the checks and produces validated npm packages, host archives, a combined Claude/Codex marketplace, and checksums under `release/v0.9.0/`. It exercises the extracted packages outside the checkout without invoking real agents or models. It does not create a tag or publish anything.

### Create a draft release

Install [curtains](https://github.com/nielsmadan/curtaincall) 2.4 or later first
(`brew install nielsmadan/tap/curtaincall`). Then run `npm run release` from a clean, current
`main` checkout with complete Git history and tags, and Git push access to the repository.
It proposes a version from commits since the latest release tag, runs `npm run check`, then prompts. Enter `y` to create the draft,
enter a version or `patch`/`minor`/`major` and then confirm, or press Enter to cancel.

```sh
npm run release
npm run release -- minor
npm run release -- 0.9.0
npm run release -- --dry-run
npm run release -- patch --yes
```

The first release defaults to `0.9.0`. Later, `feat` proposes a minor bump, `fix`/`perf` a patch,
and breaking changes a major bump (minor during `0.x`). Maintenance-only changes require an
explicit bump. Use `patch` for prompt refinements in the `0.9.x` series.
`--dry-run` reads local/origin state and previews without the tool check, checks or publication;
`--yes` explicitly confirms unattended use. Nonterminal invocations otherwise fail.
Curtains never fetches: the fetched `origin/main` must be an ancestor of `HEAD`, and every
historical `v*` release tag must exist locally and on origin and point to the same commit.

After confirmation, the command updates `package.json` and `package-lock.json`, rebuilds and tests
all five generated packages, adds the release's entry to the top of `CHANGELOG.md`, and commits
those files with `dist/`. It atomically pushes `main` and the annotated tag, including existing
local commits counted in the preview. It then prints workflow and release links and finishes.
Publication runs asynchronously, so local success confirms the Git push. The workflow checks the
tag with `curtains ci validate-tag`, then uses `curtains ci publish` to create a GitHub draft
release with six archives, checksums, the release inventory and, as notes, the version's
`CHANGELOG.md` entry plus a compare link to the previous release tag, when there is one (`curtains ci notes`). Check the linked workflow for
publication success or failure. Inspect and publish the draft separately; npm registry publication is a
future distribution step.

The checks and preparation steps live in `scripts/release.json`. Failed preparation or push leaves
local changes/commits/tags for inspection. Failed publication leaves the remote tag in place;
address the failure in the linked workflow without replacing the tag.

See [the release guide](docs/releasing.md) for the draft-release workflow, version policy, and remaining registry/marketplace setup. Generated `dist` remains tracked until those distribution paths are available.

## Names and affiliation

Mouthfeel is an independent project. Product, author, show, and character names identify the requested communication profile; their owners do not sponsor or endorse this project. Profiles are compact behavioral instructions, not source-text corpora, and should not be used to misrepresent generated text as the work of a named author or performer.

## License

MIT
