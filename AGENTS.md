# AGENTS.md

This repository builds and publishes the `plone/nick` container image. It holds
no Nick code: Nick is developed in [`plone/nick`](https://github.com/plone/nick)
and published to npm as `@plone/nick`. See [README.md](./README.md) for the
repository layout and what each change publishes.

## Making a release

"Prepare Nick X.Y.Z" means: add the release folder of that Nick version, with its
lockfile, and open a pull request. Merging the pull request publishes the image.
There are no git tags in this repository.

### 1. Check that the version is on npm

```bash
npm view @plone/nick versions --json
```

A git tag or GitHub release in `plone/nick` is not enough: the lockfile resolves
`@plone/nick` from npm. If the version is not listed, stop and say so. Do not
commit a release folder without its lockfile: release builds install with
`--frozen-lockfile` and fail without one.

### 2. Create the release folder

Work on a branch named `release<version>`, like `release3.1.1`. Never commit to
`main`.

```bash
make new-release VERSION=3.1.1
```

This runs [scripts/new-release.sh](./scripts/new-release.sh), then `make lock`:

- creates `<series>/<version>/package.json`, copied from the newest release of
  the series (for example `3.1/3.1.1/` from `3.1/3.1.0/`);
- for the first release of a series (like `3.2.0`), also copies the `Dockerfile`
  and `_shared/` of the newest series into the new series folder;
- updates `version.txt` when the release is stable and newer than it. A
  prerelease (`3.2.0-alpha.1`) never touches `version.txt`;
- resolves `<series>/<version>/pnpm-lock.yaml` in the Node image of the series,
  using Docker (see [scripts/update-lock.sh](./scripts/update-lock.sh)).

If the lock step failed because the version was not on npm yet, run it on its
own once it is:

```bash
make lock VERSION=3.1.1
```

Check the lockfile: its `overrides` and `importers` must pin `@plone/nick` to the
new version.

### 3. Check the build (optional, needs Docker)

```bash
make build-image VERSION=3.1.1
```

```bash
make lint
```

The pull request workflow builds and smoke-tests the affected releases anyway.

### 4. Commit and open the pull request

A release commit holds only the new release folder, plus `version.txt` (and the
new series folder for the first release of a series). Use the message:

```
Release image 3.1.1
```

Open the pull request against `main` with the same title. Another maintainer
merges it; merging publishes `plone/nick:3.1.1` and moves `3.1`, `3` and `latest`
as [README.md](./README.md#images) describes.

## Other release tasks

- **Fix a dependency of a published release**: run `make lock VERSION=<version>`
  and review the lockfile diff, since it resolves the whole tree again. Merging
  republishes that image in place.
- **Change `_shared/` or a series `Dockerfile`**: merging rebuilds every stable
  release of that series. Prereleases are frozen and do not rebuild.
- **Final release after prereleases**: remove the prerelease folders of that
  version in the same pull request. Their images stay published.
- **Failed publish**: the next merge does not pick it up. Run the "Release new
  Docker image" workflow by hand with the version as input.
