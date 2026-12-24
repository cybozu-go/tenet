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

Releases are made by GitHub Actions when a change to [TAG](/TAG) (the app version) or to
[charts/tenet/Chart.yaml](/charts/tenet/Chart.yaml) (the Helm chart version) is merged into the `main` branch.
The app and the chart can be released alone or together in one pull request.

| To release | Change |
|---|---|
| the app only | `TAG` |
| the chart only | `version` in `Chart.yaml` |
| both | `TAG` and `version` in `Chart.yaml` |

The chart is always released with the app version in `TAG` as its `appVersion`; `Chart.yaml` has no `appVersion`.

The versions come only from these files. Git tags (`vX.Y.Z`, `chart-vX.Y.Z`) are created by the release for
reference and are not used to decide anything, so do not push them by hand.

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

5. To release the chart too, increment `version` in `charts/tenet/Chart.yaml`.
6. Commit the change and push it.

    ```console
    $ git commit -a -m "Bump version to $VERSION"
    $ gh pr create --fill --assignee @me
    ```

7. Merge this branch.

When the change reaches `main`:

- a change to `TAG` runs [release.yml](/.github/workflows/release.yml): it builds and pushes the container
  images, signs every pushed image digest with [cosign][] (keyless), and creates a GitHub release, which
  creates the `vX.Y.Z` tag on the merge commit;
- a change to `Chart.yaml` runs [release-chart.yml](/.github/workflows/release-chart.yml): it waits for the
  image of `TAG` (released by `release.yml` when both are bumped together), then pushes the chart, signs it
  with cosign, and creates the `chart-vX.Y.Z` tag.

Each workflow first checks with [hack/release-check](/hack/release-check/main.go) whether its version is
already published on ghcr.io, and releases only if it is not, so a published image tag or chart version is
never pushed again; a change to `Chart.yaml` without a new `version` releases nothing. If the check cannot
tell, the workflow fails.

In both workflows, the job that pushes and signs cannot write to the repository: the GitHub release and the
`chart-vX.Y.Z` tag are created by a separate job after it.

If a job fails, use "Re-run failed jobs". It runs the failed jobs again with the earlier check: a failed push
pushes the same version again, and a failed GitHub release or tag is created again for what was already
pushed. "Re-run all jobs" checks again and skips a version that was already pushed, including its GitHub
release or tag.

Do not push the `vX.Y.Z` tag by hand. If it already exists at another commit, the GitHub release fails
after the images are pushed. Delete the tag and use "Re-run failed jobs" within a day, while the archives
uploaded by the `image` job are kept.

You can check the signature of an image or a chart with cosign v3 or later, without logging in.
cosign v2 does not find signatures made by cosign v3, which the release workflow uses:

```console
$ cosign verify ghcr.io/cybozu-go/tenet:$VERSION \
    --certificate-identity https://github.com/cybozu-go/tenet/.github/workflows/release.yml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
$ cosign verify ghcr.io/cybozu-go/charts/tenet:$CHART_VERSION \
    --certificate-identity https://github.com/cybozu-go/tenet/.github/workflows/release-chart.yml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

[semver]: https://semver.org/spec/v2.0.0.html
[example_changelog]: https://github.com/cybozu-go/etcdpasswd/commit/77d95384ac6c97e7f48281eaf23cb94f68867f79
[cosign]: https://docs.sigstore.dev/cosign/signing/overview/
