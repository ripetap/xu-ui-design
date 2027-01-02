# Window controls

Unified top-left window chrome shared across XUOS and all XU desktop applications, modals, dialogs, and overlays. Main windows show a `32 x 32 px` app LOGO vertically centered in the top bar with equal top, bottom, and left margin (`m = (bar_h - 32) / 2`, e.g. `6 px` in a `44 px` bar, `3 px` in a `38 px` bar, `12 px` in a `56 px` bar) and `8 px` radius on all four corners, revealing all `4` fixed buttons forming one `32 x 32 px` rounded square (`15 x 15 px` quadrants with a `2 px` center gap and a truly transparent `6 x 6 px` circular center cutout that none of the 4 buttons can cover; hovering/focusing an enabled button expands it `+1 px` inward toward the center to `16 x 16 px` while keeping the outer boundary and center cutout fixed). Close is mandatory and always enabled; disabled optional buttons remain rendered in muted gray (`--xu-win-idle`) without hover expansion, color shift, or glyph. Enabled buttons shift color and reveal their glyph ONLY while hovered or focused (subtle vertical tonal sheen, macOS-like hover symbol reveal). Modal and dialog windows always show a compact symmetric top-left `22 x 22 px` rounded-square Close button (`m = (hdr_h - 22) / 2`, `r = 5 px` on all four corners) — shaded red with no symbol at rest, shifting red and revealing `x` on hover/focus. Never place window Close on the top-right.

## Structure

- Top-left corner trigger zone (`32 x 32 px`, vertically centered with equal left margin `m = (bar_h - 32) / 2`, e.g. `x = 6..37`, `y = 6..37` in a `44 px` bar)
- Resting `32 x 32 px` application LOGO (`r = 8 px` on all four corners) rendered from each program's real official logo resource (`assets/logo.png` rasterized from `site/assets/*_mark.svg` in Forge/Prompt/Horizon, `dock_sprites` in XUOS Desktop, `./assets/brand/xu-classic.svg` in Web) — never a placeholder monogram or generic icon — with optional bottom-right `7 x 7 px` `#2563eb` pin dot badge
- Unified `32 x 32 px` 4-color shaded rounded-square button group (`15 x 15 px` quadrants with a `2 px` center gap, expanding to `16 x 16 px` inward on hover/focus around a permanent truly transparent `6 x 6 px` circular center cutout, `r = 8 px` on all four outer corners; subtle vertical tonal sheen, zero layout shift, no outer tray box)
- Modal / dialog sub-window variant: single symmetric top-left `22 x 22 px` rounded-square Close button (`m = (hdr_h - 22) / 2`, `r = 5 px` on all four corners), shaded red with no glyph at rest, shifting color and revealing `x` on hover/focus
- Fixed slot corners: Top-Left Close (mandatory), Top-Right Maximize/Restore (optional), Bottom-Left Minimize (optional), Bottom-Right Pin/Unpin Always-on-Top (optional)
- Constant titlebar left inset (`left_inset = 44 + m`, i.e. `50 px` in a `44 px` bar) reserving clean space beside the `32 x 32 px` rounded-square control block

## State matrix

| State | Must satisfy |
| --- | --- |
| Resting (unpinned) | Displays only the vertically centered `32 x 32 px` app LOGO at `(m, m)`; no duplicate brand icon beside it |
| Resting (pinned) | Displays the app LOGO with a crisp `#2563eb` dot badge at the bottom-right corner |
| Revealed / resting group | Swaps the LOGO in place with a `32 x 32 px` 4-color shaded rounded-square group (`15 x 15 px` quadrants with `2 px` center gap, or `30 x 30 px` cells with `4 px` gap in the 2x loupe), subtle vertical tonal sheen, and NO symbols on unhovered buttons |
| Single button hover / focus | ONLY the hovered/focused button expands `+1 px` inward toward the center (`15 x 15` -> `16 x 16 px` native / `30 x 30` -> `32 x 32 px` loupe for `n = 3, 4`; `15 x 32` -> `16 x 32 px` / `30 x 64` -> `32 x 64 px` for `n = 2`), shifts to `--xu-win-*-hover`, and reveals its glyph |
| Maximized / restore toggle | Clicking Maximize toggles between full workspace/visibleFrame and the exact saved pre-maximize frame; the Top-Right glyph switches to overlapping squares (`Restore`) |
| Pin active (revealed) | Bottom-right pushpin region keeps royal blue (`--xu-win-pin-active`) fill, shifting to `--xu-win-pin-active-hover` and revealing the white pushpin glyph on hover/focus |
| Disabled optional button | All `4` corners ALWAYS render in main windows; disabled Max/Min/Pin slots stay muted gray (`--xu-win-idle`) at `15 x 15 px` with no hover expansion, no color shift, no glyph, arrow cursor, and no click action |
| Touch popover (non-hover / teleport tap) | When `touch_id != 0`, hover dwell is `< 120 ms` (teleport click), or `input_mode = touch`, first tap NEVER triggers an action blindly; opens a floating `114 x 114 px` popover (`6 px` padding, `48 x 48 px` shaded quadrants expanding to `50 x 50 px` when active, `6 px` center gap, `11 px` outer corner radius, `12 x 12 px` transparent circular center cutout) with always-visible glyphs on every enabled slot |
| Modal Close (touch mode) | Keeps compact `22 x 22 px` (`r = 5 px`) visual, expands invisible hit slop to `44 x 44 px` centered on the button, and renders `x` visibly at rest when `input_mode = touch` |

## Touch & Non-Hover Interaction

