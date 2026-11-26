# Getting Started

Adding release-kit to a project takes three files: `release.yml` (the pipeline, copied as is), `build.yml` (your build) and `CHANGELOG.md` (the release notes).

## 1. `release.yml`: the pipeline

Copy [`examples/release.yml`](https://github.com/Spatulox/release-kit/blob/master/examples/release.yml) to `.github/workflows/release.yml`. You normally don't change anything in it:

```yaml
name: Release

on:
  push:
    tags: ['v*']
  # Dry run from the Actions tab: everything is built, nothing is published.
  workflow_dispatch:

permissions:
  contents: write

jobs:
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
    # with:
    #   require-changelog: true   # fail before the build without a CHANGELOG.md section

  build:
    needs: tag
    uses: ./.github/workflows/build.yml
    with:
      tag: ${{ needs.tag.outputs.tag }}
      version: ${{ needs.tag.outputs.version }}
      channel: ${{ needs.tag.outputs.channel }}
      debversion: ${{ needs.tag.outputs.debversion }}

  publish:
    needs: [tag, build]
    if: needs.tag.outputs.dry-run != 'true'
    uses: Spatulox/release-kit/.github/workflows/publish.yml@v1
    with:
      tag: ${{ needs.tag.outputs.tag }}
      prerelease: ${{ needs.tag.outputs.prerelease == 'true' }}
      # title: MyProject ${{ needs.tag.outputs.tag }}   # default: "<repo name> <tag>"
      # require-changelog: true                         # default: just a warning
```

The three jobs:

| Job | Runs | Does |
|---|---|---|
| `tag` | release-kit's `tag.yml` | Decodes the tag into `version`, `channel`, `prerelease`, `debversion`. Fails on an invalid tag. |
| `build` | your `build.yml` | Builds the deliverables and uploads them as `release-*` artifacts. |
| `publish` | release-kit's `publish.yml` | Creates the GitHub release with those files and the CHANGELOG section. Skipped in a [[dry run|Dry-Run]]. |

`permissions: contents: write` is required: `publish` creates the release with the run's `GITHUB_TOKEN`.

The optional settings (`title`, `require-changelog`...) are described in the [[Workflow Reference|Workflow-Reference]].

## 2. `build.yml`: your build

Copy [`examples/build.yml`](https://github.com/Spatulox/release-kit/blob/master/examples/build.yml) to `.github/workflows/build.yml` and replace the `Build` step with your own build:

```yaml
name: Build

on:
  workflow_call:
    inputs:
      version:      # 1.2.0
        type: string
        required: true

jobs:
  linux:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Build
        run: make VERSION=${{ inputs.version }}   # -> dist/my-app-1.2.0.tar.gz

      - uses: actions/upload-artifact@v7
        with:
          name: release-linux
          path: dist/*
          if-no-files-found: error
```

Two rules, detailed in [[The Build Workflow|The-Build-Workflow]]:

- **Declare every input `release.yml` passes.** If your build only needs `version`, remove the `tag`, `channel` and `debversion` lines from the `with:` of the `build` job in `release.yml`. Passing an undeclared input is a workflow error.
- **Upload each file to ship in an artifact whose name starts with `release-`.**

## 3. `CHANGELOG.md`: the release notes

```markdown
# Changelog

## v1.0.0_beta

- First public beta.
```

The section matching the tag becomes the release body. A `## v1.0.0` section is used for every channel of 1.0.0 when there is no section for the exact tag. See [[Release Notes|Release-Notes]].

## 4. Release

```sh
git tag v1.0.0_beta
git push origin v1.0.0_beta
```

Follow the run in the **Actions** tab. The `tag` job's summary shows the decoded fields, and the `publish` job's summary links the release.

Before tagging, you can check that everything builds: **Actions → Release → Run workflow** starts a [[dry run|Dry-Run]].

## Migrating an existing release workflow

1. Move your existing build steps into `build.yml` and rename their artifacts `release-*`.
2. Replace your version computation with the `version` / `debversion` inputs.
3. Delete the project's own tag parsing and CHANGELOG extraction scripts: release-kit does it.
4. Remove the old release step (`softprops/action-gh-release`, `gh release create`...): `publish` does it.

A real-world example is MyGesClient's [`release.yml`](https://github.com/Spatulox/MyGesClient/blob/master/.github/workflows/release.yml) and `build.yml` (a Wails app: `.deb`, NSIS installer and portable `.exe`), the project release-kit was extracted from.
