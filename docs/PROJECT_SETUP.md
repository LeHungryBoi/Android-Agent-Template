# Starting a project from this template

1. Create a new repository using GitHub's **Use this template** action.
2. Keep `AGENTS.md`, `ARCHITECTURE.md`, and the signing guidance.
3. Copy `.github/workflows/android-build.yml.example` to `.github/workflows/build.yml` once the Android Gradle project exists.
4. Set the actual Gradle tasks, application ID, package layout, and release strategy.
5. Replace the architecture starter text with the real module map and data flow.
6. Configure a persistent release key before publishing the first user-facing APK.

The template intentionally stays small. Add dependencies and abstractions only when a project needs them.
