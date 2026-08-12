Gondwana uses GitHub Actions and repository-level YAML configuration to automate several project-maintenance tasks.

These include:

- building and testing the engine
- validating NuGet packages
- producing downloadable binary artifacts
- publishing API documentation
- labeling pull requests
- formatting pull request titles and descriptions
- creating GitHub releases
- publishing packages to NuGet and GitHub Packages

Most of this automation lives under:

```text
.github/
├── labeler.yml
├── release.yml
└── workflows/
    ├── ci-master.yml
    ├── docs.yml
    ├── format-pr-title.yml
    ├── labeler.yml
    └── release.yml
```

There are two different kinds of YAML files here.

Files under `.github/workflows/` are **GitHub Actions workflows**. They define things that GitHub actually runs.

Files such as `.github/labeler.yml` and `.github/release.yml` are **configuration files**. They describe rules consumed by GitHub Actions or GitHub itself.

---

## Contents

- [Workflow overview](#workflow-overview)
- [CI — ci-master.yml](#ci--ci-masteryml)
- [Documentation — docs.yml](#documentation--docsyml)
- [PR labels — labeler.yml](#pr-labels--labeleryml)
- [PR title and description formatting](#pr-title-and-description-formatting)
- [Releases — release.yml](#releases--releaseyml)
- [Release-note configuration](#release-note-configuration)
- [Secrets and permissions](#secrets-and-permissions)
- [Where configuration ends and GitHub begins](#where-configuration-ends-and-github-begins)
- [Modifying a workflow](#modifying-a-workflow)
- [Troubleshooting](#troubleshooting)
- [Mental model](#mental-model)

---

## Workflow overview

At a high level, Gondwana's repository automation looks like this:

```mermaid
flowchart TD
    PR[Pull Request] --> LABEL[Label PR]
    PR --> FORMAT[Format PR title / description]
    PR --> CI[Build + Test + Pack]

    PUSH[Push to master] --> CI
    DOCS[Docs changed on master] --> DOCBUILD[Generate Doxygen docs]

    TAG[Push v* tag] --> RELEASE[Release workflow]

    CI --> ARTIFACT[CI binary artifact]
    DOCBUILD --> PAGES[gh-pages]
    RELEASE --> BUILD[Build + Pack]
    BUILD --> GHREL[GitHub Release]
    BUILD --> NUGET[NuGet.org]
    BUILD --> GHPKG[GitHub Packages]
    RELEASE --> PAGES
```

The important point is that these workflows serve different purposes.

**CI answers:**

> Does the current code build, test, package, and produce the expected binaries?

**Docs answers:**

> Can the current documentation be generated and published?

**PR automation answers:**

> Can routine repository housekeeping happen consistently without manual work?

**Release answers:**

> Can a tagged version become an actual Gondwana release?

---

# CI — `ci-master.yml`

File:

```text
.github/workflows/ci-master.yml
```

The CI workflow is Gondwana's main validation pipeline.

It runs when:

- code is pushed to `master`
- a pull request is opened
- a pull request receives new commits
- a pull request is reopened
- a draft pull request becomes ready for review

Documentation-only changes are excluded from the normal CI workflow where appropriate.

That keeps documentation updates from needlessly rebuilding the entire engine.

---

## CI environment

CI currently runs on:

```yaml
runs-on: ubuntu-latest
```

and installs:

```yaml
dotnet-version: '8.0.x'
```

Although Gondwana contains Windows-targeting projects, the workflow builds from Linux using:

```text
/p:EnableWindowsTargeting=true
```

This allows the repository to validate Windows-targeted assemblies without requiring the entire CI job to run on a Windows runner.

---

## Restore

The workflow performs both workload restoration and normal NuGet restoration.

Conceptually:

```text
restore workloads
       ↓
restore NuGet dependencies
       ↓
build
```

The normal restore explicitly uses the Release configuration.

This matters because some Gondwana projects contain runtime-specific dependencies whose assets are resolved differently depending on configuration.

The restore therefore includes:

```text
/p:Configuration=Release
```

before the later `--no-restore` build.

---

## Build

CI performs a full Release build:

```bash
dotnet build \
    --configuration Release \
    --no-restore \
    /p:EnableWindowsTargeting=true
```

If this fails, the rest of the validation pipeline does not represent a releasable repository state.

---

## Unit tests

The CI workflow explicitly runs:

```text
Testing/Gondwana.Tests/Gondwana.Tests.csproj
```

using the already-built Release output.

Conceptually:

```text
Build
  ↓
Gondwana.Tests
  ↓
Pack validation
```

This makes unit tests part of the normal pull-request and `master` validation path.

---

## Pack validation

CI also runs:

```bash
dotnet pack
```

but does **not** publish those packages.

This is deliberate.

CI answers:

> Could Gondwana be packaged successfully?

The release workflow answers:

> Should those packages actually be published?

Keeping those responsibilities separate prevents an ordinary pull request or push from accidentally becoming a package release.

---

## Published binaries

After validation, CI publishes selected Gondwana projects into temporary staging directories.

These include engine assemblies such as:

```text
Gondwana.dll
Gondwana.Audio.Midi.dll
Gondwana.Blazor.dll
Gondwana.Blazor.Hosting.dll
Gondwana.Hosting.dll
Gondwana.Input.SDL2.dll
Gondwana.Video.dll
Gondwana.Widgets.dll
Gondwana.WinForms.dll
Gondwana.WinForms.Hosting.dll
```

It also publishes selected executable projects, including tooling and demos.

The workflow then stages the exact downloadable files into an artifact directory and creates:

```text
Gondwana-binaries.zip
```

Finally, GitHub Actions uploads that ZIP as the workflow artifact:

```text
Gondwana-binaries
```

This is useful for testing a build without performing a formal Gondwana release.

---

# Documentation — `docs.yml`

File:

```text
.github/workflows/docs.yml
```

The documentation workflow publishes Gondwana's generated API documentation.

It can be started:

- manually with `workflow_dispatch`
- automatically when relevant documentation files change on `master`

The automatic path is restricted to:

```text
docs/**
.github/workflows/docs.yml
```

So a normal engine-code commit does not unnecessarily run the standalone documentation workflow.

---

## Version detection

Documentation uses **Nerdbank.GitVersioning**, through the `nbgv` command-line tool, to determine the package version:

```text
NuGetPackageVersion
```

That version is injected into the Doxygen configuration.

The Doxygen source configuration contains a placeholder:

```text
@PROJECT_VERSION@
```

which the workflow replaces with the actual version before generation.

For example, conceptually:

```text
@PROJECT_VERSION@
        ↓
     v1.2.3
```

This keeps generated API documentation tied to the engine version from which it was produced.

---

## Doxygen

The workflow installs Doxygen and generates the API documentation using the repository's Doxygen configuration under:

```text
docs/doxy/
```

A temporary generated configuration file is produced before Doxygen runs.

This avoids permanently rewriting the checked-in Doxygen configuration just to inject a version number.

---

## Publishing to `gh-pages`

Generated documentation is published to the repository's:

```text
gh-pages
```

branch.

The workflow:

1. generates the documentation
2. copies the finished `docs` tree to a temporary directory
3. fetches or creates `gh-pages`
4. clears the previous published contents
5. copies in the newly generated documentation
6. creates `.nojekyll`
7. commits the result
8. force-pushes it to `gh-pages`

The `.nojekyll` file tells GitHub Pages not to process the generated site through Jekyll.

That matters for generated documentation containing directory or filename conventions that Jekyll might otherwise treat specially.

---

# PR labels — `labeler.yml`

There are **two** files called `labeler.yml`, and they have different jobs:

```text
.github/workflows/labeler.yml
.github/labeler.yml
```

This distinction is worth remembering.

---

## `.github/workflows/labeler.yml`

This is the executable GitHub Actions workflow.

It runs for pull-request events such as:

- opened
- synchronized
- reopened
- marked ready for review

It invokes GitHub's `actions/labeler` action.

That action then reads:

```text
.github/labeler.yml
```

for the actual rules.

So the relationship is:

```mermaid
flowchart LR
    PR[Pull request changes] --> WF[workflows/labeler.yml]
    WF --> ACTION[actions/labeler]
    CONFIG[.github/labeler.yml] --> ACTION
    ACTION --> LABELS[PR labels]
```

---

## `.github/labeler.yml`

This file maps changed paths to Gondwana labels.

For example, changes under the core engine:

```text
Gondwana/**
```

map to:

```text
gondwana-core
```

Changes under:

```text
Gondwana.Widgets/**
```

map to:

```text
gondwana-widgets
```

Similar rules exist for:

- Avalonia
- Blazor
- WinForms
- audio
- hosting
- SDL2 input
- video
- CLI
- templates
- tooling
- demos
- documentation

Repository-maintenance files such as `.github/**`, `.props`, and `.json` can also receive the `chore` label.

---

## Multiple labels are possible

The rules are not mutually exclusive.

For example, a change under:

```text
Tooling/Gondwana.Cli/**
```

may match both a specific tooling label and the broader:

```text
tooling
```

classification.

That is intentional.

Labels can describe both the specific subsystem and its broader category.

---

# PR title and description formatting

File:

```text
.github/workflows/format-pr-title.yml
```

This workflow provides Gondwana's most sophisticated PR automation.

It uses the GitHub Copilot CLI to help standardize pull-request metadata.

---

## When it runs

The workflow listens to:

```text
pull_request_target
```

events including:

- opened
- reopened
- synchronize
- edited

However, it deliberately restricts execution further.

It only runs when the pull request:

- targets `master`
- originates from the same Gondwana repository

That second restriction is especially important.

`pull_request_target` workflows execute with permissions associated with the base repository. Running arbitrary fork-provided content in that context would be dangerous.

Gondwana therefore excludes fork-based pull requests from this Copilot automation.

---

## Conventional PR titles

The workflow checks whether the existing title already resembles a Conventional Commit title.

For example:

```text
feat(rendering): add image instance layers
```

or:

```text
fix(collisions): preserve frame collision override
```

The expected general structure is:

```text
type(scope): description
```

Supported types include:

```text
feat
fix
perf
refactor
docs
test
build
ci
chore
revert
```

A breaking change can use:

```text
type(scope)!: description
```

---

## Existing valid titles are preserved

The automation is not intended to fight the maintainer.

If a PR already has a valid conventional title, the workflow leaves it alone.

Likewise, before writing the generated title, it checks the live PR title again.

This prevents the workflow from overwriting a title that somebody manually corrected while the job was running.

---

## How Copilot gets context

The workflow does **not** simply hand Copilot the entire repository.

Instead, it constructs a limited context from:

- the branch's commit messages
- a changed-file summary from `git diff --stat`

Both are capped to reasonable sizes.

The resulting prompt asks Copilot to generate exactly one conventional title appropriate for the PR's eventual squash-merge commit.

This keeps the automation focused and limits unnecessary prompt size.

---

## Validation and fallback

Copilot's response is not blindly trusted.

The workflow validates the returned title against the required format.

It checks things such as:

- allowed Conventional Commit type
- lowercase description
- expected scope syntax
- reasonable description length
- no trailing period

If Copilot fails or returns an invalid response, the workflow attempts to use an existing conventional commit message from the branch.

If that also fails, it falls back to:

```text
chore(core): update pull request
```

In other words:

```text
Copilot suggestion
       ↓
validation
       ↓
valid? ── yes ──> use it
  │
  no
  ↓
conventional commit fallback
  │
  ↓
generic safe fallback
```

The workflow therefore treats AI output as a suggestion that must satisfy deterministic rules.

---

## PR descriptions

The same workflow can populate an empty PR body.

If the PR already contains a description, it leaves it alone.

If the body is blank, Copilot receives the same limited branch context and is asked to produce a concise Markdown summary consisting of two to four bullet points.

Again, the generated response is cleaned and constrained before being written.

The end result is that a newly opened Gondwana PR can automatically receive both:

- a conventional title
- a basic summary

while still preserving human-written metadata whenever it already exists.

---

# Releases — `release.yml`

File:

```text
.github/workflows/release.yml
```

The release workflow turns a Gondwana version tag into a published release.

It runs when GitHub receives a tag matching:

```text
v*
```

For example:

```text
v1.4.0
```

A tag is therefore not merely decorative in Gondwana.

It is an executable release event.

---

## Release flow

Conceptually:

```mermaid
flowchart TD
    TAG[Push v* tag] --> VERSION[Read NBGV version]
    VERSION --> BRANCH[Create release/vVERSION branch]
    BRANCH --> RESTORE[Restore]
    RESTORE --> BUILD[Release build]
    BUILD --> PACK[Pack NuGet packages]
    BUILD --> PUBLISH[Publish binaries]
    PUBLISH --> ZIP[Create release ZIP]

    PACK --> NUGET[NuGet.org]
    PACK --> GHPKG[GitHub Packages]

    ZIP --> GHREL[GitHub Release]
    CHANGELOG[CHANGELOG.md] --> GHREL

    BUILD --> DOXY[Doxygen]
    DOXY --> PAGES[gh-pages]
```

---

## Release branch

After determining the version through NBGV, the workflow creates or overwrites:

```text
release/v<version>
```

For example:

```text
release/v1.4.0
```

The branch points at the tagged release commit.

This provides a named branch corresponding to the release state in addition to the immutable Git tag.

---

## Restore, build, and pack

The release performs its own Release restore and build rather than assuming some previous CI job's output is still available.

It then packs the repository's packable projects into:

```text
./nupkgs
```

This separation is important.

CI may have already validated the same commit, but a release should remain reproducible from the tagged source itself.

---

## Release binaries

The workflow publishes the engine assemblies and selected executable projects.

Library assemblies are staged as DLLs.

Applications and tools that require runtime assets are staged as **full published directories**, not merely their `.exe` files.

That distinction is deliberate.

A standalone executable file is not necessarily a complete .NET application distribution.

Its associated:

- DLLs
- runtime configuration
- native dependencies
- assets

may be required as well.

The release workflow therefore preserves the complete publish folders for those projects.

---

## Binary ZIP

The staged output is packaged as:

```text
Gondwana-<version>-binaries.zip
```

For example:

```text
Gondwana-1.4.0-binaries.zip
```

That ZIP becomes an asset attached to the GitHub Release.

---

## Release notes come from `CHANGELOG.md`

The release workflow treats:

```text
CHANGELOG.md
```

as the source of truth for the GitHub Release body.

Before release creation, it extracts the newest release section from the changelog into:

```text
RELEASE_NOTES.md
```

The extraction supports both the newer git-cliff-style heading:

```text
# [version]
```

and the repository's older:

```text
# vX.Y.Z
```

format.

If no valid release notes can be extracted, the release fails instead of publishing an empty or misleading release.

This is intentional.

The expected release process updates the changelog **before the tag is created**, so the tagged commit contains the notes belonging to that release.

---

## GitHub Release

The workflow creates a GitHub Release using:

- the version tag
- the extracted changelog section
- the generated binary ZIP

The release is therefore built directly from the same tagged repository state described by its release notes.

---

## NuGet.org

Every ordinary `.nupkg` generated during packing is pushed to:

```text
nuget.org
```

using the repository secret:

```text
NUGET_API_KEY
```

Symbol packages are excluded from this particular file-selection command.

The publish command also uses:

```text
--skip-duplicate
```

which prevents an already-published identical version from causing the push step to fail solely because it already exists.

---

## GitHub Packages

The release also configures the repository's GitHub Packages NuGet feed and attempts to push the generated packages there.

Authentication uses GitHub's built-in:

```text
GITHUB_TOKEN
```

Unlike the NuGet.org publish, GitHub Packages publishing is treated as **best effort**.

If one or more GitHub Packages uploads fail, the workflow emits a warning and continues rather than invalidating the entire release.

That makes NuGet.org and the GitHub Release the more critical publication paths.

---

## Documentation during release

A release also regenerates Doxygen documentation and republishes the `gh-pages` branch.

This means a formal release refreshes the published API documentation even if the standalone docs workflow has not recently run.

The version injected into Doxygen is the release's NBGV version.

---

# Release-note configuration

File:

```text
.github/release.yml
```

This file should not be confused with:

```text
.github/workflows/release.yml
```

They are different things.

`workflows/release.yml` is Gondwana's executable release pipeline.

`.github/release.yml` is GitHub's configuration for **automatically generated release notes**.

It defines release-note categories based on labels.

For example:

```text
breaking-change
Semver-Major
```

belong under:

```text
Breaking Changes
```

Labels such as:

```text
enhancement
feature
Semver-Minor
```

belong under:

```text
New Features
```

and bug-related labels belong under:

```text
Fixes
```

There are also Gondwana-specific categories for:

- core
- widgets
- Avalonia
- Blazor
- WinForms
- audio
- hosting
- SDL2 input
- video
- tooling
- demos

Anything not otherwise classified can fall under:

```text
Other Changes
```

---

## Important current behavior

The current Gondwana release workflow does **not** use GitHub's generated release notes as the body of its automated release.

Instead, it explicitly supplies:

```text
RELEASE_NOTES.md
```

extracted from:

```text
CHANGELOG.md
```

So `.github/release.yml` remains useful GitHub release-note configuration, but it is **not currently the source of truth for the tag-driven Gondwana release workflow**.

The source of truth there is the changelog.

That is an important distinction when modifying release behavior.

---

# Secrets and permissions

Repository automation sometimes needs credentials, but secret values should never appear in these YAML files.

Gondwana primarily relies on two forms of authentication.

---

## `GITHUB_TOKEN`

GitHub automatically provides:

```text
GITHUB_TOKEN
```

to workflow runs.

It is used for repository-scoped operations such as:

- editing pull requests
- applying labels
- publishing GitHub Packages
- creating GitHub Releases
- pushing documentation when appropriate

Each workflow should request only the permissions it needs.

Examples include:

```yaml
permissions:
  contents: read
  pull-requests: write
```

or:

```yaml
permissions:
  contents: write
  packages: write
```

This is preferable to granting broad write access to every workflow.

---

## `NUGET_API_KEY`

Publishing to NuGet.org requires the repository secret:

```text
NUGET_API_KEY
```

The value itself must never be committed to the repository.

The workflow only references it by name:

```text
secrets.NUGET_API_KEY
```

The actual value is managed through GitHub repository settings.

---

## Copilot permissions

The PR-formatting workflow also requests:

```text
copilot-requests: write
```

because it invokes GitHub Copilot CLI during the workflow.

Again, that permission is isolated to the workflow that actually requires it.

---

# Where configuration ends and GitHub begins

Not every part of Gondwana's automation exists in source control.

The YAML files describe workflow behavior, but repository settings also matter.

Examples include:

- repository secrets
- GitHub Pages configuration
- branch protection
- Actions permissions
- available GitHub labels
- NuGet API credentials
- GitHub Packages permissions

This distinction is useful when troubleshooting.

If the YAML looks correct but a workflow still cannot perform an operation, the missing piece may be a GitHub repository setting rather than source code.

---

# Modifying a workflow

Workflow files should be treated as production infrastructure.

A small indentation error can disable a workflow.

A small permission change can give a workflow more access than intended.

A small trigger change can make something run far more often than expected.

The safest pattern is:

```text
create development branch
        ↓
modify workflow
        ↓
push branch
        ↓
inspect PR behavior
        ↓
merge when validated
```

For workflows that only execute on `master` or tags, some behavior cannot be fully exercised from a branch alone.

In those cases, review the trigger and permissions particularly carefully before merging.

---

## YAML indentation matters

YAML uses indentation to represent structure.

For example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

is not equivalent to:

```yaml
jobs:
build:
  runs-on: ubuntu-latest
```

The first describes a `build` job.

The second is structurally wrong for a GitHub Actions workflow.

There are few faster ways to turn sophisticated automation into expensive whitespace.

---

## Pin actions deliberately

Workflow dependencies are themselves versioned.

Examples currently used by Gondwana include actions such as:

```text
actions/checkout
actions/setup-dotnet
actions/upload-artifact
actions/labeler
```

When changing an action version, review its release notes and required runtime versions rather than simply changing the number because a newer one exists.

Infrastructure should be boring.

Boring infrastructure is usually infrastructure that works.

---

# Troubleshooting

When a workflow fails, start in GitHub's **Actions** tab.

Select the failed workflow run, then identify:

```text
workflow
   ↓
job
   ↓
step
   ↓
log output
```

That hierarchy matters.

A workflow can contain multiple jobs, and a job can contain many steps.

The useful error is usually near the end of the **first failed step**, not necessarily at the bottom of the entire workflow page.

---

## Common failure categories

### Restore failures

Look for:

- unavailable NuGet packages
- incorrect runtime identifiers
- configuration-dependent assets
- workload restoration failures

---

### Build failures

Treat these much like a local Release build failure.

Try reproducing locally with the same major options used by CI, especially:

```text
Release
EnableWindowsTargeting=true
```

---

### Test failures

The CI workflow directly runs `Gondwana.Tests`.

A failure here generally indicates that compilation succeeded but engine behavior no longer satisfies the tested contract.

---

### Permission failures

Errors involving:

```text
403
Resource not accessible by integration
permission denied
```

often point to workflow `permissions:` or repository Actions settings.

---

### NuGet publication failures

Check:

- whether `NUGET_API_KEY` exists
- whether it has expired
- whether the package version already exists
- whether the package ID is owned by the associated NuGet account

---

### GitHub Packages failures

The release workflow intentionally treats these as non-fatal.

A warning here does not necessarily mean the GitHub Release or NuGet.org publication failed.

Check the individual package push messages before assuming the entire release was unsuccessful.

---

### Documentation failures

Check:

- NBGV version detection
- Doxygen installation
- Doxygen warnings/errors
- generated configuration
- `gh-pages` push permissions

---

### Copilot PR automation failures

The PR formatting workflow contains deterministic fallback behavior.

A Copilot failure therefore does not automatically mean the entire PR workflow must fail.

Check whether the workflow:

1. received enough branch context
2. successfully invoked Copilot CLI
3. rejected the generated title during validation
4. selected a conventional commit fallback
5. ultimately used the generic fallback

This is a good example of the intended architecture: AI may assist repository automation, but deterministic code remains responsible for validating its output.

---

# Mental model

The simplest way to think about Gondwana's GitHub automation is:

| Concern | Source |
|---|---|
| Does Gondwana build and test? | `workflows/ci-master.yml` |
| Can API docs be regenerated? | `workflows/docs.yml` |
| What labels should a PR receive? | `workflows/labeler.yml` + `.github/labeler.yml` |
| Should PR metadata be normalized? | `workflows/format-pr-title.yml` |
| What happens when a version tag is pushed? | `workflows/release.yml` |
| How would GitHub categorize generated release notes? | `.github/release.yml` |

Or, more compactly:

```text
Pull Request
├── label it
├── normalize its metadata
└── build + test it

master
├── build + test
└── publish docs when docs change

v* tag
└── build release
    ├── create GitHub Release
    ├── publish NuGet packages
    ├── publish GitHub Packages
    └── regenerate API docs
```

These files are not part of the Gondwana engine runtime.

They are the machinery around the engine that keeps builds repeatable, pull requests organized, documentation current, and releases reproducible.