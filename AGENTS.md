# Repository Guidelines

## Project Structure & Module Organization

- `Sources/` — Swift library code. Resources live in `Sources/Resources/` (Assets, `*.lproj/Localizable.strings`, `apps.json`).
- `Tests/AppAboutViewTests/` — unit and service tests (swift-testing).
- `Tests/AppAboutViewUITests/` — macOS-only screenshot tests; outputs PNGs to `screenshots/` at repo root.
- Platforms: iOS 17+, macOS 14+ (see `Package.swift`). Keep platform code behind `#if` guards.

## Build, Test, and Development Commands

- `swift package resolve` — resolve dependencies.
- `swift build` — build the package.
- `swift test` — run all tests locally.
- `swift test --filter AppAboutViewTests` — run non-UI tests (CI default).
- `swift test --filter AppAboutViewUITests` — run screenshot tests on macOS; images land in `./screenshots/`.
- `swiftlint` — lint using `.swiftlint.yml` (optional but recommended).

## Parallel-Build Compilation Cache (Xcode 26+)

When several agents build this repo in parallel (one Git worktree each), give every worktree its own DerivedData and share one compilation-cache (CAS) store so worktrees reuse each other's compiled artifacts. On Xcode 27+, prefix mapping keeps cache keys independent of each worktree's absolute path:

```bash
WORKTREE_ROOT="$(pwd)" xcodebuild <usual build arguments> \
  COMPILATION_CACHE_ENABLE_CACHING=YES \
  COMPILATION_CACHE_CAS_PATH="$HOME/Library/Developer/Xcode/DerivedData/CompilationCache.noindex" \
  SWIFT_ENABLE_PREFIX_MAPPING=YES SWIFT_ENABLE_PROJECT_PREFIX_MAPPING=YES \
  CLANG_ENABLE_PREFIX_MAPPING=YES CLANG_ENABLE_PROJECT_PREFIX_MAPPING=YES \
  SWIFT_OTHER_PREFIX_MAPPINGS="$WORKTREE_ROOT=/^wt" \
  CLANG_OTHER_PREFIX_MAPPINGS="$WORKTREE_ROOT=/^wt" \
  COMPILER_INDEX_STORE_ENABLE=NO INDEX_ENABLE_DATA_STORE=NO
```

Rules:

- Never point two concurrent builds at one DerivedData; the CAS path above is the only shared location. A cold build in a new worktree should hit the shared cache for nearly everything.
- Enabling prefix mapping changes every cache key: the first build after enabling repopulates the cache once.
- Turn prefix mapping OFF for targets that resolve files through `#filePath` (snapshot/reference-image tests) and for builds that collect code coverage: `SWIFT_ENABLE_PREFIX_MAPPING=NO SWIFT_ENABLE_PROJECT_PREFIX_MAPPING=NO CLANG_ENABLE_PREFIX_MAPPING=NO CLANG_ENABLE_PROJECT_PREFIX_MAPPING=NO`.
- Keep module caches per-DerivedData; never share or symlink a ModuleCache between worktrees.
- Quote any setting value containing `$(...)` on the xcodebuild command line, or the shell expands it to empty.
- `swift test` in local SwiftPM packages does not read these settings; run it as usual.

## Coding Style & Naming Conventions

- Swift 6, 4-space indent; soft line length 120 (150 hard). Trailing commas enabled.
- Follow `.swiftlint.yml` (e.g., avoid force unwraps, align collections, enforce operator spacing).
- Localization: prefer `String(localized:bundle: .module)` over hardcoded `Text("...")`.
- Naming: `PascalCase` types, `camelCase` members; files match primary type (e.g., `AppShowcaseService.swift`). Tests end with `...Tests.swift`.

## Testing Guidelines

- Framework: [swift-testing] with `@Test` functions. Group tests by feature and keep deterministic (no network calls).
- Snapshot/screenshot tests run only on macOS and are filtered in CI. If UI changes, update baseline screenshots and include samples in PR.
- Run `swift test` before pushing; add tests for new behavior and edge cases (localization, JSON parsing, platform branches).

## Commit & Pull Request Guidelines

- Use Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:` (see git history).
- PRs must include: concise summary, linked issues, test coverage notes, and screenshots/GIFs for UI changes. Update `README.md` and `Screenshots.md` when behavior or visuals change.

## Localization & Resources

- Add languages under `Sources/Resources/<lang>.lproj/Localizable.strings`.
- Keep `apps.json` schema consistent with README. Access resources via `Bundle.module`.

## Security & Configuration Tips

- Do not commit secrets. Keep network-dependent logic injectable/testable; avoid live network in tests.

## MCP Servers

Always use context7 when I need code generation, setup or configuration steps, or library/API documentation. This means you should automatically use the Context7 MCP tools to resolve library id and get library docs without me having to explicitly ask.

Skip the `resolve-library-id` for Swift, and all Apple frameworks since we know the _library ID_ is `/websites/developer_apple`.
