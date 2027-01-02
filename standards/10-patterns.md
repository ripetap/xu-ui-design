# Page patterns

Page patterns combine basic components to show complete tasks. All project names, records and statuses are recognizable demo data and do not connect to real repositories.

## Component composition blueprints

Before assembling full pages, use the six predefined component composition blueprints instead of improvising ad-hoc padding, font sizes or alignments:

- **Action cluster and segmented group (`.xu-cluster` / `.xu-button-group`)**: Space peer action buttons by `8 px` (`space-2`) in the order Primary → Secondary → Ghost → Danger. Use `.xu-button-group` for mutually exclusive view or chart mode switches with `aria-pressed="true"` on the active item.
- **Search and filter toolbar (`.xu-toolbar`)**: Combine a flexible search field (`flex: 1 1 200px`), compact filter selects (`144 px`) and a trailing action button. Align cross-axis items to the bottom (`align-items: flex-end` / native `layout.CROSS_END`) so labeled inputs and standalone buttons share the same `40 px` control box baseline.
- **Form stack and two-column grid (`.xu-stack` / `.xu-form-grid`)**: Space vertical field stacks by `20 px` (`space-5`) and desktop two-column grids by `32 px` (`space-8`). Every field follows the three-tier vertical rhythm Label (`14 px` `600`) → Control (`40 px`) → Helper or Error (`14 px`) with `8 px` (`space-2`) internal gap; checkboxes and switches occupy their own row.
- **Three-section card panel (`.xu-card`)**: Matching native `widgets.CardRegions`, structure cards into `.xu-card-header` (left `16 px` title and `12 px` subtitle, right status badge), `.xu-card-body` (form, chart or `.xu-kv` specification rows) and `.xu-card-footer` (left `12 px` monospace receipt/meta, right `.xu-cluster` actions).
- **Structured list row (`.xu-list` / `.xu-list-row`)**: Matching native `widgets.ListRow`, lay out each row in three columns—leading `20 px` icon, stacked `14 px` `500` title and `12 px` `muted` description, and right-aligned monospace metadata or `sm` ghost action.
- **Master-detail split workbench**: Pair a navigation or file-tree rail on the start side with a main workspace (`xu-tabs` → `.xu-toolbar` → table or chart stage → status/pagination bar) while preserving a single primary scroll container.

## Settings page

Order the page as "Basic information → Behavior preferences → Save result". Field labels sit above fields, and help text follows the field. Setting changes are first kept as a draft. After a successful save, show a clear result. If storage fails, keep the input and allow retry. The example's local storage key is xu-ui-demo-settings. No backend API is used.

The save button confirms in place; the result remains below it. Editing again immediately returns to an unsaved state.

Acceptance: saved content is read after refresh. Invalid names block saving. When storage is disabled, show the failure and do not pretend it succeeded. The example does not save personal information or credentials.

## Data list

The order is "Title and create entry → Search → Status filter → Data table → Result count". Column names explain their meaning. Text is left-aligned and numbers are right-aligned. Row actions state their target. Prefer table to keep semantics. On narrow screens, let the table container scroll on its own.

Acceptance: keyword and status filter together. No results shows a clear-filters action. The details button shows the corresponding demo project. Sort buttons sit in column headers that carry aria-sort. Status text must not be replaced by icons.

Creation opens a named local demo form in the current page. Empty or duplicate names keep focus on the error. Success inserts one draft record, clears search/status filters and focuses the new row name. Records are held on the current page and reset on refresh; no repository is created.

## Empty states

Explain the current situation, what caused it and the next step available. An initial empty state provides a create entry. A filtered empty state provides clear filters. Do not write "No permission", "Network error" and "No data yet" all as "No data".

## Desktop window chrome and controls

XUOS and every XU desktop application (Forge, Prompt, Horizon, Scope, and future tools) share one unified top-left window chrome pattern so window management remains predictable across macOS, Windows, Linux, and XUOS.

