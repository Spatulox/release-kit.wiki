# Release Notes

`publish` takes the body of the release from the project's `CHANGELOG.md` (or the file given by the `changelog` input), using [`changelog.sh`](Scripts#changelogsh).

## Which section is used

For the tag `v1.2.0_beta`, the first of these headings found is used:

1. `## v1.2.0_beta`: this exact tag
2. `## v1.2.0`: the version, shared by every channel
3. `## 1.2.0`: the version without `v`

Square brackets and anything after the first word of the heading are ignored, so the [Keep a Changelog](https://keepachangelog.com) style works:

```markdown
## [v1.2.0_beta] - 2026-11-12
```

The section runs until the next `## ` heading. Blank lines at its start and end are trimmed; everything else, including `### ` sub-headings, lists and links, is kept as is.

## Recommended layouts

**One section per version**, when betas and the release have the same notes:

```markdown
# Changelog

## v1.2.0

### New
- Dark mode.

### Fixed
- Crash on startup without network.
```

`v1.2.0_alpha`, `v1.2.0_beta`, `v1.2.0_rc` and `v1.2.0` all publish this section.

**One section per tag**, when each pre-release has its own notes:

```markdown
## v1.2.0

- Dark mode, crash fix on startup.

## v1.2.0_rc

- Fixed the colors of the dark mode in dialogs.

## v1.2.0_beta

- Dark mode (preview).
```

The order of the sections does not matter.

## Missing or empty section

By default, a missing or empty section is not an error: the run shows a warning and the release body is `No release notes for v1.2.0_beta.`

To make it an error, set `require-changelog: true`:

```yaml
jobs:
  tag:
    uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
    with:
      require-changelog: true    # fails before the build

  # ...

  publish:
    needs: [tag, build]
    if: needs.tag.outputs.dry-run != 'true'
    uses: Spatulox/release-kit/.github/workflows/publish.yml@v1
    with:
      tag: ${{ needs.tag.outputs.tag }}
      prerelease: ${{ needs.tag.outputs.prerelease == 'true' }}
      require-changelog: true    # fails instead of publishing default notes
```

- On `tag`, it fails the run **before the build**, so you don't wait for a long build to learn that you forgot the CHANGELOG. It is skipped in a [[dry run|Dry-Run]].
- On `publish`, it fails at the end instead of publishing default notes.

Setting it on `tag` is enough in practice; setting it on both does no harm. If your CHANGELOG is not at the root, give the same `changelog:` path to both jobs.

## Preview locally

From the project's folder, with release-kit cloned next to it:

```sh
bash ../release-kit/scripts/changelog.sh v1.2.0_beta CHANGELOG.md
```

It prints exactly the release body, or exits with code 1 and `No CHANGELOG entry for v1.2.0_beta` when there is no section.

## Editing the notes after the release

Fix `CHANGELOG.md`, push the commit, then either edit the release on GitHub, or move the tag and re-run:

```sh
git tag -f v1.2.0_beta && git push -f origin v1.2.0_beta
```

Pushing the moved tag starts a new run that rebuilds and [updates](Workflow-Reference#re-running-a-release) the release. Re-running the old run from the Actions tab is not enough: it checks out the commit the tag pointed to at the time, with the old CHANGELOG.
