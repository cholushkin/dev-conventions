- Reference project: [unity-game-template](https://github.com/cholushkin/unity-game-template)
- Clone the reference project and use it as the starting point for new projects.

---
## Project Structure
- Keep runtime and editor code strictly separated via assembly definitions (asmdefs).
- Keep third-party code isolated from project code.
- Prefer package-style organization (the entire game treated as a big local package).

### Root Structure

```text
ProjectRoot/
├── ArtSources/      # Raw source assets (Blender, Photoshop, etc.)
├── Builds/          # Build output (gitignored)
│   ├── Windows/
│   └── Android/
├── Documentation/   # Project docs: design, architecture, project-specific conventions
├── References/      # Game design references, inspiration
├── Tools/           # External CLI tools, scripts, automation
├── UPMLocal/        # Own packages checked out for local development (gitignored)
└── Unity/
    └── Game/        # Unity project root (consistent naming)
```

### Unity Project Structure

```
Assets/
├── Game/            # Project-specific code and assets
│   ├── Runtime/
│   ├── DataAndSettings/
│   ├── Scenes/
│   └── Editor/
└── Libs/            # Third-party assets and plugins, kept apart from game code
```

---
## Branches and Own Packages

- `main` is the release branch. Day-to-day work happens on `development` (feature branches merge into it).
- Own packages (shared libraries, conventions) are connected differently per branch:
  - `development`: local packages via relative `file:` paths (e.g. `file:../../../UPMLocal/<package>`), so a package can be edited together with the game. Never commit absolute paths.
  - `main`: regular git-connected UPM packages (git URL, ideally pinned to a tag).
- In docs and instructions, refer to own packages by package name, not by folder path, since the location differs per branch.

---
## Script & Assembly Organization
- **Feature-First Structure:** Group by feature/domain for gameplay; group by type only for global infrastructure.
- **Strict Layer Separation:** Keep gameplay code separated from framework/infrastructure and UI code.
- **No Dumping Grounds:** Avoid generic folders like `Managers`, `Helpers` or `Misc`. A `Utils/` folder is allowed for static, stateless helpers and extension methods only; anything with state or dependencies belongs to its feature.
- **Shallow Hierarchy:** Prefer a flat, wide folder structure over excessive nesting.

### Assemblies & Boundaries
- Runtime assembly (e.g. `Game.Runtime`): must never reference `UnityEditor`.
- Editor assembly (e.g. `Game.Editor`): editor-only tooling; may reference Runtime.
- Tests assembly (e.g. `Game.Tests`): add it as soon as there is pure logic worth testing.
- Use these names for new projects. Don't rename assemblies in an existing project just to match; renaming touches every reference for little gain.

### Runtime Structure

```
Runtime/
├── Core/            # Shared framework, bootstrapper, and infrastructure
├── <Feature>/       # One folder per gameplay feature or domain (Player, Inventory, AI, ...)
├── UI/              # UI screens, views, and UI-specific logic
├── Audio/           # Audio playback and configuration
├── Utils/           # Static, stateless helpers and extensions only
└── Debug/           # Runtime developer tools, cheats, and debug views
```

---
## Tests
- Start with **EditMode tests** for pure logic: helpers, data parsing, rules that don't need a scene.
- Add PlayMode or integration tests only when a bug class keeps coming back that EditMode tests can't catch.
- Tests must not depend on scene content or network services.

---
## Asset & Scene Management

### Asset Loading & Addressables
- **No Resources Folder:** Do not use `Resources/` for general asset loading. Use it exclusively for the minimal bootstrap configuration.
- **Addressables:** Use Addressables for runtime-loaded content once the content count makes it worthwhile (many levels, downloadable content, memory pressure). Small prototypes may reference assets directly.
- **Grouping:** Addressable groups mirror the feature folder structure to keep bundling and unloading clean.

### Scenes
- **Additive Loading:** Keep scenes focused and small. Use additive scene loading for large systems.
- **Single Entry Point:** Execution starts from one bootstrap scene (it may be called `Bootstrap`, `StartMenu` or similar).
- **Dev shortcut:** An editor command may start any gameplay scene through the normal bootstrap path (e.g. "Play current level"). Loading gameplay scenes directly, bypassing bootstrap, is allowed only in `DevScenes/`.

```
Scenes/
├── Bootstrap/       # Initial setup, DI container initialization, global systems
├── Gameplay/        # Core gameplay loops and levels
├── UI/              # Persistent UI overlays (HUD, Loading Screens)
└── DevScenes/       # Isolated test/debug scenes (excluded from production builds)
```

Small projects may keep a flat `Scenes/` folder (one folder per level for baked data) and split it once there are several levels or dev scenes.

### Prefabs & Assets
- **Nesting & Variants:** Keep prefab nesting shallow. Use variants only for controlled, meaningful differences—avoid deep variant inheritance chains.
- **Setup on prefabs:** Configure components, layers and default values on prefabs; code only switches them at runtime.
- **Isolation:** Keep authored assets and generated/procedural content separated.
- **Debug Cleanup:** Keep debug/testing assets isolated within the `Debug/` or `DevScenes/` context.
- **Centralized Default:** Place shared assets (prefabs, textures, fonts, materials) in a centralized root folder (e.g. `Libs/GameLib/Prefabs/`) so they are easy to discover. For highly isolated or complex modules a *Feature-Specific Override* is allowed: colocate prefabs inside that feature's folder (e.g. `Runtime/FeatureName/Prefabs`).
