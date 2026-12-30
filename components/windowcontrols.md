# Window controls

Unified top-left window chrome shared across XUOS and all XU desktop applications, modals, dialogs, and overlays. Main windows show a `32 x 32 px` app LOGO vertically centered in the top bar with equal top, bottom, and left margin (`m = (bar_h - 32) / 2`, e.g. `6 px` in a `44 px` bar, `3 px` in a `38 px` bar, `12 px` in a `56 px` bar) and `8 px` radius on all four corners, revealing `1..4` seamlessly joined buttons forming one unified `32 x 32 px` neutral-gray rounded square (fixed equal `16 x 16 px` quadrants, `0 px` gap, no cross split, no outer tray box). Hovering or focusing a button turns only that button to its semantic color while all buttons stay fixed equal size. Modal and dialog windows always show a single symmetric top-left `32 x 32 px` rounded-square Close button (`m = (hdr_h - 32) / 2`, `r = 8 px` on all four corners) — neutral gray at rest, turning red on hover/focus. Never place window Close on the top-right.

## Structure

- Top-left corner trigger zone (`32 x 32 px`, vertically centered with equal left margin `m = (bar_h - 32) / 2`, e.g. `x = 6..37`, `y = 6..37` in a `44 px` bar)
- Resting `32 x 32 px` application LOGO (`r = 8 px` on all four corners) rendered from each program's real official logo resource (`assets/logo.png` rasterized from `site/assets/*_mark.svg` in Forge/Prompt/Horizon, `dock_sprites` in XUOS Desktop, `./assets/brand/xu-classic.svg` in Web) — never a placeholder monogram or generic icon — with optional bottom-right `7 x 7 px` `#2563eb` pin dot badge
- Unified `32 x 32 px` seamlessly joined rounded-square button group (fixed equal `16 x 16 px` quadrants, `0 px` gap, `r = 8 px` on all four outer corners; zero layout shift, no cross split, no circular dots, no outer box)
- Modal / dialog sub-window variant: single symmetric top-left `32 x 32 px` rounded-square Close button (`m = (hdr_h - 32) / 2`, `r = 8 px` on all four corners), neutral gray at rest and red on hover/focus
- Fixed slot corners: Top-Left Close (mandatory), Top-Right Maximize/Restore (optional), Bottom-Left Minimize (optional), Bottom-Right Pin/Unpin Always-on-Top (optional)
- Constant titlebar left inset (`left_inset = 44 + m`, i.e. `50 px` in a `44 px` bar) reserving clean space beside the `32 x 32 px` rounded-square control block

## State matrix

| State | Must satisfy |
| --- | --- |
| Resting (unpinned) | Displays only the vertically centered `32 x 32 px` app LOGO at `(m, m)`; no duplicate brand icon beside it |
| Resting (pinned) | Displays the app LOGO with a crisp `#2563eb` dot badge at the bottom-right corner |
| Revealed / resting group | Swaps the LOGO in place with one seamlessly joined neutral-gray `32 x 32 px` corner block (`--xu-win-idle`, `0 px` gap, equal `16 x 16 px` quadrants or `32 x 32 px` 2x loupe cells) |
| Single button hover / focus | ONLY the hovered/focused button turns into its semantic color while all buttons stay fixed equal size (`16 x 16 px` native / `32 x 32 px` loupe for `n = 3, 4`; `16 x 32 px` / `32 x 64 px` for `n = 2`; `32 x 32 px` / `64 x 64 px` for `n = 1`) |
| Maximized / restore toggle | Clicking Maximize toggles between full workspace/visibleFrame and the exact saved pre-maximize frame; the Top-Right glyph switches to overlapping squares (`Restore`) |
| Pin active (revealed) | Bottom-right pushpin region keeps `#2563eb` / `#1d4ed8` fill with a white pushpin glyph |
| Optional omitted (`n = 1..3`) | Disabled buttons are not constructed (no draw, no hitbox, no pointer cursor); `n = 1` fills the full `32 x 32 px` corner block, `n = 2` joins two equal `16 x 32 px` vertical halves, `n = 3` joins TL/TR/BL `16 x 16 px` quadrants leaving BR empty |

## Keyboard behavior

| Shortcut | Action |
| --- | --- |
| Tab / Shift+Tab | Moves focus into the window control cluster and highlights the focused button |
| Enter / Space | Activates the focused Close, Maximize/Restore, Minimize, or Pin button |
| Escape | Leaves expanded preview or restores resting focus inside the showcase demo |
| Platform pin shortcut | Toggles Always-on-Top directly (e.g. Cmd/Ctrl+Shift+A in Prompt) without requiring a duplicate button |

## Tokens and sizing

Use `--xu-win-margin` (`6px` in a `44px` bar), `--xu-win-logo-size` (`32px`), `--xu-win-zone-size` (`32px`), `--xu-win-modal-size` (`32px`), `--xu-win-shell-radius` (`8px`), `--xu-win-btn-size` (`16px`), `--xu-win-btn-radius` (`8px`), `--xu-win-btn-gap` (`0px`), `--xu-win-btn-step` (`16px`), and `--xu-win-left-inset` (`50px`). Resting gray tokens are `--xu-win-idle` (`#71717a` dark / `#a1a1aa` light) and `--xu-win-idle-glyph`. Hover/active semantic roles are `--xu-win-close` (`#ff5f57` / `#e0443e`, glyph `#4d0000`), `--xu-win-max` (`#28c840` / `#1aab29`, glyph `#064e18`), `--xu-win-min` (`#febc2e` / `#d89e24`, glyph `#6b4400`), `--xu-win-pin` (`#38bdf8` / `#0284c7`, glyph `#082f49`), and `--xu-win-pin-active` (`#2563eb` / `#1d4ed8`, glyph `#ffffff`).

## Native mapping

`xuui_tokens.win_ctrl_*` metrics and colors paired with `WindowControlPolicy`, `win_ctrl_slots`, `win_ctrl_slot_pos`, and `win_ctrl_hit_btn`. System policy is loaded from XUOS `/tmp/desktop.conf` (`winctrl_min`, `winctrl_max`, `winctrl_pin`, live-configured in XUOS Settings -> Appearance) or hosted `~/.config/xu/window_controls.conf` (`%APPDATA%\xu\window_controls.conf` on Windows), with environment overrides `XU_WIN_CTRL_MIN`, `XU_WIN_CTRL_MAX`, and `XU_WIN_CTRL_PIN`.

## Acceptance

- Idle state shows the application LOGO with zero duplicate logo next to it and displays the `#2563eb` dot badge only when pinned.
- Revealed button group defaults to one seamless neutral-gray rounded square (`0 px` gap, no cross split); hovering or focusing a button colors only that button while all buttons remain fixed equal size.
- Disabling Maximize, Minimize, or Pin removes those controls completely (no render, no hit target, no cursor change) and preserves the `left_inset` (`50 px` in a `44 px` bar).
- Geometry covers `n = 1` (single `32 x 32` rounded square), `n = 2` (two joined `16 x 32` vertical halves), `n = 3` (TL/TR/BL `16 x 16` joined quadrants with BR empty), and `n = 4` (full seamless `32 x 32` rounded square).
- Maximize toggles deterministically back to the exact pre-maximize size and switches the Top-Right glyph to overlapping-squares Restore.
- Works identically across dark and light themes and respects reduced motion preferences.
