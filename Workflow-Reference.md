# Workflow Reference

release-kit provides two reusable workflows, called from the project's `release.yml`:

```yaml
uses: Spatulox/release-kit/.github/workflows/tag.yml@v1
uses: Spatulox/release-kit/.github/workflows/publish.yml@v1
```

Both check out release-kit itself into `.release-kit/` to run its [[Scripts]], at the version given by `kit-ref` (`v1` by default).

## `tag.yml`

Decodes the tag and exposes its fields as outputs. Runs on `ubuntu-latest`, takes a few seconds.

### Inputs

| Input               | Type    | Default        | |
|---------------------|---------|----------------|-|
| `tag`               | string  | the run's tag  | Tag to decode. Empty and the run is not a tag push: [[dry run|Dry-Run]]. |
| `require-changelog` | boolean | `false`        | Fail here, before the build, if the CHANGELOG has no non-empty section for the tag. Ignored in a dry run. |
| `changelog`         | string  | `CHANGELOG.md` | Path of the CHANGELOG, used with `require-changelog`. |
| `kit-ref`           | string  | `v1`           | Version of release-kit whose scripts are used. |

### Outputs

All outputs are **strings**, including `prerelease` and `dry-run` (`"true"` / `"false"`): compare them with `== 'true'`.

| Output       | Example (tag `v1.2.0_beta`) | Example (dry run)       |
|--------------|-----------------------------|-------------------------|
| `tag`        | `v1.2.0_beta`               | `v1.2.0_dev.42`         |
| `version`    | `1.2.0`                     | `1.2.0`                 |
| `channel`    | `beta`                      | `dev`                   |
| `prerelease` | `true`                      | `true`                  |
| `debversion` | `1.2.0~beta`                | `1.2.0+dev.42.gabc1234` |
| `dry-run`    | `false`                     | `true`                  |

See [[Tags and Channels|Tags-and-Channels]] for every tag.

### What it does

1. Checks out the project, only when it needs it: with `require-changelog`, or in a dry run (full history and tags, to find the latest version).
2. Checks out release-kit at `kit-ref`.
3. Runs `parse-tag.sh` (or `dev-version.sh` in a dry run). An invalid tag fails the job with the script's message as an error annotation.
4. Writes the fields to the job summary, as a table titled "Release \`v1.2.0_beta\`" or "Dry run (nothing published)".
5. With `require-changelog`, outside a dry run: runs `changelog.sh` and fails if the section is missing or empty.

## `publish.yml`

Creates the GitHub release, or updates it. Runs on `ubuntu-latest`.

### Inputs

| Input               | Type    | Default             | |
|---------------------|---------|---------------------|-|
| `tag`               | string  | **required**        | Release tag: `${{ needs.tag.outputs.tag }}` |
| `prerelease`        | boolean | **required**        | `${{ needs.tag.outputs.prerelease == 'true' }}` |
| `title`             | string  | `<repo name> <tag>` | Release title |
| `artifact-pattern`  | string  | `release-*`         | Artifacts to attach (glob on their names) |
| `changelog`         | string  | `CHANGELOG.md`      | Path of the CHANGELOG |
| `require-changelog` | boolean | `false`             | Fail instead of publishing default notes when there is no section |
| `kit-ref`           | string  | `v1`                | Version of release-kit whose scripts are used |

`prerelease` is a **boolean** input while the `tag` output is a string: pass the comparison `needs.tag.outputs.prerelease == 'true'`, not the output itself.

### Requirements

- `permissions: contents: write` in the caller (`release.yml`).
- The tag exists on GitHub: the release is created with `--verify-tag`, so it never creates a tag by itself.
- At least one file in the `release-*` artifacts.

### What it does

1. Checks out the project (for the CHANGELOG) and release-kit.
2. Downloads every artifact matching `artifact-pattern` into one folder (`merge-multiple`), and lists the files. Fails if there are none.
3. Extracts the release notes with `changelog.sh` (see [[Release Notes|Release-Notes]]). Missing section: warning and `No release notes for <tag>.`, or failure with `require-changelog`.
4. Creates the release with the files, the notes and the title:
   - pre-release (`prerelease: true`): marked pre-release, **not** latest;
   - release: marked **latest**.
5. Writes a link to the release in the job summary.

### Re-running a release

If the release already exists (re-run of a failed or partial run, tag moved and pushed again...), `publish` updates it instead of failing:

- title, notes and pre-release status are replaced;
- files are uploaded with `--clobber`: files with the same name are overwritten, new ones are added.

Files of the existing release that the new build no longer produces are **kept**: delete them on GitHub if needed. The "latest" flag is not changed by an update.
