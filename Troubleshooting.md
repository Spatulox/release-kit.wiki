# Troubleshooting

Find the failing job in the run, and the message in its annotations or log.

## The workflow does not start

- **The tag does not start with `v`**: the `v*` trigger ignores it.
- **The tagged commit has no `release.yml`**: for a tag push, GitHub reads the workflow from the tagged commit. Tag a commit that contains `.github/workflows/release.yml`.
- **More than three tags pushed at once**: GitHub creates no event at all. Push tags one by one.
- **Actions are disabled** for the repository or for workflows from other repositories (Settings → Actions → General).

## `tag` job

### `Invalid tag 'v1.2.0-beta' (expected: vX.Y.Z_alpha, vX.Y.Z_beta, vX.Y.Z_rc, vX.Y.Z_release or vX.Y.Z)`

The tag does not follow the [[accepted format|Tags-and-Channels]]. Delete it and push a valid one:

```sh
git push --delete origin v1.2.0-beta && git tag -d v1.2.0-beta
git tag v1.2.0_beta && git push origin v1.2.0_beta
```

### `No '## v1.2.0_beta' section (nor '## v<version>', nor '## <version>') in CHANGELOG.md: nothing is built`

`require-changelog: true` is set and the CHANGELOG has no section, or an empty one, for this tag. Add it, commit, move the tag to that commit and push it again:

```sh
git tag -f v1.2.0_beta && git push -f origin v1.2.0_beta
```

Check with `bash ../release-kit/scripts/changelog.sh v1.2.0_beta CHANGELOG.md`. The heading must be a level-2 heading (`## `) whose first word is the tag or version.

## `build` job

### `Invalid input, debversion is not defined in the referenced workflow.`

`release.yml` passes an input that `build.yml` does not declare. Either declare it under `on.workflow_call.inputs` in `build.yml`, or remove the line from the `with:` of the `build` job in `release.yml`. See [[The Build Workflow|The-Build-Workflow]].

### `Input version is required, but not provided while calling.`

The opposite: `build.yml` declares a required input that `release.yml` does not pass. Add it to the `with:`.

### The build fails

That is the project's own CI: fix it, then [[dry run|Dry-Run]] from the Actions tab until it passes, then move the tag and push it again (or re-run the failed jobs if the fix was not in the code).

## `publish` job

### `No files in the 'release-*' artifacts: the build CI must upload them under that name`

No artifact matched `artifact-pattern`, or the matching ones are empty. Check the artifact names in `build.yml` (`name: release-linux`, not `linux`), and add `if-no-files-found: error` to `upload-artifact` so that a wrong `path` fails the build instead.

### `No '## v1.2.0_beta' section in CHANGELOG.md` (warning)

The release was published with `No release notes for v1.2.0_beta.` as its body. Add the section, then edit the release on GitHub, or move the tag and push it again. With `require-changelog: true` on `publish`, this is an error and nothing is published.

### `HTTP 403: Resource not accessible by integration`

The `GITHUB_TOKEN` cannot write releases. Add to `release.yml`:

```yaml
permissions:
  contents: write
```

If it is there, the organization may restrict what workflows can do (Settings → Actions → General → Workflow permissions).

### `tag v1.2.0_dev.42 doesn't exist in the repo, aborting due to --verify-tag flag`

`publish` ran in a [[dry run|Dry-Run]]. Restore its condition in `release.yml`:

```yaml
  publish:
    needs: [tag, build]
    if: needs.tag.outputs.dry-run != 'true'
```

With an explicit `tag` input, the same message means that the tag was not pushed to GitHub.

### Files missing from the release, or the wrong file

Artifacts are merged into one folder: files with the same name from two artifacts overwrite each other. Put the platform in file names. Files of a previous run that the build no longer produces stay attached to a re-run release: delete them on GitHub.

### The release is not marked "latest"

Only the `release` channel (`vX.Y.Z` or `vX.Y.Z_release`) is marked latest. Updating an existing release does not change its latest flag: set it on GitHub (Edit → "Set as the latest release").

## Calling release-kit

### `failed to fetch workflow: workflow was not found`

The `uses:` path or ref is wrong. It must be exactly `Spatulox/release-kit/.github/workflows/tag.yml@v1` (or `publish.yml`), with an existing tag or branch after `@`.

### Scripts don't match the workflow version

The workflows run the scripts of `kit-ref` (`v1` by default), not the version in `uses:`. When pinning a version in `uses:`, set the same `kit-ref`. See [Recipes](Recipes#pin-an-exact-release-kit-version).
