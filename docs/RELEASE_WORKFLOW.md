# Branch and rolling-release workflow

This template uses GitHub Releases as the normal APK download surface. Actions runs remain the place to inspect logs and build status; do not make users download APKs from workflow Artifacts.

## Branch lifecycle

1. Keep `main` as the integration branch.
2. Create a focused branch for each feature, substantial bug fix, or risky refactor. Use a descriptive name such as `feature/memory-dashboard` or `fix/source-scan`.
3. Push commits to the branch as useful checkpoints. Every push runs tests and builds the app, then updates that branch's existing rolling Release. The APK asset is replaced in place, so the same download URL always points to the branch's newest successful build.
4. Branch rolling Releases are marked **Pre-release**. Each branch gets a distinct tag derived from its normalized name and a short hash, avoiding common slash/hyphen collisions.
5. Pull requests run validation only. They do not publish another APK or create another Release.
6. When the work is complete and verified, open a PR into `main`, review it, and merge it. The push to `main` updates the stable rolling Release at tag `latest`.
7. Delete the feature branch when it is no longer needed. Its last preview Release remains available as a historical pre-release unless the project adds an explicit cleanup policy.

## Release slots

| Ref | Release tag | GitHub Release type | Behavior |
|---|---|---|---|
| `main` | `latest` | Stable latest Release | Every successful push replaces `app-release.apk` in the same Release |
| Any other branch | `rolling-<branch-slug>-<hash>` | Pre-release | Every successful push to that branch replaces `app-release.apk` in its own Release |
| Pull request | None | No Release | Tests and build validation only |

The branch hash is computed from the original branch name so branches such as `feature/ui` and `feature-ui` do not normally share a slot.

## Download links

The stable download URL is:

```text
https://github.com/OWNER/REPOSITORY/releases/download/latest/app-release.apk
```

A branch preview URL uses its branch's rolling tag:

```text
https://github.com/OWNER/REPOSITORY/releases/download/rolling-BRANCH-SLUG-HASH/app-release.apk
```

Use the exact Release URL printed in the Actions run summary rather than constructing a branch URL manually.

## Rules for agents

- Do not create a permanent version tag or separate Release for every commit.
- Do not upload user-facing APKs as Actions Artifacts.
- Do not publish PR builds.
- Do not merge incomplete work just to move its preview into `latest`.
- Verify the build and the Release asset exists before reporting a download link.
- Preserve the same signing certificate across releases so installed APKs can be updated in place.