- **Mouse dwell guard (`120 ms`)**: Precise mouse pointers hover the `32 x 32 px` corner to reveal the in-place 4-color grid. Dwelling `>= 120 ms` (or explicitly setting `input_mode = mouse`) activates on a single click with zero change to existing desktop ergonomics.
- **Anti-teleport protection**: Touch screens, trackpad taps, and remote desktops often emit `Move(x, y)` + `Down(x, y)` in the same frame without hover preview (`touch_id != 0` or dwell `< 120 ms`). Such taps open the floating `114 x 114 px` touch popover anchored at `(ox, oy)` instead of risking an accidental Close.
- **Two ways to complete**: A simple tap (`< 12 px` movement) keeps the popover open for a second tap (tapping outside, pressing `Escape`, or losing focus dismisses it). Press-drag-release (`>= 12 px` slide onto a `48 x 48 px` tile and release) completes the action in one gesture.
- **Touch hit slop**: In touch mode or on touch input, the resting `32 x 32 px` LOGO expands its invisible hit area to the window corner edge (`[0, ox + 38) x [0, oy + 38)`, ~`44 x 44 px`).
- **Unified config**: Configured globally in `assets/system.xun` via `input_mode = "auto" | "mouse" | "touch"` (default `"auto"`).

## Keyboard behavior

| Shortcut | Action |
| --- | --- |
| Tab / Shift+Tab | Moves focus into the window control cluster and highlights the focused button |
| Enter / Space | Activates the focused Close, Maximize/Restore, Minimize, or Pin button |
| Escape | Leaves expanded preview or restores resting focus inside the showcase demo |
| Platform pin shortcut | Toggles Always-on-Top directly (e.g. Cmd/Ctrl+Shift+A in Prompt) without requiring a duplicate button |

## Tokens and sizing

Use `--xu-win-margin` (`6px` in a `44px` bar), `--xu-win-logo-size` (`32px`), `--xu-win-zone-size` (`32px`), `--xu-win-modal-size` (`22px`), `--xu-win-modal-radius` (`5px`), `--xu-win-shell-radius` (`8px`), `--xu-win-btn-size` (`15px`), `--xu-win-btn-radius` (`8px`), `--xu-win-btn-gap` (`2px`), `--xu-win-btn-step` (`17px`), `--xu-win-center-dot` (`6px`), and `--xu-win-left-inset` (`50px`). Disabled slot gray is `--xu-win-idle` (`#52525b` dark / `#c4c4cc` light). Semantic rest -> hover roles are `--xu-win-close` (`#c94a44` -> `#ff5f57` dark / `#ed6a63` -> `#e5433b` light, glyph `#4d0000`), `--xu-win-max` (`#1f9e34` -> `#28c840` dark / `#3cc452` -> `#1dab32` light, glyph `#064e18`), `--xu-win-min` (`#cc9320` -> `#febc2e` dark / `#f4be46` -> `#e09b14` light, glyph `#6b4400`), `--xu-win-pin` (`#258fc2` -> `#38bdf8` dark / `#52bff2` -> `#0d92d4` light, glyph `#082f49`), and `--xu-win-pin-active` (`#2563eb` -> `#3b82f6` dark / `#3b82f6` -> `#1d4ed8` light, glyph `#ffffff`).

## Native mapping

`xuui_tokens.win_ctrl_*` metrics and colors paired with `WindowControlPolicy`, `win_ctrl_slots`, `win_ctrl_slot_pos`, and `win_ctrl_hit_btn`. System policy is loaded from XUOS `/tmp/desktop.conf` (`winctrl_min`, `winctrl_max`, `winctrl_pin`, live-configured in XUOS Settings -> Appearance) or hosted `~/.config/xu/window_controls.conf` (`%APPDATA%\xu\window_controls.conf` on Windows), with environment overrides `XU_WIN_CTRL_MIN`, `XU_WIN_CTRL_MAX`, and `XU_WIN_CTRL_PIN`.

## Acceptance

- Idle state shows the application LOGO with zero duplicate logo next to it and displays the `#2563eb` dot badge only when pinned.
- Revealed button group always renders all `4` fixed buttons in a `32 x 32 px` rounded square (`15 x 15 px` quadrants with a `2 px` center gap) without symbols on unhovered buttons; hovering or focusing an enabled button expands it `+1 px` inward to `16 x 16 px` (`1 px` gap to neighbors), shifts its color, and reveals only that button's glyph.
- Disabling Maximize, Minimize, or Pin keeps those slots rendered in muted gray (`--xu-win-idle`) at `15 x 15 px` with no hover expansion, no color shift, no glyph, arrow cursor, and no click action, while preserving `left_inset` (`50 px` in a `44 px` bar). Close is mandatory and always enabled.
- All four fixed corners always stay anchored at TL Close, TR Maximize/Restore, BL Minimize, and BR Pin/Unpin.
- Modals and dialogs use a compact `22 x 22 px` (`r = 5 px`) top-left Close button that rests shaded red without a glyph and shifts color while revealing `x` on hover/focus (and displays `x` at rest with a `44 x 44 px` invisible hit area in `touch` mode).
- First touch or teleport click (`< 120 ms` dwell) on the top-left LOGO never triggers Close blindly; it opens the `114 x 114 px` floating touch popover (`48 x 48 px` tiles, always-visible glyphs, `12 x 12 px` center cutout, press-drag-release supported).
- Maximize toggles deterministically back to the exact pre-maximize size and switches the Top-Right glyph to overlapping-squares Restore.
- Works identically across dark and light themes and respects reduced motion preferences.
