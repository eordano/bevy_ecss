# Port notes: bevy 0.16 -> 0.17

Branch `0.17`, based on robtfm's `0.16` branch.

## Dependency change

`Cargo.toml`: bevy is now pulled from crates.io at `0.17.3` (both the main
dependency and the dev-dependency block), replacing the previous
`git = "https://github.com/robtfm/bevy", branch = "release-0.16-dcl"` source.

The dev-dependency block additionally enables the `x11` bevy feature. In 0.17
`bevy_winit` no longer pulls in a winit windowing backend by default, so without
an explicit backend feature winit fails to compile
(`The platform you're compiling for is not supported by winit`). `x11` matches
what bevy-explorer enables. This only affects examples/tests, not the library.

## Source changes (all in `src/`)

1. **`JustifyText` -> `Justify`** (`property/impls.rs`, `TextAlignProperty`).
   `JustifyText` was renamed to `Justify` in 0.17. Cache type and the
   `Left/Center/Right` variants updated.

2. **`AssetEvents` -> `AssetEventSystems`** (`lib.rs`).
   The `bevy::asset::AssetEvents` system set was renamed to `AssetEventSystems`
   (the old name remains as a deprecated type alias, which no longer resolves as
   a value). Updated both the import and the `.in_set(...)` call in the
   hot-reload path.

3. **`HierarchyPropagatePlugin::default()` -> `::new(PostUpdate)`** (`lib.rs`).
   In 0.17 `HierarchyPropagatePlugin` dropped its `Default` impl; the plugin now
   requires an explicit schedule via `::new(schedule)`. Both the `TextFont` and
   `TextColor` propagation plugins now run in `PostUpdate`.

4. **`EventReader` -> `MessageReader`** (`system.rs`, `hot_reload_style_sheets`).
   0.17 renamed the buffered-event (`EventReader`/`EventWriter`) API to the
   message API. `AssetEvent` is read via `MessageReader<AssetEvent<...>>`.

## Already-compatible (no change needed)

- `BorderColor::all(*cache)` in `BorderColorProperty` — the branch already used
  the per-side `BorderColor` API (from the "fix for separate border colors"
  commit), which is the 0.17 shape.
- No `ScrollPosition` or `UiSystem`/`UiSystems` usages exist in this crate, so
  those 0.17 migrations did not apply.

## Verification (0.17)

- `cargo build` — clean, no warnings.
- `cargo build --examples --tests` — clean.
- `cargo test` — 12 unit tests + 4 doc-tests pass.

---

# Port notes: bevy 0.17 -> 0.18

Branch `0.18`, based on the `0.17` branch.

## Dependency change

`Cargo.toml`: bevy bumped to `0.18.1` from crates.io (both the main dependency
and the dev-dependency block). No feature changes were needed; the `x11` /
`bevy_winit` setup from 0.17 still applies.

## Source changes (all in `src/`)

1. **`ComponentTicks` moved module** (`system.rs`).
   `bevy::ecs::component::ComponentTicks` -> `bevy::ecs::change_detection::ComponentTicks`.
   In 0.18 the tick types live under `change_detection` (re-exported via
   `change_detection::tick`). Only the import path changed; the trait method
   `get_change_ticks` returning `Option<ComponentTicks>` is unchanged.

2. **`AssetLoader` now requires `TypePath`** (`stylesheet.rs`).
   `bevy_asset` 0.18 added a `TypePath` bound to the `AssetLoader` trait. Added
   `bevy::reflect::TypePath` to the derive on `StyleSheetLoader`.

3. **`LoadContext::path()` returns `&AssetPath` instead of `&Path`** (`stylesheet.rs`).
   `AssetPath` has no `to_str()`. Updated to `load_context.path().path().to_str()`
   (the inner `AssetPath::path()` yields the `&Path`).

## Already-compatible (no change needed)

- `BorderColor::all(*cache)` in `BorderColorProperty` — unchanged in 0.18.
- The 0.18 UI migrations (`BorderRadius` becoming a `Node` field, `LineHeight`
  becoming a separate component, `ScrollPosition`, `BorderRect`/`TextLayoutInfo`
  field reshapes) do not apply: this crate uses none of those types. Only
  `BorderColor` is touched among UI components.
- `MessageReader` / `AssetEventSystems` / `HierarchyPropagatePlugin::new(...)` /
  `Justify` from the 0.17 port are all unchanged in 0.18.

## Verification (0.18)

- `cargo build` — clean, no warnings.
- `cargo build --examples --tests` — clean, no warnings.
- `cargo test` — 12 unit tests + 4 doc-tests pass.
