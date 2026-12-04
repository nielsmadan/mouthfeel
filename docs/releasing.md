# Releasing Mouthfeel

The first release is `0.9.0`. Use `0.9.x` patch releases while refining profile
prompts. Every shipped prompt change needs a new version: hosts cache plugins,
and published npm versions cannot be replaced. Development installers use
temporary cache-busted versions without changing the release version.

## Prepare locally

Requires Node.js 22.19 or newer, npm, Python 3.9+, and `tar`. Release preparation is exercised
locally on macOS and by CI on Linux; it does not require installed agent CLIs,
model credentials, or npm publishing credentials.

```sh
npm ci
npm run release:prepare -- --tag v0.9.0
```

The tag argument checks the intended tag; it does not create it. Omitting it
prepares the version in `package.json`. Release versions are plain
`major.minor.patch`, without development suffixes.

Preparation checks the root package and lockfile versions, runs typechecking,
builds all adapters, and runs the test suite. It then:

1. Copies the completed build to an isolated temporary directory.
2. Checks manifest versions, entrypoints, required files, and npm file allowlists.
3. Uses `npm pack --ignore-scripts` for Pi and OpenCode and creates host archives.
4. Extracts every archive outside the checkout and compares its files with the build.
5. Exercises activation and state restoration using the packaged hook commands
   and minimal host-API stand-ins, with isolated state and no development dependencies.
   Hook checks use host-specific environment variables and extracted paths with
   spaces to catch command-wiring and quoting errors.
6. Builds a combined Claude/Codex marketplace with both catalogs at its root,
   validates its source paths, and archives it.
7. Writes SHA-256 checksums and a release inventory.

These are packaging checks, not model-output evaluations or real-host acceptance
tests. Continue prompt evaluation and interactive host smoke tests separately.

Output goes to the ignored `release/v0.9.0/` directory:

```text
release.json
marketplace/
  .claude-plugin/marketplace.json
  .agents/plugins/marketplace.json
  claude/mouthfeel/
  plugins/mouthfeel/
artifacts/
  mouthfeel-claude-0.9.0.tgz
  mouthfeel-codex-0.9.0.tgz
  mouthfeel-antigravity-0.9.0.tgz
  mouthfeel-marketplace-0.9.0.tgz
  nielsmadan-mouthfeel-pi-0.9.0.tgz
  nielsmadan-opencode-mouthfeel-0.9.0.tgz
  SHA256SUMS
```

Rerunning replaces the previous generated output only after validation succeeds.
A failed preparation preserves the previous completed release. Checksums describe
the exact files produced by that run; archive timestamps can differ between runs.
Archive ownership is normalized to UID/GID zero with no user or group names.
Native and marketplace archives use ustar, without extended attributes or ACLs;
the packaging tests inspect all six archives for local ownership and extended metadata.
The command does not install plugins, commit, tag, push, or publish anything.

The Secret scan workflow runs pinned Gitleaks against full Git history on pushes,
pull requests, and manual dispatches. Findings fail the job and are redacted in
its logs. Local `.env` files, `.npmrc` files, and logs are ignored; `.env.example`
and `.env.template` remain eligible for version control and must contain only
safe placeholders. Ignore rules do not protect files that are already tracked.

## Tag and create a draft release

Releases use [curtains](https://github.com/nielsmadan/curtaincall) 2.4 or later;
install it first with `brew install nielsmadan/tap/curtaincall`. From a clean,
current `main` checkout, `npm run release` runs curtains, which proposes the
first version as `0.9.0`, runs the checks, and asks for confirmation. After
confirmation it updates versions, rebuilds and tests `dist`, adds the release's
entry to the top of `CHANGELOG.md` (the `feat`, `fix` and `perf` commits since
the previous release, and breaking changes), commits those changes, and pushes
`main` and an annotated tag atomically. Earlier changelog entries are never
rewritten. It prints workflow and draft-release links and finishes; GitHub
creates the draft asynchronously. This requires complete Git history and tags
plus Git push access, but not the `gh` CLI. Local success confirms the push, not
publication. Check the linked workflow, then inspect and publish the draft
manually.

Curtains never fetches: the fetched `origin/main` must be an ancestor of `HEAD`.
Every historical `vMAJOR.MINOR.PATCH` tag must exist both locally and on origin
and point to the same commit, not just the latest one.

For later prompt refinements, use `npm run release -- patch`. Use `npm run
release -- --dry-run` to preview without the tool check, running checks, or
changing Git or release state; it prints the changelog entry. `--yes` explicitly
confirms unattended execution.

To manage the version, commit, and tag manually instead:

1. Update `package.json` and both root version fields in `package-lock.json`.
   `npm version 0.9.1 --no-git-tag-version` can do this for the next patch release.
   Add the version's entry at the top of `CHANGELOG.md` (create the file with a
   `# Changelog` heading if it does not exist), headed `## 0.9.1 - YYYY-MM-DD`;
   the tag workflow takes the release notes from it.
2. Run release preparation with the intended tag and inspect the artifacts.
3. Review and commit the source changes and regenerated `dist` files. Tag the
   committed release, never the older HEAD while release changes are uncommitted.
4. Create and push the tag yourself:

   ```sh
   git tag -a v0.9.0 -m "Mouthfeel 0.9.0"
   git push origin main
   git push origin v0.9.0
   ```

5. The tag workflow checks that the tag is annotated, on `main` and the pushed
   commit (`curtains ci validate-tag`), repeats release preparation, rejects a
   tag/version mismatch, and uses `curtains ci publish` to upload the six archives,
   checksums, and inventory to a **draft** GitHub release. Its notes are the
   version's `CHANGELOG.md` entry as tagged plus a compare link to the previous
   release tag, when there is one (`curtains ci notes`).
   It does not publish to npm or update a marketplace branch.
6. Inspect the draft, download its artifacts, verify checksums, and smoke-test
   the installation paths in [the installation guide](install.md). Publish the
   draft when ready. Treat published release artifacts as immutable.

Rerunning the tag workflow completes an unfinished draft. Once the release is
public, a rerun is refused rather than replacing its assets; cut a new patch
release for changed content.

## Remaining distribution setup

The local packaging path and draft-release workflow are implemented. Before
advertising direct registry installs or removing tracked `dist`, finish:

- Bootstrap the two scoped npm packages, `@nielsmadan/mouthfeel-pi` and
  `@nielsmadan/opencode-mouthfeel`, using the prepared npm tarballs. Configure
  package-specific GitHub trusted publishing and add a publishing job that can
  resume safely after one of the two packages has already published.
- Publish the generated `marketplace/` tree to a CI-managed distribution branch.
  Its root must contain both catalogs; publishing the existing `dist/` layout
  unchanged would leave the catalogs nested too deeply for Git discovery.
- Document the actual registry and Git-marketplace install/update commands once
  those endpoints exist and have passed installation tests.
- Remove tracked `dist` and replace the CI drift check after those distribution
  paths work. Keep the local build and `dev:*` commands.

The private root npm package is build tooling. Only the two generated adapter
packages are intended for npm publication. No Mouthfeel installer CLI is needed.
