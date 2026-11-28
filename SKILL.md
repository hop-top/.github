---
name: hop-top-dotgithub
description: "Use hop-top/.github's reusable workflows to publish releases (npm/PyPI/crates.io/Packagist), push subtree mirrors, and gate spec versioning (per-version commit rules, channel-derived status lines, the version-literal guard). Use when wiring a hop-top repo's release pipeline to call publish-on-tag.yml on `<component>/v<version>` tag pushes, adding the release-please-preflight check, adopting the spec-commit-rules / spec-status-line / version-check workflows for a spec tree, deciding where `extra-files` with the x-release-please-version annotation belongs, adopting target versioning (`versioning: \"target\"`, `versioning-extension: true`) or migrating to it from `versioning: \"prerelease\"` + `Release-As`, mapping registry secrets, troubleshooting why a tag didn't trigger a publish, registering a new package on PyPI/Packagist (via OIDC trusted publishing or API tokens), creating GitHub Environments, or debugging pnpm 11 strict-mode install failures."
---

# Using hop-top/.github

Wire your hop-top repo's release pipeline into the shared
publish/mirror/artifacts workflows in `hop-top/.github`.

## Use this when

- You're setting up release automation for a new polyglot repo.
- You're adding a new ecosystem (ts/py/rs/php/go) to an existing repo.
- A release pipeline misfired and you need to diagnose it.
- You're picking between OIDC and API-token modes for PyPI/Packagist.

This skill is for **consumers**. If you're modifying the
workflows themselves, see [`DEVELOPING.md`](DEVELOPING.md).

## Result

After applying this skill, every merge of a release-please standing
PR cuts a `<component>/v<version>` tag, which triggers:

- The matching language-registry publish (npm / PyPI / crates.io / Packagist notify). Go has no publish-from-source step — proxy.golang.org pulls from the tag directly.
- A read-only mirror push to `<org>/<name>-<lang>` (or `<org>/<name>` for Go, which takes the bare-name slot — see [Repo naming convention](#repo-naming-convention) below).
- (Optionally) installable binaries via `goreleaser-on-tag.yml` (Homebrew, Scoop, WinGet, ...) — see [ship-binaries](references/how-to/ship-binaries.md).

And, for a repo with a spec tree, every pull request is held to the
spec-versioning rules before release-please ever sees it — see
[references/how-to/spec-versioning.md](references/how-to/spec-versioning.md).

## Find your intent

| What you're trying to do | Go to |
|---|---|
| Set up a brand-new repo's release pipeline | [references/quick-start.md](references/quick-start.md) |
| Run the full first-time-setup checklist | [docs/bootstrap-checklist.md](docs/bootstrap-checklist.md) |
| Decide between stdlib-only, `hop.top/kit`, or hybrid architecture and record the ADR | [references/concepts/dependency-boundary.md](references/concepts/dependency-boundary.md) |
| Publish a brand-new package for the first time | [First publish of a new package](#first-publish-of-a-new-package) |
| Diagnose a first-publish CI failure | [Diagnosing first-publish failures](#diagnosing-first-publish-failures) |
| Catch misconfigurations at PR time | [references/how-to/add-preflight.md](references/how-to/add-preflight.md) |
| Run the quality gates (`make quality`: audit, unused, pkgcheck, coverage, dupes) before any tag, and see which catch a publish failure on the PR | [references/quality-gates.md](references/quality-gates.md) |
| Adopt the spec-versioning gates (commit rules, status lines, version guard) | [references/how-to/spec-versioning.md](references/how-to/spec-versioning.md) |
| Guard release-version literals and `<root>/vX.Y` paths on every PR | [references/how-to/spec-versioning.md § version-check](references/how-to/spec-versioning.md#version-check) |
| Understand annotated `extra-files` — where it belongs, where it breaks | [references/concepts/version-strings.md § Where `extra-files` is right](references/concepts/version-strings.md#where-extra-files-is-right) |
| Configure a single-language repo (no polyglot split) | [references/how-to/single-language-repo.md](references/how-to/single-language-repo.md) |
| Add a ts/py/rs/php/go tree to an existing `poly-<name>` repo (names, root package, first tag) | [references/how-to/polyglot-repo.md](references/how-to/polyglot-repo.md) |
| Write agent skills (router + per-port) for a `poly-<name>` repo | [references/how-to/poly-agent-skills.md](references/how-to/poly-agent-skills.md) |
| List those skills in the `hop-top/skillset` plugin marketplace | [references/how-to/publish-skills-to-skillset.md](references/how-to/publish-skills-to-skillset.md) |
| Stay in an alpha/beta/rc channel on stock `versioning: "prerelease"` (what the counter does, what a `Release-As` pin reaches, stock `linked-versions`) | [references/how-to/prerelease-channel.md](references/how-to/prerelease-channel.md) |
| Version by branch role (recommended; no pins): one target per prerelease line, stable cut from the rc without `Release-As` (non-rc packages skipped, stable packages patch-only), patch-only `release/x.y`, families linked only on a new major (or a pre-1.0 minor), on `main` too (cut together once every member is at rc) | [references/how-to/target-versioning.md](references/how-to/target-versioning.md) |
| Migrate from `versioning: "prerelease"` + `Release-As` to target versioning | [references/how-to/target-versioning.md § Migrate](references/how-to/target-versioning.md#migrate) |
| Promote a package or family to beta / rc, or open the 1.0.0 line (`bin/promote.js`; the release PR is cut on the next run) | [references/how-to/target-versioning.md § Promote and open lines](references/how-to/target-versioning.md#promote-and-open-lines) |
| Link an SDK family's versions (only on a new major or a pre-1.0 minor) | [references/how-to/target-versioning.md § Linked family](references/how-to/target-versioning.md#linked-family) |
| Keep nested packages and Go modules out of a root package's releases (`exclude-paths`) | [docs/bootstrap-checklist.md § 5](docs/bootstrap-checklist.md#5-configure-release-please) |
| Make a workflow a required check without blocking PRs | [docs/bootstrap-checklist.md § 6b](docs/bootstrap-checklist.md#6b-make-checks-required-last) |
| Skip jobs a PR cannot affect and require one check per workflow (`ci-gate`) | [references/how-to/single-required-check.md](references/how-to/single-required-check.md) |
| Keep a monorepo Release-free (Releases only on mirrors; `release-tag-on-merge` pushes the tags release-please then skips) | [references/how-to/release-free-monorepo.md](references/how-to/release-free-monorepo.md) |
| Set up Dependabot (14-day cooldown on version updates, immediate security updates, one version-update PR at a time) and enable security updates on a repo | [references/how-to/dependabot.md](references/how-to/dependabot.md) |
| Apply the org branch rulesets (guardrail on default, `main`, `release/*`) to a repo, per repo because org rulesets need a paid plan | [references/how-to/branch-rulesets.md](references/how-to/branch-rulesets.md) |
| Re-trigger a failed publish | [references/how-to/retrigger-failed-publish.md](references/how-to/retrigger-failed-publish.md) |
| Understand why a workflow-file fix on main doesn't apply on rerun | [Re-runs use the tag's workflow snapshot, not main](#re-runs-use-the-tags-workflow-snapshot-not-main) |
| Bootstrap a hand-populated mirror before the first tag | [Bootstrap-mirror gotcha](#bootstrap-mirror-gotcha) |
| Understand why an umbrella tag (`<umbrella>/vX.Y.Z`) shows all-skipped | [Umbrella / meta-component tags](#umbrella--meta-component-tags) |
| Re-trigger release-please after sibling-PR conflicts | [references/how-to/retrigger-release-please.md](references/how-to/retrigger-release-please.md) |
| Ship installable binaries (Homebrew, Scoop, WinGet, …; `goreleaser-on-tag`) | [references/how-to/ship-binaries.md](references/how-to/ship-binaries.md) |
| Lock workflow dependencies and verify the lockfile on every PR (`actions.lock`, `verify-lockfile`, `Require lockfile`) | [references/how-to/workflow-lockfiles.md](references/how-to/workflow-lockfiles.md) |
| Look up a secret name | [references/secrets.md](references/secrets.md) |
| Publish to npm without tokens (trusted publishing) | [references/how-to/npm-trusted-publishing.md](references/how-to/npm-trusted-publishing.md) |
| Look up an `ecosystems` field | [references/ecosystems.md](references/ecosystems.md) |
| Pick the right `@v0` / `@v0.x.y` / `@main` pin, and see when `roll-major-tag` moves `v0` | [references/pinning.md](references/pinning.md) |
| Generate `/.well-known/*` files from one YAML config (experimental composite action; `custom:` entries only, no resource generators yet) | [.github/actions/well-known-publisher/README.md](.github/actions/well-known-publisher/README.md) |
| Understand the overall flow | [references/concepts/mental-model.md](references/concepts/mental-model.md) |
| Understand why secret names are canonical | [references/concepts/facade-pattern.md](references/concepts/facade-pattern.md) |
| Understand the install model | [references/concepts/install-model.md](references/concepts/install-model.md) |
| Understand how `hop.top/<x>` vanity URLs resolve | [references/concepts/vanity-imports.md](references/concepts/vanity-imports.md) |
| Understand SemVer ∩ PEP 440 ∩ Composer constraints | [references/concepts/version-strings.md](references/concepts/version-strings.md) |
| Understand why release PRs come from release-bot | [references/concepts/release-bot.md](references/concepts/release-bot.md) |
| Understand when releases ship (lanes, channels, cadence) | [docs/release-schedule.md](docs/release-schedule.md) |
| Generate doc lists from code (kill stale enumerations) | [docs/generated-docs.md](docs/generated-docs.md) |
| Triage a release-pipeline failure | [references/troubleshooting/common-pitfalls.md](references/troubleshooting/common-pitfalls.md) |
| ts-specific failure | [references/troubleshooting/ts.md](references/troubleshooting/ts.md) |
| py-specific failure | [references/troubleshooting/py.md](references/troubleshooting/py.md) |
| rs-specific failure | [references/troubleshooting/rs.md](references/troubleshooting/rs.md) |
| php-specific failure | [references/troubleshooting/php.md](references/troubleshooting/php.md) |
| go-specific failure | [references/troubleshooting/go.md](references/troubleshooting/go.md) |

## Two essentials you need before anything else

The two pieces below are recognition-critical: without them, every
other doc reads wrong. Everything else is in `references/`.

## Repo naming convention

Polyglot repos in the hop-top org follow a strict shape:

| Shape | Pattern | Example |
|---|---|---|
| Polyglot source | `poly-<name>` | `hop-top/poly-kit` |
| Go mirror (or single-language Go repo) | `<name>` (bare) | `hop-top/kit`, `hop-top/uri`, `hop-top/tlc` |
| TS mirror | `<name>-ts` | `hop-top/kit-ts` |
| Py mirror | `<name>-py` | `hop-top/kit-py` |
| Rust mirror | `<name>-rs` | `hop-top/kit-rs` |
| PHP mirror | `<name>-php` | `hop-top/kit-php` |

**Go ALWAYS takes the bare-name slot.** Vanity imports like
`hop.top/kit` resolve to `github.com/hop-top/kit` by default; a
`hop-top/kit-go` repo would break that resolution. `<name>-go`
does NOT exist in this org — ever. See [vanity imports
concept](references/concepts/vanity-imports.md) for the resolver
mechanism and how to override per-name.
A nested Go module inside a mirrored tree (`sdk/go` under the
root-Go mirror) gets no repo either: its ecosystem entry points
`mirror` at the enclosing mirror with `mirror-mode: tag-only` and
`mirror-tag-prefix: sdk/go/`, which pushes only the `sdk/go/vX.Y.Z`
tag. Tag the enclosing component no later than the nested one —
[troubleshooting/go.md § Nested Go module](references/troubleshooting/go.md#nested-go-module-inside-a-mirrored-tree).

The table covers repo slugs only. Registry, import and component
names per language (`@hop-top/<name>`, `hop-top-<name>` / `<name>`,
`hop_top_<name>`, `HopTop\<Name>`, `<name>-ts` …) are in
[how-to/polyglot-repo.md § Package identities](references/how-to/polyglot-repo.md#package-identities).

**Tag shape is `<component>/v<version>` wherever `publish.yml` runs**,
single-language repos included (e.g. `mytool/v1.4.2`, not `v1.4.2`).
The `tags: ['*/v*']` glob in `publish.yml` requires this — bare `v...`
tags would never trigger publish, and the router reads everything
before the first `/v` as the component. The one exception is a Go-only
repo with no `publish.yml` ([below](#tag-shape-glob-trap)).

## Tag-shape glob trap

The `tags: ['*/v*']` filter is **single-segment**: `*` does NOT
match `/`. Tags like `sdk/ts/v0.2.0-alpha.0` (3-segment) silently
fail to trigger `publish.yml`. The release-please-action's
`component` field is what produces the tag prefix, so component
names with `/` in them are the trap.

✅ Good: `component: kit-ts` → tag `kit-ts/v0.2.0-alpha.0` → publish fires.
✗ Bad: `component: sdk/ts` → tag `sdk/ts/v0.2.0-alpha.0` → publish silent.

The `path` (manifest key) can contain `/` — only the `component`
must be a single segment.

Exception: a Go-only repo (no `publish.yml`, every package
`release-type: go`) has no glob to match, and a nested Go module
needs its full directory path as tag prefix
(`adapters/twilio/v0.1.0` is `<module>/adapters/twilio@v0.1.0`).
There the component is the directory path, `/` included. See
[single-language repo § Go-only](references/how-to/single-language-repo.md#go-only-what-you-still-need).

## Three-way name alignment

For each shipping component, keep three names identical:

```
release-please-config.json:packages.<path>.component
        ==
publish.yml:ecosystems.<KEY>
        ==
mirror repo basename (org/<name>)
```

The first equality is mechanical: the tag's prefix is the component,
and `publish-on-tag.yml` looks it up as an `ecosystems` key. The
second is hop-top's naming convention (see [Repo naming
convention](#repo-naming-convention)): the router reads `mirror:`
verbatim and nothing derives it from the component, so a mismatch
there is not caught and pushes to whatever slug `mirror:` names. Name
the key after the mirror (`kit-ts`, not `ts`) so the three move
together. A bare `ts:` key works only if the release-please component
is literally `ts` (tags `ts/v...`), which breaks the convention.

If the component and the key drift, `publish-on-tag.yml` finds no
`ecosystems[<component>]` entry for the tag's prefix and treats the
tag like an umbrella tag (next section): a `::notice::`, every publish
and mirror job skipped, a green run, and nothing published.
`release-please-preflight` fails the PR for a component with no
matching key, which is how you catch it before the tag.

## Umbrella / meta-component tags

Some release-please setups define an umbrella entry (the `.` root in
the manifest, e.g. `poly-cite`, `poly-uri`, `poly-kit`) that bumps
repo-level meta changes with no publish target. Its tag fires
`publish.yml` like any other; `publish-on-tag.yml` resolves the
component prefix against the caller's `ecosystems` map, finds no
match, and **skips cleanly with a `::notice::`** — every downstream
job no-ops via the empty `ecosystem` output. The workflow finishes
green with all publish jobs marked `skipped`. Do NOT add a stub
entry to `ecosystems` for the umbrella; the skip is the contract.

On the release-please side the umbrella needs `exclude-paths`
listing every language dir and every nested Go module, or their
commits bump it too ([bootstrap-checklist §
5](docs/bootstrap-checklist.md#5-configure-release-please)). Shape,
and the optional `!<umbrella>/v*` trigger exclusion that saves the
no-op run: [how-to/polyglot-repo.md § Root umbrella
package](references/how-to/polyglot-repo.md#4-decide-on-a-root-umbrella-package-optional).

## Bootstrap-mirror gotcha

`mirror-subtree.yml` force-pushes the mirror on every publish: the
split commit goes to the mirror's `main` with `--force`, and the tag
is pushed with `--force` too. Whatever the mirror's `main` held
before is replaced by the payload for that tag. The force is
required, not incidental: a root component (`dir: "."`) or a
`target-prefix` graft publishes one parentless commit per tag, so
consecutive publishes never fast-forward, and a re-pointed tag
(delete + recreate for a rerun) has to move on the mirror as well.

Consequence: the mirror's history is overwritten, and anything
committed to the mirror by hand is lost on the next tag. Treat
mirrors as read-only; never commit to one directly. Changes belong
in the source repo.

Bootstrap shapes:

1. **Empty mirror repo, or none at all**: the first tag's publish
   creates the repo if it is missing (`gh repo view || gh repo
   create`) and initialises `main`.
2. **Pre-registration mirror**: if you must seed `main` before the
   first tag (e.g. to register the repo on Packagist or claim a
   crates.io name), push a `git subtree split` of the source
   directory (root component: the HEAD tree minus `.github/workflows/`)
   so the registry sees the real manifest. Any seed works
   for the push itself, but the first tag replaces it: a
   hand-written `README.md`, placeholder commit or license-only seed
   does not survive.

## Re-runs use the tag's workflow snapshot, not main

When `publish.yml` fails on a tag and you fix the workflow on main,
**re-running the failed run still uses the workflow file from the
tag's commit, not current main**. Same for `workflow_dispatch` reruns
of an existing tag. The same applies to the reusable workflow
references (`@v0`, `@main`) — they're resolved at the original tag's
push time and frozen for the rerun.

Two paths to apply a main-side fix to an already-pushed tag:

- **Delete + recreate the tag at current main** — see
  [references/how-to/retrigger-failed-publish.md](references/how-to/retrigger-failed-publish.md).
  Reliable; works for both `publish.yml` and reusable-workflow fixes.
- **Cut a new patch tag with the fix included** — `gh release create
  <component>/v<next-patch>` after the fix lands on main. Use when
  the original tag is already published (npm/PyPI/etc. won't accept
  a re-publish of the same version anyway).

See [references/concepts/mental-model.md § Snapshot semantics](references/concepts/mental-model.md#snapshot-semantics)
for the full reasoning.

## Quick start (TL;DR)

Two workflow files in your repo. Full snippets:
[references/quick-start.md](references/quick-start.md).

```yaml
# .github/workflows/publish.yml
on:
  push:
    tags: ['*/v*']
  # Manual trigger: re-run a publish for an existing tag without re-pushing.
  # Note: GitHub Actions snapshots the workflow file at the tag's commit; a
  # `workflow_dispatch` rerun still replays against that snapshot. To pick up
  # fixes landed on main, delete + recreate the tag — see
  # `references/how-to/retrigger-failed-publish.md`.
  workflow_dispatch: {}

jobs:
  publish:
    permissions:
      contents: read
      id-token: write
    uses: hop-top/.github/.github/workflows/publish-on-tag.yml@v0
    secrets:
      NPM_REGISTRY_TOKEN:   ${{ secrets.NPM_REGISTRY_TOKEN }}
      CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}
      PACKAGIST_USERNAME:   ${{ secrets.PACKAGIST_USERNAME }}
      PACKAGIST_TOKEN:      ${{ secrets.PACKAGIST_TOKEN }}
      GH_MIRROR_PAT:        ${{ secrets.GH_MIRROR_PAT }}
    with:
      ecosystems: |
        pkg-ts:  { dir: ts,  ecosystem: ts,  package: "@org/pkg",  mirror: org/pkg-ts }
        # … pkg-py / pkg-rs / pkg-php / pkg (go) as needed
```

## First publish of a new package

Scoped registry tokens grant "publish update" on existing packages
but not "create new package in scope". The first publish of any
new `<scope>/<name>` MUST be done with a higher-privilege
credential — usually a local interactive session. After that first
publish lands, the standard CI token works for every subsequent
version bump.

Use the helper:

```sh
scripts/bootstrap-first-publish.sh npm   # @scope/name
scripts/bootstrap-first-publish.sh pypi  # new PyPI project
scripts/bootstrap-first-publish.sh cargo # new crates.io crate
```

It runs the right local build, verifies auth state, and publishes
with the equivalent of `--access public`. Run from the package
directory.

### npm

Automation tokens scoped to an org/scope can `publish` versions of
packages that already exist in the scope, but cannot create the
first one. First publish of a new `@scope/name`:

1. `npm login` locally as a user with `publish` on the scope.
2. `pnpm publish --access public` from the package dir
   (`--access public` is required for the very first publish; npm
   defaults new scoped packages to restricted).
3. Bind a trusted publisher immediately
   (`npm trust github @scope/name --repo <org>/<repo> --file publish.yml
   --allow-publish --yes`) so subsequent versions publish via OIDC —
   no token, no OTP, provenance included. See
   [how-to/npm-trusted-publishing.md](references/how-to/npm-trusted-publishing.md).
   `NPM_REGISTRY_TOKEN` remains the fallback for unbound packages.
   No further `--access public` needed — access is now a server-side
   property of the package.

### PyPI

Project-scoped API tokens cannot create new projects — by
definition they can only act on projects that already exist. The
first publish of a brand-new PyPI name has two options:

1. **Account-scoped token** (recommended for one-shot bootstrap):
   mint a token with scope "Entire account" at
   <https://pypi.org/manage/account/token/>, use it locally:

   ```sh
   uv build
   uv run twine upload dist/*
   ```

   After the project exists on PyPI, **delete the account-wide
   token** and mint a per-project token for CI.

2. **OIDC trusted publishing**: works for first publish too, but
   requires pre-registering the workflow on pypi.org via
   <https://pypi.org/manage/account/publishing/> with the future
   project name. PyPI ties the trusted publisher to a name string
   — you can register one before the project exists. After first
   publish, the entry becomes scoped to the now-claimed project.

   Cross-ref: `publish-py.yml` accepts `pypi-auth: oidc` or
   `pypi-auth: token`. OIDC requires the GitHub Environment
   binding (`pypi-environment`, default `pypi`).

### crates.io

Post-2023, crates.io API tokens carry crate-name scope restrictions
(`crates: <name>` or unrestricted). A scoped token cannot publish
a name it doesn't already include. First publish of a new crate
requires an **unrestricted** token OR a local `cargo login`
session.

Recommended:

1. Keep an unrestricted "bootstrap" token in your personal keyring
   (1Password, macOS Keychain) — NEVER in CI secrets.
2. `cargo login <bootstrap-token>` locally, then
   `cargo publish` from the crate dir.
3. After first publish, mint a name-scoped token for CI's
   `CARGO_REGISTRY_TOKEN` secret.

**Trusted publishing (preferred for CI).** Once the crate exists, add a
GitHub trusted publisher on crates.io (crate → Settings → Trusted
Publishing): owner, repository, workflow filename, optional environment.
Use the filename of the *caller's* top-level workflow (the one the tag
push triggers, e.g. `publish.yml`), not `publish-rs.yml`: crates.io
validates the OIDC `workflow_ref` claim, which names the caller. The
caller job needs `id-token: write`. `publish-rs.yml` then mints a
short-lived token via `rust-lang/crates-io-auth-action`; the
`CARGO_REGISTRY_TOKEN` secret is only a fallback and can be dropped.

The reasoning for "not in CI secrets": an unrestricted token can
publish to ANY crate name on the account. CI secrets are accessible
to anyone with `pull_request` against the repo via malicious
workflow edits in a branch. Keep blast radius small.

## Diagnosing first-publish failures

### npm 2FA in "Auth and writes" mode breaks CI publish

Symptom: CI publish fails with `ERR_PNPM_OTP_NON_INTERACTIVE` even
when `NPM_REGISTRY_TOKEN` is valid and the package already exists.
Often preceded by `Skipped OIDC: ... 404` in the same log — that
line means no trusted publisher is bound for the package, so pnpm
fell back to the token, which then hit the OTP wall.

Cause: 2FA is required on publish (account "Auth and writes" mode
or the package's publishing-access setting). CI has no interactive
session — no amount of token rotation fixes this.

Fix: bind a trusted publisher so CI publishes via OIDC — no OTP
involved. See
[how-to/npm-trusted-publishing.md](references/how-to/npm-trusted-publishing.md).
(Downgrading the account to "Auth only" 2FA also works but weakens
the account and keeps you on the token path, which npm is
deprecating.) Full error sequence:
[troubleshooting/ts.md § npm auth failure ladder](references/troubleshooting/ts.md#npm-auth-failure-ladder).

### Expired npm token returns HTTP 404, not 401/403

Symptom:
`pnpm: 404 Not Found - PUT https://registry.npmjs.org/@scope%2fname - Not found`.

This looks identical to "package doesn't exist in scope" or
"token lacks publish permission". It's actually "token expired" —
npm returns 404 instead of 401/403 to avoid leaking package
existence to unauthenticated callers.

Diagnostic: before assuming scope / permission issues, check the
token's expiry at
<https://www.npmjs.com/settings/~/tokens>. If expired, mint a
replacement, update the `NPM_REGISTRY_TOKEN` secret, and re-run
the failed workflow run. Long-term fix: bind a trusted publisher
and stop depending on token freshness —
[how-to/npm-trusted-publishing.md](references/how-to/npm-trusted-publishing.md).

## See also

- [`docs/bootstrap-checklist.md`](docs/bootstrap-checklist.md) — order of operations for a brand-new polyglot repo.
- [`docs/failure-modes.md`](docs/failure-modes.md) — extended symptom→cause→fix guide; covers each entry in the Common Pitfalls table with workflow-log excerpts, root-cause analysis, and what does NOT work.
- [`docs/browser-playbooks.md`](docs/browser-playbooks.md) — verbal step-by-step walkthroughs for web-side setup (PyPI trusted publisher, PyPI API token mint, Packagist registration, Packagist token mint, Packagist unmark abandoned, GitHub Environment creation, crates.io email verification).
- [`docs/architecture.md`](docs/architecture.md) — full control/data flow diagrams + design rationale.
- [`docs/generated-docs.md`](docs/generated-docs.md) — generated doc regions: metadata source, in-repo renderer, cog markers, staleness gate.
- [`docs/adr/`](docs/adr/) — architecture decision records.
- `custom-release-please` skill (separate) — the consumer-side release-please configuration concerns.
