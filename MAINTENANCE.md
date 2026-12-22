# Maintenance

How changes reach the swift-library repositories, and the GitHub settings that
enforce it. A change to any setting, ruleset, App, or credential updates this
file in the same pull request.

## Change Flow

1. Work on a branch. Maintainer commits use the owner's unified noreply
   identity (`showxu <10173746+showxu@users.noreply.github.com>`) with local
   SSH signing enabled for convenience. Attribution trailers never appear.
2. Run the affected repository's declared validation before pushing. This
   repository's local checks are in [Contributing](CONTRIBUTING.md).
3. Open a pull request against `master`. Its title and commit subjects follow
   Conventional Commits: `type(scope)!: subject`, with optional scope and `!`.
   Types are `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
   `revert`, `style` and `test`.
4. Merge only when every required check is green and every review thread is
   resolved: each automatic review finding is fixed or answered on the pull
   request.
5. Squash-merge the reviewed head commit with an empty body, for example
   `gh pr merge <number> --squash --match-head-commit <sha> --body ''`.
   Without `--body ''`, `gh` sends GitHub's default body, which carries the
   branch's commit messages and trailers, instead of the repository's blank
   setting.

External pull requests and bot-authored changes are welcome. Pull-request
policy checks the title, added content and added or modified file paths, as
defined in [shared policy workflow](https://github.com/swift-library/github-workflows#calling-validation-and-policy).
Default-branch push policy checks Conventional Commit subjects, attribution
rules and private paths. Dependabot, updater Apps and GitHub Actions may author
changes.
Bare AI product names are restricted in PR titles, commit subjects and source
code (unless listed in `allow-terms`) while permitted in documentation, skills
and agent configuration files.

## Repository Scope

All self-owned repositories use `master` and these shared standards.

### Upstream Forks

GitHub forks of upstream projects are outside the organization rulesets and the
public catalog, and follow this shared fork convention:

- Keep the upstream default branch (for example `main` or `gfm`) as an
  unmodified fast-forward mirror of upstream.
- Maintain Swift Library patches on `fork/swift-library`.
- Keep per-fork truth in a root `FORK.md` (upstream base commit or tag, patch
  boundaries and invariants, sync procedure, and validation commands) and route
  to it from a `## Fork Maintenance` section in `AGENTS.md`.
- Keep upstream `README.md` unmodified (`0 diff`) by default; add only a brief
  top-level pointer to `FORK.md` when a consumer-facing fork must replace
  upstream installation snippets.