- **Resting state (app LOGO)**: A `32 x 32 px` application LOGO sits vertically centered in the top bar with equal top, bottom, and left margin (`m = (bar_h - 32) / 2`, e.g. `6 px` in a `44 px` bar -> `left_inset = 50 px`, `r = 8 px` on all four corners), rendered from each program's real official logo resource (`assets/logo.png` rasterized from `site/assets/*_mark.svg` in Forge/Prompt/Horizon, `dock_sprites` in XUOS Desktop, `./assets/brand/xu-classic.svg` in Web) rather than a placeholder letter or generic glyph. Do not duplicate the application logo beside this slot. When Always-on-Top (Pin) is active, render a `7 x 7 px` `#2563eb` status dot badge at the bottom-right corner of the idle LOGO.
- **Hover / focus reveal**: Entering the `32 x 32 px` corner trigger zone (`x = 0..31`, `y = 0..31`) or focusing into the control cluster swaps the LOGO in place with **all `4` fixed shaded semantic-color buttons forming one `32 x 32 px` rounded square** (`15 x 15 px` quadrants with a `2 px` center gap and a permanent truly transparent `6 x 6 px` circular center cutout that none of the 4 buttons can cover, subtle vertical tonal sheen, no outer tray box). Hovering or focusing an enabled button expands it `+1 px` inward toward the center to `16 x 16 px` (leaving a `1 px` gap to neighbors and keeping the transparent center cutout clear), shifts its color, and reveals ONLY that button's glyph.
- **Modal, dialog, and sub-windows**: Every modal dialog, overlay sheet, and secondary window uses a compact top-left symmetric position (`top = m`, `left = m`, `m = (hdr_h - 22) / 2`) with a single solid **`22 x 22 px` rounded-square Close button (`r = 5 px` on all four corners)** — shaded red with no glyph at rest, shifting red and revealing `x` on hover or focus. Never place a window Close button on the top-right.
- **Fixed 2x2 corner mapping**:
  - Top-Left (slot 0): **Close** (`#ff5f57` / `#e0443e`, glyph `#4d0000`) — mandatory, always constructed.
  - Top-Right (slot 1): **Maximize / Restore** (`#28c840` / `#1aab29`, glyph `#064e18`) — optional; toggles deterministically back to the exact saved pre-maximize frame and switches to the overlapping-squares Restore glyph when maximized.
  - Bottom-Left (slot 2): **Minimize** (`#febc2e` / `#d89e24`, glyph `#6b4400`) — optional.
  - Bottom-Right (slot 3): **Pin / Unpin Always-on-Top** (unpinned `#38bdf8` / `#0284c7`, pushpin `#082f49`; pinned `#2563eb` / `#1d4ed8`, pushpin `#ffffff`) — optional.
- **System-level optional disable**: Maximize, Minimize, and Pin can be turned off at the OS or desktop policy level (`winctrl_min`, `winctrl_max`, `winctrl_pin` in XUOS `/tmp/desktop.conf` or hosted `~/.config/xu/window_controls.conf` / `%APPDATA%\xu\window_controls.conf`, overridable via `XU_WIN_CTRL_MIN`, `XU_WIN_CTRL_MAX`, and `XU_WIN_CTRL_PIN`). Close is mandatory and always enabled. All `4` corners **must always render**; disabled optional controls render in muted gray (`--xu-win-idle`: `#52525b` dark / `#c4c4cc` light) at `15 x 15 px` with no hover expansion, no color shift, no glyph, arrow cursor, and no click action.
- **Single-window launch and toolbar zoning**: Desktop workbenches avoid duplicate Always-on-Top toggles elsewhere in the window chrome, keep file-management sidebars collapsed by default where appropriate, allow zero open tabs with an actionable empty state, and partition trailing toolbar controls into clear functional capsules.

## About dialog

Every published XU desktop application (Assets, Folio, Forge, Prompt, Horizon, and subsequent apps) uses a single **two-column About dialog (`580 x 364 px`)** with no loud orange borders or headers and no two-layer About-to-Sponsor modal jump. Opening either the About or Sponsor entry displays the same unified view with `sponsor_qr.png` loaded immediately:

