# Repository Guidelines

## Project Structure & Module Organization

This is a single-module Kotlin plugin for Android Studio and IntelliJ IDEA. Production code is in `src/main/kotlin/com/github/tuyen12081707/autotranslate/`; keep new code in the existing package hierarchy. Key areas include `toolWindow/` for IDE actions/UI entry points, `services/` for project-scoped services, and `startup/` for startup behavior. Plugin registration lives in `src/main/resources/META-INF/plugin.xml`; localized bundle strings belong in `src/main/resources/messages/MyBundle.properties`.

Tests are under `src/test/kotlin`, with fixture inputs and expected outputs in `src/test/testData/`. Keep test data adjacent to the behavior it exercises, for example `src/test/testData/rename/`.

## Build, Test, and Development Commands

Use the Gradle wrapper so the repository's Gradle version is always used:

- `./gradlew build` compiles, runs tests, and creates the plugin distribution.
- `./gradlew test` runs the JUnit/IntelliJ Platform test suite.
- `./gradlew runIde` opens a sandbox IDE with the plugin installed for manual testing.
- `./gradlew verifyPlugin` checks plugin compatibility and packaging constraints.

On Windows, use `gradlew.bat` instead. Do not commit generated `build/` output or machine-specific `local.properties` values.

## Coding Style & Naming Conventions

Write idiomatic Kotlin with four-space indentation, trailing commas only where they improve diffs, and one focused responsibility per class. Use `PascalCase` for classes (`AutoTranslateAction`), `camelCase` for functions and properties (`getRandomNumber`), and lowercase package names. Keep IntelliJ action IDs and XML class names synchronized with their Kotlin implementations. Prefer bundle-backed user-facing text through `MyBundle` over new hard-coded UI strings.

## Testing Guidelines

Tests extend IntelliJ's `BasePlatformTestCase` and use JUnit 4 assertions. Name test methods `test<Behavior>` (for example, `testRename`). Cover PSI/XML transformations with both input and expected fixture files when appropriate. Run `./gradlew test` before submitting; run `./gradlew runIde` when changing context-menu behavior or IDE integration.

## Commit & Pull Request Guidelines

Recent history uses short, imperative subjects, commonly `update <area>` (for example, `update AutoTranslateAction.kt`); use a clearer equivalent such as `Update translation action`. Keep commits narrowly scoped. Pull requests should explain the user-visible change, link the related issue when available, list validation performed, and include screenshots or a short recording for UI/action changes. Mention any updates required to `plugin.xml`, message bundles, or `CHANGELOG.md`.
