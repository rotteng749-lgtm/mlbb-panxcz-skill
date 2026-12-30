# UI, UX, and configuration

This reference combines the overlay-specific lessons with the Dear ImGui
UI/UX engineering workflow from `imgui-ui-ux-engineering`
(github.com/muhosekerci/imgui-ui-ux-engineering), bundled at `tech-core` →
`references/companions/imgui/imgui-ui-ux-engineering/SKILL.md`. Read it
when doing a full design-system/workspace redesign or a structured UI review.
Also read `tech-core` → `references/companions/imgui/imgui-craft/SKILL.md` for overlay/HUD composition,
reference matching, motion, and its `references/performance.md` +
`assets/frame_budget.hpp` policy. The rules below are the parts that bite
hardest in an Android game overlay.
Note: upstream templates target Dear ImGui **1.92.0+** C++ (`FontScaleDpi`,
`IMGUI_HAS_DOCK`, etc.). Our Rust overlay uses `imgui 0.12` (vendored Dear
ImGui 1.89-era API): borrow its hierarchy/token/state principles, not
version-specific template calls, and verify against the crate bindings.

## Theming without losing smoothness

A tool UI is a settings surface that users keep open on a phone. Two lessons:

**Scale everything.** The overlay draws into physical pixels, so raw px sizes
look tiny on a 1440p phone and oversized on a tablet. Compute a scale factor
from screen size and multiply every padding, rounding, font and hit target by
it. Panel *width* scaling alone leaves text and buttons wrong, which is what
makes a layout look broken on other devices.

> Verified reference: MLBB overlay uses `u = k * 1150 / 540` and
> `FONT_PX = 34 * k * 0.80` derived from the short screen edge. Apply the
> scale once at startup / confirmed orientation change; never accumulate it
> frame after frame. In Dear ImGui C++ reset `ImGuiStyle` before
> `ScaleAllSizes()`; in `imgui-rs` rebuild fonts/styles before creating the
> renderer (font atlas is uploaded once).

**Keep the animation system; change only the palette.** A theme is a colour
block applied last in `ApplyTheme()`, overriding a small set of `ImGuiCol_*`
entries plus the rounding/spacing metrics. Animated widgets (switch fill, glow,
section bars) keep working because they read those colours rather than hardcode
them. When porting a theme that wants to zero out the accent, do not take it
literally — the accent is the visual language of every other theme in the tool.

**Gate per-theme behaviour, not per-theme checks.** Feature flags keyed on the
theme index let you restyle a theme without touching its feature code:

```cpp
static bool UiThemeSwitchRows(int t) { return t == 4; }
static bool UiThemeAllowsPolish(int t) { return !(t == 4 || t == 5 || t == 6); }
```

## Tokens, hierarchy, and states

Centralize measurements and semantic colors instead of sprinkling literals:

- **Surfaces**: `surfaceBase` (window/panel), `surfaceRaised` (inputs/rows),
  `surfaceOverlay` (popups/tooltips), `borderSubtle` / `borderStrong`.
- **Content**: `contentPrimary`, `contentSecondary`, `contentDisabled`.
- **Accent**: `accent`, `accentHover`, `accentActive` — focus, selection, and
  primary actions only.
- **Semantic**: `success`, `warning`, `danger` (plus surface variants for
  filled buttons). Don't reuse `danger` at arbitrary opacity for unrelated
  decorations.

Target at least **4.5:1** contrast for normal text and **3:1** for large text.
Never use color alone to carry state (selected/enabled/error); pair with text,
icon, or shape.

Design states deliberately: normal, hovered, active, selected, focused,
disabled (with a visible reason), empty, no-filter-result, loading, error,
success (undo when relevant), destructive confirmation. A settings page that
only looks right in the "all defaults" state is unfinished.

Hierarchy for a phone overlay:

- Rail/grid navigation lists destinations with icon + label/tooltip, current
  page clearly highlighted.
- Home shows at most 4–6 task cards, not every toggle.
- Each page keeps the primary controls visible without scrolling and moves
  rare settings behind disclosure/secondary rows.
- Status/error lines name the *reason* and next action, not bare "no target".

## Custom widgets

If a reference menu has a distinctive widget, port it and fix two things:

