# Branch, rolling-release, and versioning workflow

This template uses GitHub Releases as the normal APK download surface. Actions runs are for build status and logs; do not make users download APKs from workflow Artifacts.

## Branch lifecycle

1. Read the repository's configured **default branch**. It may be named \`main\`, \`master\`, or something else; the workflow must detect it from the GitHub event payload rather than hardcode a name.
2. Keep the default branch as the integration branch. Create a focused feature/fix branch for each substantial unit of work.
3. Push useful checkpoints to the feature branch. Every successful push builds the APK and refreshes the repository's one shared \`preview\` Pre-release.
4. All non-default branches share that same preview slot. A push from a different feature branch replaces the previous preview; there are not separate preview Releases per branch.
5. Pull requests run tests and build validation only. They do not publish Releases.
6. When feature work is complete and verified, open a PR into the configured default branch. Merge it. The resulting push to the default branch refreshes the stable \`latest\` Release.
7. The stable \`latest\` Release and newest \`preview\` Pre-release can coexist. The preview remains until another non-default branch push replaces it.

## Release slots

| Source ref | Tag | GitHub Release type | Behavior |
|---|---|---|---|
| Repository default branch | \`latest\` | Stable Release | Replaced on every successful default-branch push |
| Any non-default branch | \`preview\` | **Pre-release** | One shared slot; replaced on every successful non-default branch push |
| Pull request | None | No Release | Tests and build validation only |

The workflow uses the default branch name supplied by GitHub's event payload. It must not compare the branch name to a literal \`main\`.

All publishing workflow runs share a concurrency group. This is required because pushes from different work branches update the same \`preview\` tag. PR validation uses separate concurrency groups and can run independently.

## What each successful publish does

1. Build and test the commit. A failed build must not modify either Release.
2. Select \`latest\` for the default branch or \`preview\` for any other branch.
3. For a preview publish, delete all older Pre-release Releases (including legacy branch-specific rolling previews) so that only one Pre-release Release remains.
4. Move the selected tag to the exact commit being published.
5. Delete the existing Release for that tag **without deleting the slot tag**.
6. Recreate the Release with the correct stable/Pre-release status and upload the new APK.
7. Verify that the tag points to the current commit, the Release has the expected Pre-release state, and the APK asset exists.

Recreating the Release resets its publication timestamp. Moving the tag also makes the GitHub source-code archives correspond to the same commit as the APK. The tag-based page and APK download URLs remain stable. There can be a short interval during publication when the Release/asset URL is unavailable between deletion and recreation.

The workflow deliberately keeps one stable Release slot and one preview slot, rather than a permanent Release for every commit. Keep repository Releases mutable; immutable Releases prevent this workflow from moving tags and deleting/recreating Releases.

## Download links

Stable APK:

\`\`\`text
https://github.com/OWNER/REPOSITORY/releases/download/latest/app-release.apk
\`\`\`

Newest feature preview APK:

\`\`\`text
https://github.com/OWNER/REPOSITORY/releases/download/preview/app-release.apk
\`\`\`

Use the direct link printed in the successful Actions run summary. Do not substitute an Actions Artifact URL.

## Automatic Android versioning

The example workflow gives every debug and release APK an automatic version:

- Android \`versionCode\` is \`github.run_number\`. It is the monotonically increasing internal number Android uses to decide whether an installed app can be updated. Never reset it.
- Android \`versionName\` is \`APP_VERSION_BASE.<patch>\`, where \`patch = github.run_number - APP_VERSION_RUN_START\`. The configured start run produces \`.0\`.
- The workflow passes the values to Gradle as \`-PappVersionCode\` and \`-PappVersionName\`. The app module's \`defaultConfig\` must use these properties.
- The template defaults to \`APP_VERSION_BASE=1.0\` and \`APP_VERSION_RUN_START=1\`: run 1 produces **1.0.0 (versionCode 1)**, run 2 produces **1.0.1 (versionCode 2)**, and so on.
- To start a new visible series, such as \`1.1.0\`, change the base to \`1.1\` and set the start to the next unused workflow run number. Do not reset the Actions run counter or Android \`versionCode\`.
- The run counter advances for PR validation and manual runs too. Therefore visible patch numbers can have gaps; this is expected and preserves an exact link between each APK and its CI run.

For a Gradle Kotlin DSL app module, use this pattern:

\`\`\`kotlin
val ciVersionCode = providers.gradleProperty("appVersionCode").orNull?.toIntOrNull() ?: 1
val ciVersionName = providers.gradleProperty("appVersionName").orNull ?: "1.0.0"

android {
    buildFeatures {
        buildConfig = true
    }
    defaultConfig {
        versionCode = ciVersionCode
        versionName = ciVersionName
    }
}
\`\`\`

If the app displays its version in Settings or About, read the generated values rather than hardcoding text:

\`\`\`kotlin
Text("Version \${BuildConfig.VERSION_NAME} (\${BuildConfig.VERSION_CODE})")
\`\`\`

## Rules for agents

- Do not create permanent version tags or separate Releases for individual commits.
- Do not publish PR builds or upload user-facing APKs as Actions Artifacts.
- Do not create branch-specific preview Releases. All work branches share \`preview\`.
- Do not merge incomplete work just to update \`latest\`.
- Verify the build, tag SHA, Release type, and APK asset before reporting a download link.
- Preserve the same signing certificate across releases so installed APKs can be updated in place.
