# Dalimao ShortCuts

<p>
  <a href="README.md">中文</a> ｜ <b>English</b>
</p>

An AEGP plugin for Adobe After Effects (Windows): a **radial hotbox menu** and a **searchable command palette** over your scripts, effects, animation presets and the built-in AE commands, plus a set of small tools that are normally buried in menus.

The two central pieces are the hotbox and the search menu; everything else is built on the same infrastructure.

## Download

Latest package: [Releases](../../releases/latest) — Windows x64, After Effects 2024 or later.
(Writing into `Program Files` requires administrator rights.)

---

## Requirements

- **Windows**
- **After Effects 2024 or later** (AEGP plugin, built against the AE 25.6 SDK)
- No installer, no background service, no registry writes — the plugin reads JSON files from its own folder

## Install

1. Download `DalimaoShortcuts_vX.Y.Z.zip` from [Releases](../../releases).
2. Unzip and move the whole `DalimaoShortcuts` folder into:

   ```
   <drive>:\Adobe\Adobe After Effects 20XX\Support Files\Plug-ins\DalimaoShortcuts\
   ```

3. Restart After Effects. The four hotboxes appear under **Window → Dalimao → Hotbox 1 … 4**.

Assign shortcuts to those four menu items in **Edit → Keyboard Shortcuts** (for example `F1`–`F4`).

Bundled contents:

```
DalimaoShortcuts.aex            main plugin
hotbox_config.json              shared config (colors, layout, keys)
hotbox_1.json … hotbox_4.json   sector definitions per hotbox
favorites.json                  pinned entries (created on first pin)
favor_tool.json                 favorites tool list (created on first add)
translations.json               UI strings, command / effect name mappings (editable)
工具脚本\                        the plugin's own scripts (managed on update)
jsx\                            your scripts (never modified by the plugin)
debug\                          logs (settings_debug.log, fillfx_debug.log, …)
```

---

## Hotbox

A ring of eight sectors that opens at the cursor.

### Interaction

1. Press the hotkey (or use the Window menu) — the ring appears at the cursor position.
2. Move the mouse outside the center circle — the sector in that direction highlights and a blue arc in the center points at it.
3. **Left-click** executes the highlighted sector. The **confirm key** (default `` ` ``) does the same for the sector under the cursor.
4. **Right-click**, `Esc`, or the **cancel key** (default numpad `.`) closes the ring.

### What a sector can run

| Binding | Execution |
|---|---|
| `.jsx` / `.jsxbin` | Run by the shared script runner (a per-run context object is injected and removed) |
| Effect | Added by matchName to the selected layers |
| Animation preset (`.ffx`) | `applyPreset(File(...))` on the selected layers |
| AE command | Dispatched to AE by command id |
| Plugin tool | Opens the corresponding plugin panel |

### Four hotboxes, four variants each

- **4 independent hotboxes**, each with its own JSON file and its own 8-sector layout.
- **4 variants per hotbox**: no modifier / `Shift` / `Ctrl` / `Alt`. Editing happens per variant in the settings window.
- Switching mode is configurable (`mod_hold` in `hotbox_config.json`):
  - **Hold**: the variant is active while the modifier is held.
  - **Toggle** (default): press the modifier once to switch to that variant, press it again to return to the unmodified one.
- While the ring is open: the **`1 / 2 / 3 / 4` tabs** switch hotbox, and the wheel switches hotbox from anywhere on the ring (the wheel over the modifier tab row switches variant instead). Digits pressed inside the ring execute sector hotkeys, not hotbox switching.

### Sector hotkeys

Each sector can carry a single key — digit, letter, or `F`-key — drawn at the right edge of its rectangle. Pressing that key while the ring is open executes the sector without moving the mouse. Clearing a binding keeps its hotkey.

### Positioning

- The ring window is centered on the cursor.
- **Edge protection** (setting, on by default): the ring is clamped so that the **visible** sector rectangles stay inside the monitor work area (taskbar excluded). The clamp is computed from the measured sector rects after the first render, so the ring can sit flush against the edge.
- With edge protection off, the ring is placed exactly at the cursor.
- The ring can be **moved with the middle mouse button** at any time.

### Settings window

Opened from the gear icon on the ring. Left side: live preview of the ring, hotbox tabs `1–4`, and variant tabs. Right side: binding editor, layout distances, colors, keys (confirm / cancel / tab), search-menu tab order and visibility, UI language, and the edge-protection toggle. All changes are written to JSON.

---

## Search menu

Press **`Tab`** inside the ring (or start typing) to open a searchable list over every item type the plugin can execute.

### Sources

Tab-based, selection-aware:

- **Scripts** — a folder tree built from the subfolders of `jsx\`, plus a separate top-level group for the plugin's own `工具脚本\`
- **Effects**
- **New layer** (including the plugin's parametric shape-layer commands)
- **Commands** — AE menu commands, with their default shortcut shown as a keycap when one exists
- **Masks / shape operators / text animators / fonts / layer styles** — only when the current selection can accept them
- **ALL** — one merged list, each row prefixed with its source

### Matching

Three strategies, evaluated together:

- case-insensitive **substring**
- **subsequence** matching (Blender-style): `cv` → *Color Vibrance*
- **pinyin initials** for CJK names, from a GB2312 initial table: `xjtc` → 修剪图层入点

Script rows match against the **group chain plus the file name**, so `模板`, `template`, `模板\scriptui` and `ScriptUI Template` all find the same script. The ALL tab also accepts a **`@letter` prefix** to restrict the search to one source, e.g. `@e fill` (effects) or `@c 修剪` (commands).

### Keyboard and mouse

| Input | Action |
|---|---|
| `Tab` | next tab (the query is preserved) |
| `Shift` + wheel | switch tab from anywhere in the list |
| `↑` `↓` `PgUp` `PgDn` / wheel / scrollbar | move |
| `Enter` | apply the **keyboard-selected** row |
| confirm key (default `` ` ``) | apply the row **under the cursor** |
| `Ctrl+1` … `Ctrl+N` | apply the N-th visible row |
| right-click a row | *Add to hotbox* (pie picker) or *Pin / Unpin* |

