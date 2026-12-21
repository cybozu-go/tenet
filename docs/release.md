Release procedure
=================

This document describes how to release a new version.

## Versioning

Follow [semantic versioning 2.0.0][semver] to choose the new version number.

## Prepare change log entries

Add notable changes since the last release to [CHANGELOG.md](CHANGELOG.md).
It should look like:

```markdown
(snip)
## [Unreleased]

### Added
- Implement ... (#35)

### Changed
- Fix a bug in ... (#33)

### Removed
- Deprecated `-option` is removed ... (#39)

(snip)
```

## Bump version

Releases are made by GitHub Actions when a change to [TAG](/TAG) is merged into the `main` branch.

The version comes only from this file. The `vX.Y.Z` git tag is created by the release for reference and is
not used to decide anything, so do not push it by hand.

1. Determine a new version number. Then set `VERSION` variable.

    ```console
    # Set VERSION and confirm it. It should not have "v" prefix.
    $ VERSION=x.y.z
    $ echo $VERSION
    ```

2. Make a branch to release

   ```console
   $ git switch main
   $ git pull origin main
   $ git switch -c "bump-$VERSION"
   ```

3. Edit `CHANGELOG.md` for the new version ([example_changelog][]).
4. Write the new version to `TAG`.

    ```console
    $ echo $VERSION > TAG
    ```

5. Commit the change and push it.

    ```console
    $ git commit -a -m "Bump version to $VERSION"
    $ gh pr create --fill --assignee @me
    ```

6. Merge this branch.

When the change reaches `main`, [release.yml](/.github/workflows/release.yml) builds and pushes the
container images, signs every pushed image digest with [cosign][] (keyless), and creates a GitHub release,
which creates the `vX.Y.Z` tag on the merge commit.

The workflow first checks with [hack/release-check](/hack/release-check/main.go) whether
`ghcr.io/cybozu-go/tenet:<TAG>` is already published, and releases only if it is not, so a published image
tag is never pushed again. If the check cannot tell, the workflow fails.

If the release job fails, "Re-run failed jobs" runs it again with the earlier check, so it pushes the same
version again. "Re-run all jobs" checks again and skips a version that was already pushed.

You can check the signature of an image with:

```console
$ cosign verify ghcr.io/cybozu-go/tenet:$VERSION \
    --certificate-identity https://github.com/cybozu-go/tenet/.github/workflows/release.yml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

[semver]: https://semver.org/spec/v2.0.0.html
[example_changelog]: https://github.com/cybozu-go/etcdpasswd/commit/77d95384ac6c97e7f48281eaf23cb94f68867f79
[cosign]: https://docs.sigstore.dev/cosign/signing/overview/
