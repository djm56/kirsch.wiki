# Release Process

Releases are built by a GitHub Actions workflow triggered by a version tag. The workflow uses GoReleaser and produces `.tar.gz` archives for all supported platforms, plus a checksum file.

## Supported platforms

macOS and Linux, amd64 and arm64 — four archives per release.

## Steps

1. **Ensure main is clean and passing.**
   ```bash
   npm run ci:local
   ```

2. **Update `CHANGELOG.md`** — add the release date to the version heading.

3. **Commit** the changelog (and any other release-prep changes) to main and push.
   ```bash
   git add CHANGELOG.md
   git commit -m "Release v0.x.y"
   git push origin main
   ```

4. **Tag the release** and push the tag. The tag push triggers the CI workflow.
   ```bash
   git tag v0.x.y
   git push origin v0.x.y
   ```

5. **Monitor** the workflow at [github.com/djm56/kirsch/actions](https://github.com/djm56/kirsch/actions).

6. **Verify the release** on the [releases page](https://github.com/djm56/kirsch/releases). Check that all four platform archives are present and the checksum file is there.

## GoReleaser

The GoReleaser version is pinned in `scripts/goreleaser-version`. The workflow reads that file and downloads the exact version. Do not upgrade GoReleaser without testing the build locally first.

## Versioning

Kirsch uses semantic versioning. For the v0.1.x line:

- **Patch releases** (`v0.1.x`) — security fixes, build-environment updates (Go version bump), or bug fixes with no behaviour change.
- **Minor releases** (`v0.x.0`) — new features.

## Security releases

A security patch release bumps the patch version. The CHANGELOG entry describes the advisory and the Go version it requires. The `go` line in `go.mod` is updated to the Go release that fixes the advisory.

**Example:** v0.1.1 bumped Go from 1.26.10 to 1.26.11 to fix GO-2026-6859 (net/http). The only code change was `go.mod` and `go.sum`.
