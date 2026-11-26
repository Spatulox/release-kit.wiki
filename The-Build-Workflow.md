# The Build Workflow

`build.yml` is the project's own CI. release-kit calls it between `tag` and `publish`, and expects three things from it.

## 1. It is a reusable workflow

```yaml
on:
  workflow_call:
    inputs:
      tag:          # v1.2.0_beta  (v1.2.0_dev.42 in a dry run)
        type: string
        required: true
      version:      # 1.2.0
        type: string
        required: true
      channel:      # alpha | beta | rc | release  (dev in a dry run)
        type: string
        required: true
      debversion:   # 1.2.0~beta  (1.2.0+dev.42.gabc1234 in a dry run)
        type: string
        required: true
```

All inputs are strings. Declare only the inputs your build uses, and **remove the other ones from the `with:` of the `build` job in `release.yml`**: GitHub rejects a workflow that passes an input the called workflow does not declare.

The `prerelease` and `dry-run` outputs of `tag` can be passed too, if your build needs them: declare them as `string` inputs and add them to the `with:`.

`build.yml` may also have other triggers (`push`, `pull_request`) and be your regular CI, as long as its jobs don't rely on the inputs being set in those runs.

## 2. It uploads `release-*` artifacts

Each file to attach to the release goes into an artifact whose name starts with `release-`:

```yaml
- uses: actions/upload-artifact@v7
  with:
    name: release-linux
    path: dist/*
    if-no-files-found: error
```

`publish` downloads every artifact matching `release-*`, merges them into a single folder, and attaches every file to the release. With several jobs (Linux, Windows, macOS...), give each one its own artifact name: `release-linux`, `release-windows`, `release-macos`.

Things to know:

- **File names must be unique across artifacts.** Artifacts are merged into one folder: two `my-app.zip` from two jobs overwrite each other. Put the platform or the version in file names (`my-app-1.2.0-linux-x64.tar.gz`).
- **Keep files at the top level of the artifact.** A release only holds files: a folder inside an artifact makes the upload fail. Archive it first (`tar`, `zip`).
- **Intermediate artifacts are fine**, as long as their name does not start with `release-` (e.g. `windows-exe`, consumed by a later packaging job).
- **At least one file is required**: `publish` fails if no `release-*` artifact contains anything.
- The prefix can be changed with the [`artifact-pattern`](Workflow-Reference#publishyml) input of `publish`.

## 3. It builds the right commit

In a tag push, `actions/checkout` in `build.yml` checks out the tagged commit: nothing to do. When you pass a `tag` input yourself (see [Recipes](Recipes#re-release-an-existing-tag-manually)), check out that tag explicitly.

## Secrets

A called workflow does not get the caller's secrets by default. If your build signs binaries or pulls private dependencies, pass them from `release.yml`:

```yaml
  build:
    needs: tag
    uses: ./.github/workflows/build.yml
    secrets: inherit
    with:
      version: ${{ needs.tag.outputs.version }}
```

## Permissions

`build.yml` inherits the permissions of `release.yml` (`contents: write`). If a job needs more (`packages: write` to push a container image, `id-token: write` for signing), add them to `release.yml`'s `permissions:` block, and to the job in `build.yml` if it declares its own.

## Example: Linux and Windows

```yaml
name: Build

on:
  workflow_call:
    inputs:
      version:
        type: string
        required: true

jobs:
  linux:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: make dist VERSION=${{ inputs.version }}     # -> dist/my-app-1.2.0-linux-x64.tar.gz
      - uses: actions/upload-artifact@v7
        with:
          name: release-linux
          path: dist/*
          if-no-files-found: error

  windows:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./build.ps1 -Version ${{ inputs.version }}  # -> dist/my-app-1.2.0-windows-x64.zip
      - uses: actions/upload-artifact@v7
        with:
          name: release-windows
          path: dist/*
          if-no-files-found: error
```

More examples in [[Recipes]].