- Fork tag immutability and consumer pinning rules live in
  [Versioning](VERSIONING.md#consumers-and-pins).

## Signing

Enable local SSH commit and tag signing for convenience using one unified
noreply identity and SSH signing key on GitHub:

```sh
git config --global user.name showxu
git config --global user.email 10173746+showxu@users.noreply.github.com
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/signing_key.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Register that SSH public key as a signing key on each GitHub instance. Commit
signature verification is not enforced as a blocking ruleset or CI gate so
web squash merges and cross-instance pushes remain frictionless without leaking
private host identities. Verify local commits with `git verify-commit HEAD` and
tags with `git verify-tag X.Y.Z`.
Release tags use the annotated format in [Versioning](VERSIONING.md#tags).

## GitHub Settings

**Presentation.** The organization account description follows the promise
heading in `profile/catalog.json`. Repository descriptions and topics follow
the copy rules in [DESIGN.md](DESIGN.md); each README tagline equals its
repository description. Verify these fields after publication.

**Merging.** Squash merge only, with the pull request title as the commit
subject and an empty commit body. Merge commits and rebase merges
are off, and merged branches are deleted.

**Workflow token.** The default `GITHUB_TOKEN` permission is `read`, and
workflows cannot approve pull requests, at organization and repository level.
Each workflow declares the permissions it needs.

**Rulesets.** Every public self-owned repository has two active rulesets:

- `default branch` on `~DEFAULT_BRANCH`, with `OrganizationAdmin` (`always`)
  bypass for locally verified fast-forward updates and cross-instance
  promotions (never force-pushing `master`): `deletion`, `non_fast_forward`,
  `pull_request` (squash only, zero approvals, review threads resolved), and
  `required_status_checks` for each repository's declared checks in
  [.github/settings-declaration.json](.github/settings-declaration.json),
  each bound to GitHub Actions;
- `Immutable release tags` on bare SemVer `refs/tags/[0-9]*.[0-9]*.[0-9]*` tags,
  with no bypass actors, as required by [VERSIONING.md](VERSIONING.md#immutable-tags).

These rulesets own branch protection. Legacy branch-protection rules are absent;
overlapping rules can otherwise retain a branch lock or a different approval
requirement. Migrate a legacy rule only after verifying the active ruleset,
including its required checks, signatures and pull-request requirements.

Per-repository required check contexts live solely in
[.github/settings-declaration.json](.github/settings-declaration.json) (`repositories.<owner/repo>.required_checks`).

`policy / policy` comes from the `policy` job in `source-policy.yml`, which
includes pull-request title edits. Validation callers run on `opened`,
`synchronize`, `reopened`, `master` pushes and manual dispatch. Each caller
cancels superseded runs using its workflow name and pull-request number or
branch ref; release and publication runs are never cancelled. See
[github-workflows](https://github.com/swift-library/github-workflows#calling-validation-and-policy)
for the caller contract. Check `.github/settings-declaration.json` against
active rulesets before upgrading callers, and verify the resulting check names
on their pull requests.

A renamed or added CI job updates its ruleset and
`.github/settings-declaration.json` in the same sitting; until then every pull
request in that repository waits on the old name.

**Apps.**

| App | Permissions | Installed on | Credentials | Stored in |
| --- | --- | --- | --- | --- |
| ChatGPT Codex Connector | actions, contents, issues, pull requests, workflows: write; checks, statuses, metadata: read | All repositories | Managed by OpenAI | None in GitHub |

No secrets or variables exist at organization or repository level.

### Settings declaration

The [organization checker](https://github.com/swift-library/github-workflows#organization-checks)
reads [.github/settings-declaration.json](.github/settings-declaration.json).
Family defaults own the API parameters; each repository entry owns its
description, topics, branch, required checks and release-tag patterns. Changes
to the declaration accompany the corresponding GitHub setting change.

This repository's caller uses public mode to compare catalog membership and
About descriptions. Online mode additionally checks repository settings,
workflow-token permissions, private vulnerability reporting and complete
branch/tag rulesets. It requires an administrative read token. The checker uses
read-only API requests; unavailable observations and drift fail the check.

The supplemental legacy-protection, Actions credential metadata and App fields
record family policy for maintainer review; the shared checker validates the
`defaults` and `repositories` sections.

## Automatic Review

Codex is the selected advisory reviewer. Its GitHub App is installed on all
repositories; automatic review activation is pending in Codex settings.
Repository rules live in the `## Code Review Rules` section of `AGENTS.md`,
with area-specific rules in nested guides. Required checks enforce the merge
gate, and the ruleset requires every review thread to be resolved before merging.

## Tool Release Updates

`homebrew-tap` checks published releases for the tools in its metadata catalog.
The scheduled workflow verifies candidates with read permissions, then uses a
separate job with `issues: write` to open a release notice. Open and closed
notices identify releases by repository and Release ID to prevent repeats.
Maintainers review each candidate and update the tap through the normal signed
pull-request flow. See the tap's
[Release Updates](https://github.com/swift-library/homebrew-tap/blob/master/Documentation/ReleaseUpdates.md)
for validation and publication steps.

## Package Template

New packages are created from `swift-package-template`, which is published
one way from its producers. The paths declared in [.github/template-composition.json](.github/template-composition.json) are generated from each
producer's latest `[v]MAJOR.MINOR.PATCH` release; the template owns the rest of
its files, including `Package.swift`, `Sources`, `Tests`, `VERSION` and
`CHANGELOG.md`.

- Generated paths are never edited in the template. Change the producer and
  release it; the next publication carries the change.
- After a producer release, run the
  [template publisher](https://github.com/swift-library/github-workflows#package-template-publication)
  from checkouts of this repository and the template at their default
  branches. It regenerates every declared path from each producer's latest
  release and opens one pull request in the template, which the template's
  required checks gate. No App holds credentials for cross-repository pull
  requests, so a maintainer runs it with their own.
- Standard files that no generator produces, such as `LICENSE.txt`, `NOTICE`,
  `.swift-format`, `.spi.yml`, `.gitignore` and `.github/dependabot.yml`, follow
  these standards and are maintained by the repository steward, like every
  other repository's. The CI callers pin github-workflows by commit.
- Packages created from the template own their copies. Documentation rule
  changes reach them through each package's documentation audit.

Each generator names its producer repository, the command run from the root
of that repository's release checkout, and the template path of each file it
generates. In the command, `{template}` is the template checkout, `{output}`
an empty directory that receives the generated files and `{declaration}` this
repository's checkout. Every generator from one repository runs from the same
release.

The composition manifest lives in [.github/template-composition.json](.github/template-composition.json).