- **Outer shell and scrim**: `W = 580 px`, `H = 364 px`, centered within the window with at least `8 px` margin, `r = 14 px`, soft shadow, `elevated_bg`, `1 px` neutral `border_rgb`, and backdrop scrim alpha `~148 / 255`.
- **Header (`44 px`)**: Bottom `1 px border_rgb`; a **single top-left Close button (`22 x 22 px`, `r = 5 px`)** placed symmetrically at `(rx + 11, ry + 11)` via `widgets.paint_modal_close_argb_ptr` (shaded red with no glyph at rest, shifting red and revealing `x` on hover/focus); title at `x = rx + 44`, vertically centered `13.5 px` semibold `fg_rgb` (`About <AppName>`). **Do not add a duplicate bottom Close button**; close via the top-left button, `Esc`, or clicking outside the dialog.
- **Left column (`x = rx + 20, w = 320 px, y = ry + 62..344`)**:
  1. **Identity block (`y = ry + 62, h = 56 px`)**: `48 x 48 px` real app logo (`r = 12 px`), app name (`16 px` bold) with inline version pill `vX.Y.Z` (`11 px`, `chip_bg`, `1 px border_rgb`, `r = 5 px`, `h = 20 px`), and subtitle `<app_id> · MIT · <id>.xulang.org` (`11.2 px muted`).
  2. **Software Update card (`x = rx + 20, y = ry + 134, w = 320 px, h = 112 px, r = 10 px, surface_bg, 1 px border_rgb`)**: Row 1 shows `Software Update` on the left and a semantic status dot/label on the right (`Up to date` `#22C55E` / `Checking…` `accent` / `vNext available` `#D97706` / `Updating…` `accent` / `Restart to apply` `#22C55E` / `Check failed` `#EF4444` / idle `Current vX.Y.Z` `muted`). Row 2 shows a single-line clipped detail (`w = 292 px, 11.2 px muted`). Row 3 (`y + 68, h = 30 px, 8 px` gap) holds a primary button (`w = 116 px`: `Check Updates` / `Update Now` / `Retry`) and a secondary tonal button (`w = 102 px`: `Rollback` when `.prev` exists, otherwise an app-specific action such as `App Store` or `Verify Assets`).
  3. **Feedback & Support card (`x = rx + 20, y = ry + 260, w = 320 px, h = 84 px, r = 10 px, surface_bg, 1 px border_rgb`)**: Label `Feedback & Support`, email `nouoxu@gmail.com` (`13.2 px` mono/semibold `accent_rgb`), and tonal `Copy` button (`rx + 260, ry + 300, 66 x 28 px, r = 6 px`).
- **Vertical divider**: `1 px border_rgb` at `x = rx + 356, y = ry + 62..344` (`h = 282 px`).
- **Right column — Support RipeTap (`x = rx + 372, w = 188 px, y = ry + 62..344`)**: Centered title `Support RipeTap` (`13.5 px`), subtitle `Back independent Xu tools` (`11 px muted`), white QR frame `156 x 156 px` `r = 10 px` at `(rx + 388, ry + 104)` with `6 px` padding (`144 x 144 px` `sponsor_qr.png`), caption `WeChat Sponsor QR` (`y = ry + 266`), Ko-fi button (`rx + 376, ry + 294, 180 x 32 px, r = 7 px`, tonal in Chinese locales, subtle amber `#D97706` / hover `#F59E0B` in English `Support on Ko-fi`), and footer `Thank you for your support` (`y = ry + 330`).
- **Web / built-in HTML pages**: Pages such as Horizon's `horizon://about` render the same two-column card inside the app shell (identity + update actions + email copy | QR + Ko-fi), and `?sponsor=1` opens the same unified view.

## Adaptation principles

On mobile, keep primary actions and error messages. Forms become a single column. Horizontally scrollable data still has visible headings. Do not scale the desktop canvas down proportionally into an unreadable screenshot. The mobile preview in the examples is a real DOM container, and the whole browser at narrow width must also be checked.

Continue reading: [Layout and spacing](04-layout.md), [Forms and input](07-forms.md).
