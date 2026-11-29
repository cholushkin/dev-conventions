# Changelog

All notable changes to this package are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] - 2026-11-29

### Added

- Coding Convention: C# 9 language baseline for Unity 6, nullability and Unity-null rules, type suffix table,
  event handler naming (`Handle<Event>`), architecture rules ("where code lives"), library usage rules
  (UniTask, ZLogger, VContainer, VitalRouter, R3, LitMotion, Alchemy), reference `.editorconfig`.
- Project Convention: branches and own-package setup (`file:` on `development`, git UPM on `main`), tests,
  dev shortcut for starting gameplay scenes, `Utils/` allowed for stateless helpers.
- Semantic Versioning: pre-1.0 rules and release tooling (`chore(release): X.Y.Z`).
- Conventional Commits: project-specific scopes, release commit example.

### Changed

- Always use braces; constants are PascalCase; block-scoped namespaces (file-scoped need C# 10).
- Soft line guide at 160 characters instead of wrapping at 120.
- Serialized data uses a private field plus a property instead of `[field: SerializeField]` auto-properties.
- `internal` allowed in shared packages only.
- Short "why" comments allowed; no doc comments in game code.

### Removed

- `#region` blocks and mandatory todo/idea file headers.

## [1.0.0] - 2026-10-30

### Added

- Initial UPM package wrapper (`com.qcat.dev-conventions`) for the existing convention docs.
- `Documentation~/` now holds `ProjectConvention.md`, `CodingConvention.md`,
  `UnityConventionalCommitSystem.md`, and `SemanticVersioning.md`.
