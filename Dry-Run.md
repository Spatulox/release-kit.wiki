# Dry Run

A dry run builds everything as a release would, with a development version, and publishes nothing. Use it to check that the build works before tagging.

## Starting one

The example `release.yml` has a `workflow_dispatch` trigger: **Actions → Release → Run workflow**, pick a branch, **Run workflow**.

> Pick a **branch** in the "Use workflow from" list. Picking a **tag** there is not a dry run: the run is then a regular release of that tag, and publishes it.

Any run of `release.yml` that is **not a tag push** and gives **no `tag` input** to `tag.yml` is a dry run. So if you add a `pull_request` trigger, every pull request gets a full build too:

```yaml
on:
  push:
    tags: ['v*']
  workflow_dispatch:
  pull_request:
```

## What the build receives

`tag` computes a development version from the latest release tag (`vX.Y.Z` or `vX.Y.Z_<channel>`) reachable from the commit, or `0.0.0` when there is none. With `v1.2.0_beta` as the latest tag, run number 42 and commit `abc1234...`:

| Output       | Value                       |
|--------------|-----------------------------|
| `tag`        | `v1.2.0_dev.42`             |
| `version`    | `1.2.0`                     |
| `channel`    | `dev`                       |
| `prerelease` | `true`                      |
| `debversion` | `1.2.0+dev.42.gabc1234`     |
| `dry-run`    | `true`                      |

- The run number (`github.run_number`) increases with each run of the workflow, so successive dev builds are ordered.
- `debversion` uses `+`, which sorts **after** `1.2.0` for dpkg, rpm and snap, and contains neither `-` nor `_` (rejected by rpm).
- The version is the latest **reachable** tag: on a branch that was forked before `v1.3.0`, it is still based on the tag before that. Tags are sorted by version, not by date.
- Moving tags like `v1` are ignored.

The `tag` job's summary shows these values under "Dry run (nothing published)".

## What is skipped

`publish` is skipped by its condition in `release.yml`:

```yaml
  publish:
    needs: [tag, build]
    if: needs.tag.outputs.dry-run != 'true'
```

Keep this `if`. Without it, `publish` would try to publish the `v1.2.0_dev.42` tag, which does not exist, and fail.

`require-changelog` on `tag` is skipped too, as a dev version has no CHANGELOG section.

## Getting the files

The build's artifacts are attached to the run: download them from the run's **Summary** page, under **Artifacts**. They are kept for the repository's artifact retention period (90 days by default).

## Preview locally

From the project's folder:

```sh
bash ../release-kit/scripts/dev-version.sh 42 "$(git rev-parse HEAD)"
```

In CI, `tag` fetches the full history and tags for this (`fetch-depth: 0`). A shallow local clone without tags gives `0.0.0`.
