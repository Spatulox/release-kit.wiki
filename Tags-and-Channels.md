# Tags and Channels

A release is triggered by pushing a tag that starts with `v`. The `tag` job decodes it with [`parse-tag.sh`](Scripts#parse-tagsh).

## Accepted tags

The format is `vX.Y.Z`, optionally followed by `_alpha`, `_beta`, `_rc` or `_release`:

| Tag              | `version` | `channel` | `prerelease` | `debversion`  |
|------------------|-----------|-----------|--------------|---------------|
| `v1.2.0_alpha`   | `1.2.0`   | `alpha`   | `true`       | `1.2.0~alpha` |
| `v1.2.0_beta`    | `1.2.0`   | `beta`    | `true`       | `1.2.0~beta`  |
| `v1.2.0_rc`      | `1.2.0`   | `rc`      | `true`       | `1.2.0~rc`    |
| `v1.2.0_release` | `1.2.0`   | `release` | `false`      | `1.2.0`       |
| `v1.2.0`         | `1.2.0`   | `release` | `false`      | `1.2.0`       |

`v1.2.0` and `v1.2.0_release` are equivalent: use whichever you prefer.

## Rejected tags

Any other tag matching the `v*` trigger fails the run in the `tag` job, before anything is built:

| Tag | Why |
|---|---|
| `v1.2` | three numbers are required |
| `1.2.0` | the `v` is required (and the `v*` trigger does not fire anyway) |
| `v1.2.0-beta` | the separator is `_`, not `-` |
| `v1.2.0_beta2`, `v1.2.0_beta.1` | no number after the channel |
| `v1.2.0_dev` | `dev` is reserved for [[dry runs|Dry-Run]] |
| `v1` | moving major tags are not releases |

> One version can only have **one** release per channel: to publish a second beta of 1.2.0, bump the patch number (`v1.2.1_beta`) or re-run the workflow of `v1.2.0_beta` (it [updates](Workflow-Reference#re-running-a-release) the existing release).

## Channels

| Channel | GitHub release | Marked "latest" |
|---|---|---|
| `alpha` | pre-release | no |
| `beta` | pre-release | no |
| `rc` | pre-release | no |
| `release` | release | **yes** |
| `dev` | nothing is published ([[dry run|Dry-Run]]) | |

A pre-release is never marked "latest", so the "Latest" badge and `releases/latest` URLs always point at the latest stable version.

Your `build.yml` receives the channel as the `channel` input, for example to use a different app icon or update URL for betas:

```yaml
- run: ./build.sh --channel "${{ inputs.channel }}"
```

## `debversion`

`version` is the plain `X.Y.Z`. `debversion` is the version to give to Linux packages, where the order of versions matters for upgrades:

- Pre-releases use `~`, which dpkg (and rpm, and snap) sorts **before** the empty string: `1.2.0~alpha < 1.2.0~beta < 1.2.0~rc < 1.2.0`. A user who installed `1.2.0~rc` gets upgraded to `1.2.0`.
- Dry runs use `+`, which sorts **after**: `1.2.0 < 1.2.0+dev.3.gabc1234 < 1.2.0+dev.12.gabc1234`. Neither `-` nor `_` is used, as rpm rejects them in a version.

Use `debversion` for `.deb`, `.rpm`, AppImage, Flatpak or Snap versions, and `version` where a plain semver is expected (`package.json`, `Cargo.toml`, Windows file versions...).

## Pushing tags

```sh
git tag v1.2.0_beta          # lightweight or annotated (-a), both work
git push origin v1.2.0_beta
```

Push one tag per push: `git push --tags` with several new tags starts one run per tag. GitHub does not start any workflow for a push of more than three tags at once.

To delete a wrong tag before its release is published:

```sh
git push --delete origin v1.2.0_beta && git tag -d v1.2.0_beta
```

If the release was already published, delete it on GitHub too (`gh release delete v1.2.0_beta`).
