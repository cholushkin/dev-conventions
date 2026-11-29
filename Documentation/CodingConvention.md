# Coding Convention

C# and Unity coding rules shared by all projects. A project may add its own rules on top (in its `Documentation/` folder), but should not contradict these without writing down why.

Rules marked *(enforced)* are covered by the reference `.editorconfig` at the end of this page. Copy it into every Unity project root.

---

## Language baseline

- Target the C# version the Unity Editor compiles with. Unity 6 uses **C# 9**. Don't use C# 10+ features: file-scoped namespaces, global usings, `record struct`, `required` members, primary constructors.
- Unsupported even in C# 9: init-only setters, covariant return types, module initializers.
- Don't use records in serialized types; Unity serialization doesn't support them.
- Enable **nullable reference types** project-wide (`-nullable:enable` in `Assets/csc.rsp`) and respect the annotations (see *Nullability*).

---

## Formatting

- **Braces:** Allman style. Always use braces, even for single-line bodies, with the body on its own line. *(enforced)*

  ```csharp
  if (!isReady)
  {
      return;
  }
  ```

- **Indentation:** 4 spaces, LF line endings, UTF-8, final newline, no trailing whitespace. *(enforced)*
- **Line length:** soft guide at **160** characters (IDE ruler only). Don't wrap just to fit; wrap when a line is hard to read. When wrapping a call or declaration, put every argument on its own line.
- **Attributes:** one per line, above the declaration. *(enforced)*

  ```csharp
  [SerializeField]
  [Tooltip("Meters per second")]
  private float _speed = 5f;
  ```

- **Spacing:** single space around operators, none inside `()` or `[]`.
- **No `#region`.** If a file needs regions to be readable, the class does too much: split it.
- **Usings** outside the namespace, `System` first. *(enforced)*
- **Access modifiers** always written explicitly. *(enforced)*

---

## Naming

| Element | Style | Example |
|---|---|---|
| Types, methods, properties, events | PascalCase | `PlayerHealth`, `TakeDamage`, `IsGrounded` |
| Interfaces | `I` + PascalCase *(enforced)* | `IDamageable` |
| Private / protected fields | `_camelCase` *(enforced)* | `_currentHealth` |
| Locals, parameters | camelCase | `targetVelocity` |
| Constants (any access) | PascalCase *(enforced)* | `MaxPlayers` |
| Static readonly fields | PascalCase *(enforced)* | `DefaultSettings` |
| Namespaces | PascalCase, mirror the folder | `MyGame.Player` |

PascalCase constants follow the .NET guidelines and the Unity API (`Mathf.Deg2Rad`, `Mathf.Epsilon`).

### Type suffixes

Name a type by what it does. Use a specific suffix:

| Suffix | Meaning |
|---|---|
| `Controller` | Drives input, execution or state transitions of one actor or feature |
| `System` | Owns and registers a set of objects of one kind |
| `Registry` / `Repository` | Collects and looks up data |
| `Service` | Cross-cutting infrastructure (`SaveService`, `LogService`) |
| `Processor` | Pure, side-effect-free data transformation |
| `Behaviour` / `State` | A swappable behaviour or a state of a state machine |
| `Animation` / `View` | Visual-only code driven by logic elsewhere |
| `Utils` / `Extensions` | Static, stateless helper functions only |

Don't name new types `Manager`, `Helper` or `Misc`; they hide what the class is for.

### Events

- Events: `On` + past or present tense (`OnHealthChanged`, `OnDied`). Never prefix with `Event`.
- Handlers: `Handle` + event name without `On` (`HandleHealthChanged`), so a handler never clashes with an event of the same name.
- Raise an event only from its owner. When outside code must trigger it, give the owner a method (`RaiseHealthChanged`).
- Subscribe in setup (`OnEnable` / `Setup`) and always unsubscribe in the matching teardown (`OnDisable` / `Cleanup`).

---

## Language features

