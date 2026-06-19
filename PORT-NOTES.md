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

---

# Port notes: bevy 0.18 -> 0.19

Branch `0.19`, based on the `0.18` branch.

## Dependency change

`Cargo.toml`: bevy bumped to `0.19.0` from crates.io (both the main dependency
and the dev-dependency block). No feature changes were needed; the `x11` /
`bevy_winit` setup from earlier ports still applies.

## Source changes (`src/`)

1. **`SystemState::get` / `SystemState::get_mut` now return `Result`** (`system.rs`).
   In 0.19 system-param fetching returns
   `Result<_, SystemParamValidationError>` (validation moved to fetch time)
   instead of panicking. Three call sites updated:
   - `ComponentFilter::filter` — `self.get(world)` matched; on `Err` returns an
     empty `SmallVec` (no entities selected).
   - `prepare` — `params.get(world)` wrapped in a `let Ok(..) else { return; }`.
   - `watch_tracked_entities` — `query_state.get_mut(world)` wrapped in a
     `let Ok(..) else { continue; }`.

2. **`TextFont.font`: `Handle<Font>` -> `FontSource`** (`property/impls.rs`,
   `FontProperty`). The text engine moved from Cosmic Text to Parley; `font` is
   now a `FontSource` enum (`Handle` / `Family`). Updated to
   `asset_server.load::<Font>(cache).into()` (`Handle<Font>: Into<FontSource>`).

3. **`TextFont.font_size`: `f32` -> `FontSize`** (`property/impls.rs`,
   `FontSizeProperty`). `font_size` is now a `FontSize` wrapper enum
   (`Px` / `Rem` / `Em` / `Vw` / `Vh` / `VMin` / ...). CSS `font-size` values are
   pixel sizes, so the parsed `f32` is wrapped as `FontSize::Px(*cache)`.

## Source changes (`examples/`)

- `simple_ui.rs` and `theme.rs` construct `TextFont` literals: every
  `font: asset_server.load("...")` gained `.into()`, and every
  `font_size: <f32>` was wrapped in `FontSize::Px(...)`. Same change as the
  library `TextFont` migration above.

## Already-compatible (no change needed)

- `BorderColor` API (per-side / `all`) unchanged in 0.19.
- `Justify`, `MessageReader`, `AssetEventSystems`,
  `HierarchyPropagatePlugin::new(...)`, `ComponentTicks` import,
  `AssetLoader: TypePath`, `LoadContext::path()` from earlier ports all
  unchanged in 0.19.
- The "Resources are now Components" 0.19 change did not require edits here: the
  `ComponentFilter` query is `Query<Entity, With<T>>` (filtered by the user
  component, so resource entities don't leak in), and the crate has no broad
  unfiltered `Query<Entity>` / `Query<()>` over the world.
- `AssetServer::load` still accepts `&str` / `impl Into<AssetPath>` paths; no
  `*_str` rename was needed for the call sites this crate uses.

## Verification (0.19)

- `cargo build` — clean, no warnings.
- `cargo build --examples --tests` — clean, no warnings.
- `cargo test` — 12 unit tests + 4 doc-tests pass.
