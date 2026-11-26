# Versioning and Contributing

## Which version to use

Projects reference the **major tag** `@v1`:

```yaml
uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
```

`v1` is a moving tag that follows the latest `v1.x.y` release, so projects get fixes and new options without changes. Every `v1.x.y` is backward compatible: no input is removed or renamed, no output changes meaning, and the default behavior stays the same.

A breaking change is released as `v2`, with `kit-ref: v2` as the new default. Projects move to it by changing `@v1` to `@v2` after reading the [CHANGELOG](https://github.com/Spatulox/release-kit/blob/master/CHANGELOG.md).

To freeze an exact version, see [Recipes](Recipes#pin-an-exact-release-kit-version).

## History

| Version | Changes |
|---|---|
| v1.2.1 | English messages, step names and summaries; this wiki |
| v1.2.0 | `require-changelog` and `changelog` inputs on `tag.yml`; [[dry runs|Dry-Run]] with the `dry-run` output |
| v1.1.0 | `vX.Y.Z_alpha` tags |
| v1.0.0 | `tag.yml`, `publish.yml`, `parse-tag.sh`, `changelog.sh`, extracted from MyGesClient |

## Repository layout

```
.github/workflows/
  tag.yml        reusable: decodes the tag
  publish.yml    reusable: creates the GitHub release
  ci.yml         release-kit's own CI: shellcheck + tests
scripts/
  parse-tag.sh   tag -> key=value fields
  changelog.sh   tag -> CHANGELOG section
  dev-version.sh run number + sha -> dry-run fields
examples/
  release.yml    to copy into projects
  build.yml      to copy into projects and fill in
tests/
  run.sh         tests of the scripts
  fixtures/      CHANGELOG used by the tests
```

The logic lives in the scripts, which are tested; the workflows only wire them to GitHub.

## Development

```sh
bash tests/run.sh
shellcheck scripts/*.sh tests/run.sh
```

Both run in CI on every push to `master` and every pull request. The dpkg ordering tests run only where `dpkg` is installed.

When changing a workflow, test it from a real project: point its `release.yml` at your branch (`@my-branch`, with `kit-ref: my-branch`) and start a [[dry run|Dry-Run]], then push a test tag such as `v0.0.1_alpha` and delete the release and tag afterwards.

## Releasing release-kit

1. Add a `## vX.Y.Z` section to `CHANGELOG.md`.
2. Tag the version and move the major tag:

```sh
git tag v1.3.0 && git tag -f v1
git push origin v1.3.0 && git push -f origin v1
```

The repository must stay **public**: GitHub only lets other repositories call reusable workflows from a public repository (or from the same organization or enterprise, with access granted).
