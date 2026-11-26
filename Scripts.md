# Scripts

The workflows are thin wrappers around three Bash scripts in [`scripts/`](https://github.com/Spatulox/release-kit/tree/master/scripts). They only need Bash, `awk` and `git`, so you can run them locally to preview what a release will do, or reuse them in another CI.

Clone release-kit next to your project to use the commands below as is:

```sh
git clone https://github.com/Spatulox/release-kit.git ../release-kit
```

## `parse-tag.sh`

Decodes a release tag.

```sh
$ bash ../release-kit/scripts/parse-tag.sh v1.2.0_beta
tag=v1.2.0_beta
version=1.2.0
channel=beta
prerelease=true
debversion=1.2.0~beta
```

- Accepted tags: `vX.Y.Z_alpha`, `vX.Y.Z_beta`, `vX.Y.Z_rc`, `vX.Y.Z_release`, `vX.Y.Z` (see [[Tags and Channels|Tags-and-Channels]]).
- Output: `key=value` lines, ready to append to `$GITHUB_OUTPUT`.
- Invalid tag: exit code 1, and on stderr:
  `Invalid tag 'v1.2.0-beta' (expected: vX.Y.Z_alpha, vX.Y.Z_beta, vX.Y.Z_rc, vX.Y.Z_release or vX.Y.Z)`

## `changelog.sh`

Prints the CHANGELOG section of a tag: the release notes `publish` will use.

```sh
$ bash ../release-kit/scripts/changelog.sh v1.2.0_beta CHANGELOG.md
### New
- Dark mode.
```

- Usage: `changelog.sh <tag> [CHANGELOG.md]` (the file defaults to `CHANGELOG.md` in the current folder).
- Looks for `## <tag>`, then `## vX.Y.Z`, then `## X.Y.Z` (see [[Release Notes|Release-Notes]]).
- An empty section prints nothing and exits with code 0. The workflows treat empty output as a missing section.
- No section: exit code 1, `No CHANGELOG entry for <tag>` on stderr.
- No file: exit code 1, `File not found: <file>` on stderr.

## `dev-version.sh`

Computes the version of a [[dry run|Dry-Run]], in the same format as `parse-tag.sh`. Run it inside the project's repository.

```sh
$ bash ../release-kit/scripts/dev-version.sh 42 "$(git rev-parse HEAD)"
tag=v1.2.0_dev.42
version=1.2.0
channel=dev
prerelease=true
debversion=1.2.0+dev.42.gabc1234
```

- Usage: `dev-version.sh <run number> <commit sha>`. The run number must be an integer, the sha 7 to 40 lowercase hex characters.
- The base version is the latest tag matching `vX.Y.Z[_alpha|_beta|_rc|_release]` reachable from `HEAD`, sorted by version; `0.0.0` without one.
- Needs the tags: in CI, check out with `fetch-depth: 0`.

## Using them in another CI

The scripts don't depend on GitHub. In a GitLab CI job, for example:

```yaml
release:
  rules:
    - if: $CI_COMMIT_TAG =~ /^v/
  script:
    - git clone --depth 1 --branch v1 https://github.com/Spatulox/release-kit.git /tmp/release-kit
    - eval "$(bash /tmp/release-kit/scripts/parse-tag.sh "$CI_COMMIT_TAG")"
    - echo "Building $version ($channel), package version $debversion"
    - bash /tmp/release-kit/scripts/changelog.sh "$CI_COMMIT_TAG" > notes.md || true
```

`eval` works because every value is a plain word (digits, letters, `.`, `_`, `~`, `+`).