1. **Scale it.** A ported widget usually has hardcoded radii and a `GetFrameHeight()`
   frame size — fine at one resolution, visibly small at another.
2. **Bound it.** Check the computed inner size before calling ImGui's render
   helpers (`RenderCheckMark`, `RenderText`). A malformed size doesn't degrade,
   it draws broken rectangles.

Route custom widgets through one dispatcher so a theme can swap them without
touching call sites:

```cpp
namespace ImGui {
inline bool ToolCheckbox(const char* l, bool* v) {
    if (UiThemeMono(theme)) return MonoCheck(l, v);
    if (UiThemeSwitchRows(theme)) return SwitchStyled(l, v);
    return Checkbox(l, v);
}
}
#define Checkbox(label, v) ToolCheckbox(label, v)
```

`IMGUI_DEFINE_MATH_OPERATORS` is usually **not** defined in game overlays, so
`ImVec2 + ImVec2` does not compile. Write component arithmetic explicitly; do
not turn the macro on for one widget and pull it into every include.

For custom draw-list controls define: the hit rect in the same coordinate
model, a unique ID, the full state matrix, click/drag/cancel behavior, and
clipping. On touch use a hit target of at least ~44 dp equivalent (scaled by
the UI scale), and give sliders/checkboxes generous invisible padding — a
12 px rail icon is not a touch target.

## Immediate-mode correctness

These three rules prevent the most expensive overlay bugs:

1. **Unique, stable IDs.** Repeated labels inside loops collide. Use
   `PushID(objectId)` / `PopID()`, `##suffix` for invisible disambiguators,
   and `###` when the visible label changes but identity must not. In Rust
   `imgui-rs`: `ui.push_id(stable_key, || ...)`, or
   `format!("##row_{stable_key}")`; never rely on a bare list index when
   items can reorder.
2. **Balanced scopes.** Every `Push*` has its `Pop*` and every `Begin*` its
   `End*` on every branch, including early returns. In C++ use small RAII
   guards; run `tech-core` → `references/companions/imgui/imgui-ui-ux-engineering/scripts/check_imgui_cpp.py` on changed
   C++ files. In `imgui-rs` a `push_style_var` guard must be dropped **before**
   the window token is ended/dropped:
   ```rust
   let _pad = ui.push_style_var(StyleVar::WindowPadding([0.0, 0.0]));
   if let Some(_child) = ui.child_window("##content").begin() { ... }
   drop(_pad);   // must be popped BEFORE End window
   drop(tok);
   ```
   Getting this wrong triggers the ImGui assertion
   `SizeOfStyleVarStack >= g.StyleVarStack.Size` (`ImGuiStackSizes::
   CompareWithCurrentState`) and kills the overlay on the first frame.
3. **One model source of truth.** The App/config state owns values; extra UI
   state is only for open panes, filters, drag previews. Never keep a second
   copy of a setting in a widget-local static.

## Input and touch

- Forward raw touch/mouse into ImGui once per frame before `new_frame`,
  including releases; stale `MouseDown` turns taps into stuck drags.
- On Android an overlay window that takes touches can starve the game:
  `InvisibleButton`/hit-test only the visible UI rects, and when minimized
  keep only the small handle interactive.
- Respect `io.WantCaptureMouse`-equivalent behavior for the overlay itself:
  don't let game-facing synthetic gestures fight the menu while the user is
  dragging a slider.
- Request default keyboard focus only after an explicit navigation/reopen,
  never every frame. Escape/cancel must close popups and cancel drags.
- Mirror state visually: pressed slider knob, selected rail item, hover fill.
  Every synthetic touch must be released on every exit path.

## Performance, frame pacing, and heat

A standalone overlay is a second full-screen transparent surface composited
over the game every frame. On a 2460x1080 90/120 Hz phone, rendering it
uncapped costs measurable GPU time and heats the device, which then throttles
the game and shows up as frame drops. Debug first, then optimize:

1. **Set vsync / cap FPS explicitly.** Call `eglSwapInterval(display, 1)`
   after `eglMakeCurrent`. A missing swap interval can let `eglSwapBuffers`
   return immediately, spin at max FPS, and burn CPU/GPU. Port the C++
   `perfMode` + `perfFpsCap` (30/45/60/90/120, default 60) and sleep until the
   next frame deadline; resync instead of catching up in a burst.
