# Recipes

Common setups, on top of the default `release.yml` / `build.yml` from [[Getting Started|Getting-Started]].

## Custom release title

The default title is `<repo name> <tag>`, e.g. `my-app v1.2.0_beta`:

```yaml
  publish:
    # ...
    with:
      tag: ${{ needs.tag.outputs.tag }}
      prerelease: ${{ needs.tag.outputs.prerelease == 'true' }}
      title: My App ${{ needs.tag.outputs.version }} (${{ needs.tag.outputs.channel }})
```

## Build with secrets

Signing keys, registry tokens, private dependencies: add `secrets: inherit` to the `build` job of `release.yml`, then use `${{ secrets.NAME }}` in `build.yml` as usual.

```yaml
  build:
    needs: tag
    uses: ./.github/workflows/build.yml
    secrets: inherit
    with:
      version: ${{ needs.tag.outputs.version }}
```

## Several platforms with a matrix

```yaml
jobs:
  build:
    strategy:
      matrix:
        include:
          - os: ubuntu-latest
            target: linux-x64
          - os: windows-latest
            target: windows-x64
          - os: macos-latest
            target: macos-arm64
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - run: ./build.sh "${{ inputs.version }}" "${{ matrix.target }}"   # -> dist/my-app-<version>-<target>.zip
        shell: bash
      - uses: actions/upload-artifact@v7
        with:
          name: release-${{ matrix.target }}
          path: dist/*
          if-no-files-found: error
```

Each matrix job uploads its own `release-<target>` artifact, and file names include the target, so nothing is overwritten when `publish` merges them.

## Linux packages with PackagingOnLinux

[PackagingOnLinux](https://github.com/Spatulox/PackagingOnLinux) builds `.deb`, `.rpm`, `.tar.gz`, AppImage, Flatpak, Snap and Windows packages from a `packaging.toml`, and has a reusable workflow that uploads them as `release-packages`. `build.yml` becomes:

```yaml
name: Build

on:
  workflow_call:
    inputs:
      debversion:   # 1.2.0~beta (1.2.0+dev.42.gabc1234 in a dry run)
        type: string
        required: true

jobs:
  packages:
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: ${{ inputs.debversion }}
      dockerfile: .github/build.Dockerfile   # or image: ubuntu:24.04
```

Remove the `tag`, `version` and `channel` lines from the `with:` of the `build` job in `release.yml`. See PackagingOnLinux's [`example-build.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/master/ci/github/example-build.yml) for a Windows `.exe` built on Windows then packaged, or one `.deb` per Ubuntu release.

## Write the version into the project

Most build tools want the version in a file. Set it in `build.yml`, before the build, without committing it:

```yaml
- run: npm version --no-git-tag-version "${{ inputs.version }}"          # package.json
- run: sed -i 's/^version = .*/version = "${{ inputs.version }}"/' Cargo.toml
- run: mvn -B versions:set -DnewVersion="${{ inputs.version }}"
```

In a [[dry run|Dry-Run]], `version` is the latest released version (`1.2.0`): use `debversion` or `tag` if dev builds must be told apart.

## Fail early without release notes

```yaml
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
    with:
      require-changelog: true
```

See [Release Notes](Release-Notes#missing-or-empty-section).

## CHANGELOG in another folder

Pass the same path to `tag` (when it uses `require-changelog`) and `publish`:

```yaml
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
    with:
      require-changelog: true
      changelog: docs/CHANGELOG.md

  publish:
    # ...
    with:
      tag: ${{ needs.tag.outputs.tag }}
      prerelease: ${{ needs.tag.outputs.prerelease == 'true' }}
      changelog: docs/CHANGELOG.md
```

## Attach only some artifacts

To keep intermediate artifacts out of the release, either name them without the `release-` prefix, or change the pattern:

```yaml
  publish:
    # ...
    with:
      tag: ${{ needs.tag.outputs.tag }}
      prerelease: ${{ needs.tag.outputs.prerelease == 'true' }}
      artifact-pattern: dist-*
```

## Do something after the release

Add a job that needs `publish`, for example to notify a Discord channel:

```yaml
  notify:
    needs: [tag, publish]
    runs-on: ubuntu-latest
    steps:
      - env:
          WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
          TAG: ${{ needs.tag.outputs.tag }}
          URL: ${{ github.server_url }}/${{ github.repository }}/releases/tag/${{ needs.tag.outputs.tag }}
        run: |
          curl -fsS -H 'Content-Type: application/json' \
            -d "{\"content\": \"Released $TAG: $URL\"}" "$WEBHOOK"
```

It is skipped in a dry run, since `publish` is.

## Re-release an existing tag manually

To rebuild and update the release of a tag without pushing anything (a flaky build, an expired artifact): **Actions → Release → Run workflow**, and pick the **tag** in "Use workflow from". The run is then exactly like the original tag push.

You can also give the tag explicitly, for instance to run the release from another branch:

```yaml
on:
  workflow_dispatch:
    inputs:
      tag:
        description: Tag to release (empty for a dry run)
        type: string
        default: ""

jobs:
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
    with:
      tag: ${{ inputs.tag }}
```

In that case the run's commit is the branch, not the tag: `build.yml` must check out the tag (`actions/checkout` with `ref: ${{ inputs.tag }}`), and `publish` reads the CHANGELOG of the branch.

## Pin an exact release-kit version

`@v1` follows the latest compatible version. To freeze it, pin both the workflows and their scripts:

```yaml
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1.2.0
    with:
      kit-ref: v1.2.0

  publish:
    uses: Spatulox/release-kit/.github/workflows/publish.yml@v1.2.0
    with:
      # ...
      kit-ref: v1.2.0
```

Without `kit-ref`, a workflow pinned at `v1.2.0` would still run the scripts of `v1`.
