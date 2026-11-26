# release-kit

**release-kit** is a reusable, tag-driven release system for GitHub projects. Push a tag such as `v1.2.0_beta`, and GitHub Actions decodes it, runs the project's own build, then publishes a GitHub release with the built files and the matching section of `CHANGELOG.md`.

```
push tag v* ─► tag      release-kit   decodes the tag (version, channel, pre-release...)
             └► build    the project  its own CI: builds the deliverables
             └► publish  release-kit   GitHub release + notes from CHANGELOG.md
```

release-kit knows nothing about how a project is built. It decodes the tag, hands the version to the project's CI, then publishes whatever that CI uploaded. A Go binary, an npm tarball, a Wails installer or a set of `.deb`/`.rpm` packages are all released the same way.

> This wiki documents release-kit **v1.2.1** (referenced as `@v1`).

## What you get

- **One tag, one release**: `git tag v1.2.0_beta && git push origin v1.2.0_beta` is the whole release procedure.
- **Release channels**: `alpha`, `beta`, `rc` and `release`. Everything except `release` is published as a GitHub pre-release.
- **Package-ready versions**: a `debversion` output (`1.2.0~beta`) that dpkg, rpm and snap sort correctly.
- **Release notes from your CHANGELOG**: the `## v1.2.0_beta` (or `## v1.2.0`) section becomes the release body.
- **Early failure**: an invalid tag, or a missing CHANGELOG section if you ask for it, stops the run before anything is built.
- **Dry runs**: run the workflow from the Actions tab to build everything with a dev version, without publishing.
- **Re-runnable**: re-running a release updates it (notes, pre-release status, files) instead of failing.

## Pages

1. [[Getting Started|Getting-Started]]: add release-kit to a project and publish a first release
2. [[Tags and Channels|Tags-and-Channels]]: the accepted tags and what they become
3. [[The Build Workflow|The-Build-Workflow]]: the contract between release-kit and your `build.yml`
4. [[Release Notes|Release-Notes]]: how the CHANGELOG section is found
5. [[Dry Run|Dry-Run]]: build everything without publishing
6. [[Workflow Reference|Workflow-Reference]]: every input and output of `tag.yml` and `publish.yml`
7. [[Scripts]]: the shell scripts behind the workflows, usable locally
8. [[Recipes]]: secrets, several platforms, PackagingOnLinux, custom titles...
9. [[Troubleshooting]]: error messages and what to do
10. [[Versioning and Contributing|Versioning-and-Contributing]]: `@v1`, kit releases, tests

## Quick start

In your project:

```sh
mkdir -p .github/workflows
curl -fsSL -o .github/workflows/release.yml https://raw.githubusercontent.com/Spatulox/release-kit/v1/examples/release.yml
curl -fsSL -o .github/workflows/build.yml   https://raw.githubusercontent.com/Spatulox/release-kit/v1/examples/build.yml
```

Put your build in `build.yml`, upload the files to ship as artifacts named `release-*`, add a `## v1.0.0_beta` section to `CHANGELOG.md`, then:

```sh
git tag v1.0.0_beta && git push origin v1.0.0_beta
```

See [[Getting Started|Getting-Started]] for the details.