2. **Measure before changing visuals.** Log over a window: fps, avg frame ms,
   max frame ms, and split UI work vs swap wait. In C++ the benchmark prints
   per-stage breakdown (`hdr/scan/drone/room/begin/ui/end`) and stall counts;
   in Rust `PANXCZ_BENCH=1` prints `[BENCH] fps avg max n`.
3. **Do not allocate every frame in hot paths.** No growing `Vec` pushed each
   frame, no `format!`/`String` labels rebuilt for static widgets unless the
   number changed, no per-frame `CString` for GL lookups, no per-frame
   font/theme rebuild. Layer animations with cheap float approaches.
4. **Skip work when nothing changed.** If the overlay is static (menu idle, no
   touch, no animation, no game-driven ESP data), skip or throttle redraw
   (`eglSwapBuffers` at 30 fps or only on dirty state) instead of resubmitting
   the same frame at panel refresh rate.
5. **Clip and virtualize.** Any scrolling list uses `ImGuiListClipper` /
   visible-row culling. Never emit thousands of rows or hidden-page widgets.
6. **Heavy game work belongs on a budget.** Expensive memory scans/room info/
   drawing are throttled in perf mode, not run per rendered frame. Keep game
   FPS as the priority; the overlay yields, never the reverse.

Useful acceptance check after UI work: run on device with `PANXCZ_BENCH=1`,
confirm avg frame under budget, no repeated `max` spikes caused by UI work,
and no unbounded memory growth in `/proc/<pid>/status` over minutes.

## Configuration file

Plain `key=value` in `/data/local/tmp`. Rules:

- **Clamp on load, always.** A stale config from another phone carries values
  that are nonsense here; clamp each to its UI range instead of trusting it.
- **Respect a "0 means unlimited" sentinel.** If the UI allows 0 = off, the
  loader's lower clamp must be 0. Clamping to 1 makes the option unreachable —
  a bug that looks like "the setting does nothing".
- **Keep format compatibility when porting C++ to Rust.** `accentR/G/B` are
  0..255 ints plus `accentCustom=1`; scaled values keep their C++ names and
  units (`aimRange100`, `*Thickness10`, `minionDotSize` tenths, `droneWidth`
  int 5..60, `siennaWin*` rounded ints). Round-trip unknown keys instead of
  dropping them.
- **Deleted features must lose their config keys too.** Leave a key in the
  loader and an old config can re-enable behaviour that has no UI switch left.
  A feature with no off switch is worse than a missing feature.
- Autosave on a timer plus on change, so a kill doesn't lose settings.

## Feature removal

When removing a feature, remove: the UI, the toggle global, the engine path,
**and the config key**. Verify no leftover write path by grepping the removed
symbol; if the name still appears in a tick, the feature is merely invisible,
not gone.

Move survivors to a new tab rather than deleting the tab wholesale — users
lose the calibrations and settings that lived in it.

## UI review checklist

| Area | Symptom to look for | Correction |
|---|---|---|
| Identity | Repeated label in a loop, random index, state loss in a changing title | Stable object ID with `PushID`/`##`/`###` |
| Stack | Conditional pop, skipped `End`, StyleVar popped after `End` | Pair every branch; guard drops before window token ends |
| Focus | Selected row takes focus again every frame | Request focus only after explicit navigation |
| Nullable text | Pointer-backed model field reaches text/`strcmp` without a guarantee | Non-null invariant or safe fallback helper |
| State | Two copies of the same data in UI and model | One model source; temporary UI state only |
| Input | Overlay gesture fires while menu control is active | Forward input first, separate menu hit rects |
| Scale | Tiny spacing/text or blurry fonts on other phones | Reset style then scale all metrics/fonts/hit targets once |
| Contrast | Gray-on-gray labels, color-only selection | Semantic tokens, >=4.5:1 text, text/icon + color |
| Large data | Stutter scrolling rows rebuilt each frame | Filtered index + `ImGuiListClipper`, visible geometry only |
| Perf/heat | 60+ fps full-screen swap with idle menu, per-frame `format!` | `eglSwapInterval(1)`, FPS cap, dirty-skip, no hot-path alloc |
| Error flow | Silent failure, disappearing toast, no recovery | Persistent error summary + retry/cancel/undo |