- **`var`** everywhere. *(enforced)*
- **Namespaces:** block-scoped (C# 9). *(enforced)*
- **Public static state:** no public mutable statics. Allowed: constants, `static readonly` values, set-once handles, pure static helpers. Private static buffers and caches are fine. Route game data through the systems that own it.
- **`internal`:** don't use it in a game assembly (it adds nothing there; use `public`). In shared packages, use `internal` to hide implementation details from consumers.
- **`sealed`:** optional on leaf classes that aren't designed for inheritance.
- **Records, init setters:** don't use (see *Language baseline*).

### Nullability

- A non-nullable reference is never checked for null. A nullable one (`?`) always is.
- Inspector references that must be assigned: declare non-nullable and initialize with `null!`.
- Optional inspector references: declare nullable (`Transform?`).
- Exception: an object that's non-null for its whole normal life but can be null briefly during setup or teardown may be checked there.

### Unity null

- `UnityEngine.Object` overrides `==` to report destroyed objects as null. `?.`, `??`, `??=` and `is null` skip that check.
- For Unity objects that can be destroyed, use `== null`, `!= null` or the implicit bool check.
- `?.` / `??` are fine for plain C# objects and for invoking events (`OnDied?.Invoke()`).

---

## Unity

### Serialized data

- Use a private `[SerializeField]` field with a public get-only property. No public fields.

  ```csharp
  [SerializeField]
  private Weapon _weapon = null!;

  public Weapon Weapon => _weapon;
  ```

- Don't use `[field: SerializeField]` auto-properties for serialized data. The backing field serializes as `<Name>k__BackingField`, so renaming the property silently loses inspector data. Auto-properties are fine for non-serialized state.
- When renaming a serialized field, add `[FormerlySerializedAs("_oldName")]`.

### References and setup

- Assume inspector references are assigned. Never fill a missing reference at runtime with `GetComponent`, `FindObjectOfType` or similar.
- Catch missing references at edit time (an editor validator or `OnValidate`), not with runtime asserts scattered through the code.
- Set up components, layers and values on prefabs. Code only switches them at runtime.
- `[DisallowMultipleComponent]` on components that must exist once per GameObject.

### Performance

- No allocations in hot paths (`Update`, `FixedUpdate`, `LateUpdate`, physics callbacks, network ticks): no LINQ, no boxing, no string building, no `new` collections. Cache and reuse.
- Use guard clauses and early returns to keep nesting shallow.
- Use `Debug.Assert` for invariants that indicate a programming error, not for input validation.

---

## Architecture: where code lives

Decide where each piece of logic lives while planning a feature, and check the diff against these rules before finishing.

- **Generic code doesn't know specific types.** A generic class never references a type that only one object uses. Put the specific part in its own component; if the generic class needs a hook, give it a generic base type.
- **One class, one job.** If describing a class needs "and", split it. Shared systems keep shared settings (layer masks, limits), not behaviour.
- **Logic lives on the object it's about.** An object toggles its own colliders, owns its own joints, keeps its own cooldowns.
- **Talk to the owner, not to its insides.** Parts of an object (e.g. states of a state machine) never call each other directly; they go through the owner's methods and events. Replace long chains (`a.B.C.D`) with a short property on the owner.
- **Share only what is truly the same.** Logic every subclass repeats goes into the base class. Pure helpers go into `Utils/`. Copy code that will grow apart instead of forcing a shared abstraction.
- **Keep visual code separate.** Animation and view classes are driven by logic and never read back into it.
- **Feature-first folders.** Group gameplay code by feature; group by type only for global infrastructure.

---

## Comments

- Write self-documenting code: clear names over comments.
- No XML doc comments in game code. Use them on the public API of shared packages and libraries.
- Short **why** comments are welcome for non-obvious decisions: workarounds, engine or framework quirks, magic numbers. Don't comment **what** the code does.
- Todos go next to the code they're about: `// todo: support diagonal moves`. Bigger ideas go to the issue tracker or the design docs. No mandatory file headers.

---

## Async, logging and frameworks

Rules for the common libraries in our stack. Use them consistently; don't mix several ways of doing the same thing inside one feature.

- **Async:** new async flows (loading, UI sequences, timed effects) use **UniTask** with a cancellation token (`destroyCancellationToken` for MonoBehaviours). Don't fire and forget without a token. Existing coroutines may stay.
- **Fixed-tick simulation:** if a framework owns the simulation tick (networking, deterministic physics), keep state changes inside its tick callbacks. Never `await` across ticks in simulation code.
- **Logging:** use the shared logger (**ZLogger** via gamelib) with one category per system. Pass the context object (`this`) on warnings and errors so the console selects it.
- **Dependency injection:** use **VContainer** for app-level services (settings, save, scene loading, shared services). Adopt it in gameplay objects only with an explicit plan for objects spawned at runtime.
- **Messaging:** C# events for object → owner → listeners within a feature. **VitalRouter** for commands between modules that shouldn't reference each other. **R3** only where reactive streams clearly simplify the code (UI binding, combined conditions).
- **Tweens:** **LitMotion** for UI and simple object tweens. Gameplay-critical motion stays in code driven by the simulation.
- **Inspector tooling:** **Alchemy** attributes are editor polish only; runtime behaviour never depends on them.

---

## Example

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;

namespace MyGame.Grid
{
    [DisallowMultipleComponent]
    public sealed class GridController : MonoBehaviour
    {
        private const int MaxGridDimension = 64;

        [SerializeField]
        private GameObject _tilePrefab = null!;

        [SerializeField]
        private Transform _gridRoot = null!;

        [SerializeField]
        private int _width = 8;

        [SerializeField]
        private int _height = 8;

        [SerializeField]
        private float _cellSize = 1f;

        private readonly Dictionary<Vector2Int, GameObject> _activeTiles = new();

        public event Action<Vector2Int, GameObject>? OnTileSpawned;
        public event Action? OnGridGenerated;

        public int Width => _width;
        public int Height => _height;

        private void Awake()
        {
            BuildGrid();
        }

        private void OnDestroy()
        {
            ClearGrid();
        }

        public void Rebuild(int width, int height)
        {
            if (width <= 0 || width > MaxGridDimension || height <= 0 || height > MaxGridDimension)
            {
                return;
            }

            ClearGrid();
            _width = width;
            _height = height;
            BuildGrid();
        }

        public bool TryGetTile(Vector2Int coordinates, out GameObject? tile)
        {
            return _activeTiles.TryGetValue(coordinates, out tile);
        }

        private void BuildGrid()
        {
            _activeTiles.EnsureCapacity(_width * _height);
            for (var x = 0; x < _width; x++)
            {
                for (var y = 0; y < _height; y++)
                {
                    SpawnTile(new Vector2Int(x, y));
                }
            }

            OnGridGenerated?.Invoke();
        }

        private void SpawnTile(Vector2Int coordinates)
        {
            var position = new Vector3(coordinates.x * _cellSize, 0f, coordinates.y * _cellSize);
            var tile = Instantiate(_tilePrefab, position, Quaternion.identity, _gridRoot);
            tile.name = $"Tile_{coordinates.x}_{coordinates.y}";
            _activeTiles.Add(coordinates, tile);
            OnTileSpawned?.Invoke(coordinates, tile);
        }

        private void ClearGrid()
        {
            foreach (var tile in _activeTiles.Values)
            {
                // Destroyed tiles compare equal to null through Unity's == overload, so no ?. here.
                if (tile != null)
                {
                    Destroy(tile);
                }
            }

            _activeTiles.Clear();
        }
    }
}
```

---

## Reference `.editorconfig`

Put this at the Unity project root. Naming rules are ordered from most to least specific (constants and static readonly before plain fields) because some tools apply them in file order. IDEs (Rider, Visual Studio, VS Code) apply it automatically.

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.{json,asmdef,asmref,yml,yaml}]
indent_style = space
indent_size = 2

[*.cs]
indent_style = space
indent_size = 4

# Line length: soft guide only, no automatic wrapping
max_line_length = 160
resharper_csharp_max_line_length = 160
resharper_csharp_wrap_lines = false

# Attributes on their own line
resharper_csharp_keep_existing_attribute_arrangement = false
resharper_csharp_place_attribute_on_same_line = never

# Braces: Allman, always required
csharp_new_line_before_open_brace = all
csharp_prefer_braces = true:warning
resharper_csharp_braces_for_ifelse = required
resharper_csharp_braces_for_for = required
resharper_csharp_braces_for_foreach = required
resharper_csharp_braces_for_while = required

# Namespaces: block-scoped (Unity compiles C# 9)
csharp_style_namespace_declarations = block_scoped:warning

# Access modifiers always explicit
dotnet_style_require_accessibility_modifiers = always:warning

# using directives
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false
csharp_using_directive_placement = outside_namespace

# var
csharp_style_var_for_built_in_types = true:warning
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_var_elsewhere = true:warning

# Don't push ?. / ?? : they skip Unity's destroyed-object check
dotnet_style_null_propagation = true:silent
dotnet_style_coalesce_expression = true:silent

# Constants (any access): PascalCase
dotnet_naming_rule.constants.symbols = constants
dotnet_naming_rule.constants.style = pascal_case
dotnet_naming_rule.constants.severity = warning
dotnet_naming_symbols.constants.applicable_kinds = field
dotnet_naming_symbols.constants.applicable_accessibilities = *
dotnet_naming_symbols.constants.required_modifiers = const

# Static readonly fields (any access): PascalCase
dotnet_naming_rule.static_readonly_fields.symbols = static_readonly_fields
dotnet_naming_rule.static_readonly_fields.style = pascal_case
dotnet_naming_rule.static_readonly_fields.severity = warning
dotnet_naming_symbols.static_readonly_fields.applicable_kinds = field
dotnet_naming_symbols.static_readonly_fields.applicable_accessibilities = *
dotnet_naming_symbols.static_readonly_fields.required_modifiers = static, readonly

dotnet_naming_style.pascal_case.capitalization = pascal_case

# Private and protected fields: _camelCase
dotnet_naming_rule.private_fields.symbols = private_fields
dotnet_naming_rule.private_fields.style = underscore_camel_case
dotnet_naming_rule.private_fields.severity = warning
dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private, protected, private_protected, protected_internal

dotnet_naming_style.underscore_camel_case.capitalization = camel_case
dotnet_naming_style.underscore_camel_case.required_prefix = _

# Interfaces: IPascalCase
dotnet_naming_rule.interfaces.symbols = interfaces
dotnet_naming_rule.interfaces.style = interface_style
dotnet_naming_rule.interfaces.severity = warning
dotnet_naming_symbols.interfaces.applicable_kinds = interface

dotnet_naming_style.interface_style.capitalization = pascal_case
dotnet_naming_style.interface_style.required_prefix = I
```
