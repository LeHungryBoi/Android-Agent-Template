# Android Agent Template

A small, reusable starting point for Android projects maintained with coding agents.

## Use

First enable **Settings → General → Template repository** for this repository. Then create new repositories with GitHub's **Use this template** button. Keep `AGENTS.md` and `ARCHITECTURE.md` at the repository root.

Copy `.github/workflows/android-build.yml.example` to `.github/workflows/build.yml` after adding an Android Gradle project. Then configure the Gradle signing setup and adjust the tasks and APK output path. See `docs/RELEASE_WORKFLOW.md` for the main/branch rolling-release lifecycle.

## Included

- Agent instructions focused on small modules, tests, and current-state architecture docs.
- An architecture document structure.
- An example GitHub Actions workflow using JDK 21 and Gradle 9.9.3, with rolling releases for main and branch preview releases.
- A branch and release workflow guide for coding agents.
- Release-signing guidance. Never commit a private release keystore.
