# AGENTS.md

Instructions for coding agents working in this repository.

## Working style

- Be direct. Skip padded intros, restating the request, and line-by-line code recaps.
- Inspect the existing implementation before changing it. Prefer targeted changes over broad rewrites.
- State what changed, why, tests run, and any unresolved issue.

## Code organization

- Prefer cohesive, single-responsibility modules with clear boundaries and minimal coupling.
- Keep functions small and focused. Extract helpers when logic starts mixing responsibilities.
- Separate UI, domain logic, persistence, platform integration, and background work.
- Avoid unnecessary frameworks, dependencies, abstractions, and configuration.
- Keep file names and APIs descriptive; avoid generic dumping-ground files.

## File size

- Aim for source files under 500 lines.
- Treat 1,000 lines as a soft ceiling, except generated code and fixtures.
- Split files by responsibility before they become difficult to review.

## Architecture documentation

- Keep `ARCHITECTURE.md` current at the end of every completed task.
- Describe the current system, module responsibilities, data flow, and important decisions.
- Do not turn it into a changelog, dated history, or list of past edits. Update existing sections in place.
- Keep stable contracts, state models, and platform behavior notes in `docs/` when that helps contributors work without reading every implementation file.

## Android engineering

- Respect Android lifecycle, background execution limits, permissions, and API-level differences.
- Request special app access through the appropriate Android Settings intent and explain why it is needed before opening Settings.
- Never assume a permission was granted just because a Settings screen was opened. Re-check it when the app resumes.
- Persist the minimum state needed to recover after process death and device reboot.
- Avoid duplicate work, accidental loops, and repeated destructive actions.
- Add focused unit tests for deterministic logic. Do not claim a build or device test passed unless it was actually run.
- Do not run `installDebug` or issue device commands unless a connected test device is available and the task calls for it.

## Security

- Never commit passwords, API tokens, private signing keys, keystores, or machine-specific files.
- Do not print secrets in logs or summaries.
- Keep release signing stable across versions. Read `docs/RELEASE_SIGNING.md`.

## Before finishing

1. Review the diff for unrelated or generated changes.
2. Run the most relevant unit tests and build tasks available.
3. Update `ARCHITECTURE.md` and related docs to match the resulting code.
4. Report exact verification results and remaining limitations.


## Git branches and rolling releases

- For a feature, substantial fix, or risky refactor, work on a focused feature branch instead of committing directly to `main`. Keep the branch scoped to one coherent change.
- Push meaningful commits as work progresses. Every successful push automatically refreshes that branch's one rolling GitHub Release; the branch Release is marked **Pre-release**. The workflow moves the branch's stable tag to the new commit, deletes and recreates the Release, then uploads the new APK. This keeps the source-code archives and published date aligned with the APK while preserving the tag-based download URL. Do not create a new permanent version tag or a separate rolling slot for every commit.
- Pushes to `main` refresh the single stable rolling Release at the `latest` tag using the same move-tag / recreate-Release process. The main Release is not a pre-release.
- Pull requests run validation but do not publish Release assets. Open a PR into `main` when the feature is complete and verified. Merge only after the relevant tests/build and review checks pass; the resulting push to `main` updates the stable `latest` Release.
- Give the user the direct GitHub Release download URL, not an Actions Artifact URL. The Actions run remains useful for logs and verification, not as the normal APK distribution path.
- When the workflow is copied into a project, update its default branch name, Gradle task, APK output path, and release-signing configuration to match that project. Keep repository Releases mutable; immutable Releases prevent this workflow from moving the tag and recreating the Release. Read `docs/RELEASE_WORKFLOW.md` and `docs/RELEASE_SIGNING.md`.


## Automatic Android versioning

- Set Android `versionCode` to GitHub Actions `github.run_number` for every debug/release build.
- Set Android `versionName` to `APP_VERSION_BASE.<github.run_number - APP_VERSION_RUN_START>`, with the configured start run producing `.0`.
- Pass the values through Gradle properties `appVersionCode` and `appVersionName`. The app's `defaultConfig` must consume them.
- When starting a new visible version series, update the version base and set the start to the next unused workflow run number. Never reset Android `versionCode` or the Actions run counter.
