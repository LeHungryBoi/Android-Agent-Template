# Branch and rolling-release workflow

This template uses GitHub Releases as the normal APK download surface. Actions runs remain the place to inspect logs and build status; do not make users download APKs from workflow Artifacts.

## Branch lifecycle

1. Keep `main` as the integration branch.
2. Create a focused branch for each feature, substantial bug fix, or risky refactor. Use a descriptive name such as `feature/memory-dashboard` or `fix/source-scan`.
3. Push commits to the branch as useful checkpoints. Every successful push runs tests and builds the app, then refreshes that branch's rolling Release slot.
4. Branch rolling Releases are marked **Pre-release**. Each branch gets a distinct tag derived from its normalized name and a short hash, avoiding common slash/hyphen collisions.
5. Pull requests run validation only. They do not publish another APK or create another Release.
6. When the work is complete and verified, open a PR into `main`, review it, and merge it. The push to `main` refreshes the stable rolling Release at tag `latest`.
7. Delete the feature branch when it is no longer needed. Its last preview Release remains available as a historical pre-release unless the project adds an explicit cleanup policy.

## What each successful push does

The workflow treats a branch's tag and Release as one rolling slot:

1. Build and test the commit. A failed build does not touch the previous Release.
2. Move the branch's stable tag to the exact commit being published. The first publish creates the tag; later publishes force-update the existing tag.
3. Delete the old GitHub Release **without deleting its tag**.
4. Recreate the Release using that same tag and upload the newly built APK.
5. Verify that the tag points to the current commit, the Release has the expected pre-release state, and the APK asset exists.

Recreating the Release is intentional. Editing an existing Release and replacing its asset does not refresh its original publication timestamp. Recreating it resets the published date, while moving the tag makes the source-code ZIP/TAR archives correspond to the same commit as the APK.

The Release ID changes on every successful publish, but its tag-based page and download URLs remain stable. There can be a short interval during publication when the Release/asset URL is unavailable between deletion and recreation.

This workflow requires mutable GitHub Releases. Do not enable repository-level immutable Releases for this design: the publisher must move the tag and delete/recreate the Release on each successful push.

## Release slots

| Ref | Release tag | GitHub Release type | Behavior |
|---|---|---|---|
| `main` | `latest` | Stable latest Release | Every successful push moves `latest` to that commit and recreates the Release with `app-release.apk` |
| Any other branch | `rolling-<branch-slug>-<hash>` | Pre-release | Every successful push moves that branch tag and recreates its own Pre-release with `app-release.apk` |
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

Use the exact Release URL printed in the Actions run summary rather than constructing a branch URL manually. The URL remains the same when the tag moves and the Release is recreated.

## Automatic Android versioning

The example workflow assigns version numbers automatically to every debug and release APK:

- Android `versionCode` is `github.run_number`. It is a monotonically increasing internal number used by Android to determine update order. It is never reset when the visible version changes.
- Android `versionName` is `APP_VERSION_BASE.<patch>`, with `patch = github.run_number - APP_VERSION_RUN_START`. The first run at the configured start number gets `.0`.
- The workflow passes both values to Gradle as `-PappVersionCode` and `-PappVersionName`. The app's `app/build.gradle.kts` must read those Gradle properties and assign them to `defaultConfig.versionCode` and `defaultConfig.versionName`.

The template defaults to `APP_VERSION_BASE=1.0` and `APP_VERSION_RUN_START=1`, so the first workflow run builds **1.0.0 (versionCode 1)**, the next builds **1.0.1 (versionCode 2)**, and so on.

To begin a new visible series, for example `1.1.0`, change the base to `1.1` and set the run start to the next unused workflow run number. Do not reset `versionCode` or the GitHub Actions run counter. Since `github.run_number` also advances for PR validation and manual runs, visible patch numbers can have gaps when runs are cancelled or do not publish a Release; that is expected, and each APK's version still identifies its exact CI run.

The corresponding Gradle Kotlin DSL pattern is:

```kotlin
val ciVersionCode = providers.gradleProperty("appVersionCode").orNull?.toIntOrNull() ?: 1
val ciVersionName = providers.gradleProperty("appVersionName").orNull ?: "1.0.0"

android {
    defaultConfig {
        versionCode = ciVersionCode
        versionName = ciVersionName
    }
}
```

## Rules for agents

- Do not create a permanent version tag or separate Release for every commit.
- Do not upload user-facing APKs as Actions Artifacts.
- Do not publish PR builds.
- Do not merge incomplete work just to move its preview into `latest`.
- Verify the build, tag SHA, Release type, and APK asset before reporting a download link.
- Preserve the same signing certificate across releases so installed APKs can be updated in place.