Keyboard selection and mouse hover are independent: the hovered row is drawn blue, while the keyboard selection carries a blue left bar, so both are visible at the same time.

### Row count and width

Default 6 rows. Dragging the **bottom edge** changes the row count (`search_rows`) and dragging the **right edge** changes the width (`search_width`), both persisted immediately.

### Tab strip

Tabs can be reordered and hidden in the settings window. Hidden tabs are drawn as **small dots above the strip**: hover shows the name, click reveals the tab, dragging reorders it, and dragging a visible tab down onto the dot row hides it. Order and visibility are stored in `search_tab_order` / `search_tab_hidden`.

### Pinning

Pinned entries live in `favorites.json`, newest first, shared with the settings UI. Pinning the same entry again moves it back to the top; unpinning removes it.

---

## Tools

Available from the **tools** tab of the search menu, from `@g` in the ALL tab, or bound to a hotbox sector.

| ID | Tool | What it does |
|---|---|---|
| `-56` | Fill / Stroke | Fill and stroke type (solid / linear / radial / none) on shape layers, with a Shift queue for combinations |
| `-57` | Keyframe Ease | Influence and spacing on the selected keyframes; `Shift` snaps to 0 / 50 / 100 and 0 / 100 / 200 |
| `-58` | Position Offset | Angle dial, distance, frames, keyframe / opacity / direction toggles; writes an expression |
| `-59` | Pick Layer | Picks the layer actually under the cursor by injecting a single click, then lets you choose from the stack |
| `-66` | Time Offset | Staggers layer start times by frames or seconds, with lock / random modes; always whole frames |
| `-68` | Expression Bind | Bind one layer's property expression to another property via a two-panel picker |
| `-69` | Align | 12 align commands (selection / composition × 6 edges) with mutual exclusion and a Shift queue |
| `-70` | Favorites | Your own list with auto-assigned letter keys and `Ctrl+1–6` |

Also available: slider adjustments for selected properties, batch effect paste (by matchName), copy property path expressions, view zoom presets, and parametric shape-layer creation.

## Other

- **AE-style color picker** — swatches, hue bar, new/current preview, RGB / HSB / hex fields, magnifier eyedropper. Used by the fill/stroke panel and by any color parameter in the slider panel.
- **Bilingual UI** — Chinese / English out of the box; strings and command/effect name mappings live in an editable `translations.json`, so another language can be added without a rebuild.
- **Panels** — confirm / cancel keys are configurable; middle-drag moves any panel; `Esc`, right-click, or a click outside closes it; there is an optional close-on-mouse-leave mode.
- **Script UI host** — before running any script, the plugin injects `$.global.DALIMAO_CTX` (cursor position, screen, plugin directory) and removes it afterwards, so your own ScriptUI panels can open at the cursor.

## Configuration

All configuration is JSON next to the `.aex`:

| File | Contents |
|---|---|
| `hotbox_config.json` | colors, layout distances, keys, search tab order/visibility, per-panel state |
| `hotbox_1.json … hotbox_4.json` | the 8 sector bindings and hotkeys per hotbox, for all four variants |
| `favorites.json` | pinned search entries |
| `favor_tool.json` | favorites tool entries and their letter keys |
| `translations.json` | UI strings and name mappings |

Changes to JSON files require an AE restart; script files do not.

## License / feedback

This is a personal tool published as-is. Bug reports and feature requests are welcome through GitHub issues.
