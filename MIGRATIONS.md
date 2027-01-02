# Resource adoption and migrations

[English](MIGRATIONS.md) · [简体中文](MIGRATIONS.zh-CN.md)

## 0.2.1 → 0.2.2

Documentation-only alignment release; no breaking changes to token names, CSS classes, icon identifiers, or mount APIs. Adopt the unified `46 px` desktop app chrome header geometry (`(7, 7)` control placement), touch popover with `120 ms` dwell guard, modal close slop, and unified two-column About dialog pattern when aligning desktop apps.

## 0.2.0 → 0.2.1

Update `tokens.css`, `components.css`, `interactions.js`, `site.css` and `xu/xuui_tokens/mod.xu` together. Base window-control tokens now specify `win-modal-size: 22px`, `win-modal-radius: 5px`, `win-btn-size: 15px`, `win-btn-gap: 2px`, `win-btn-step: 17px`, and `win-center-dot: 6px`. Dual-theme color tokens provide distinct rest→hover shifts (`win-close`, `win-max`, `win-min`, `win-pin`, `win-pin-active` and their `-hover` / `-glyph` pairs) plus muted disabled gray (`win-idle`). Containers hosting the `32×32 px` window control square must preserve the `6×6 px` transparent center circular cutout (via CSS `mask-image: radial-gradient(...)` on Web or pre-draw background save/restore in native renderers) so no tile—including expanded `16×16 px` hover tiles—covers the center dot.

## 0.1.1 → 0.2.0

Update `tokens.css`, `components.css`, `interactions.js`, `site.css` and `xu/xuui_tokens/mod.xu` together. All existing token names, CSS classes, icon identifiers and mount functions remain backward compatible. New base tokens define the unified top-left `32×32 px` window control square and modal header clearance: `win-margin`, `win-logo-size`, `win-zone-size`, `win-modal-size`, `win-shell-radius`, `win-btn-size`, `win-btn-radius`, `win-btn-gap`, `win-btn-step` and `win-left-inset`; new dual-theme tokens define `win-close`, `win-max`, `win-min`, `win-pin`, `win-pin-active`, `win-idle` and their hover/glyph states. Modal headers adopting `Dialog` should move their Close button to the top-left `32×32 px` slot and apply `padding-left: var(--xu-win-left-inset)` on header rows so titles never collide with the Close control.

## 0.1.1-dev.5 → 0.1.1

Update `tokens.css`, `components.css`, `syntax.js` and `xu/xuui_tokens/mod.xu` together. New solid brand tokens are `brand-solid`, `brand-solid-hover`, `brand-solid-pressed` and `on-brand-solid` (`#ffffff`); existing `brand` and `on-brand` tokens stay intact for backward compatibility. Focus rings on solid primary buttons, checked switches, checkboxes and count badges now use `var(--xu-on-brand-solid)`. Builds now emit the zero-dependency syntax highlighter at `assets/syntax.js` and `assets/en/syntax.js`. `xu/xuui_tokens/mod.xu` exports `brand_solid`, `brand_solid_hover`, `brand_solid_pressed` and `on_brand_solid`, mapping default `accent` and `selection` to solid cinnabar (verified on XU `0.20.6`).

## 0.1.1-dev.4 → 0.1.1-dev.5

Update `tokens.css`, `components.css`, `interactions.js` and `xu/xuui_tokens/mod.xu` together. `--xu-focus` now aligns with Cinnabar (`#ff5274` dark / `#be123c` light) using a flush 2 px boundary (`outline-offset: -2px`). New tokens are `radius-xl`, `shadow-sm`, `shadow-md`, `shadow-lg`, `shadow-color` and `surface-tint`. `interactions.js` additionally exports `mountRichText` and `mountWorkspace`. `xu/xuui_tokens/mod.xu` adds `styles(dark)`, `dark_styles()`, `light_styles()` and `shadow_color(dark)` for XU SDK 0.14.3+ while retaining `editor_styles(dark)` and `chart_appearance(dark)` (`chart.ChartAppearance`).

## 0.1.1-dev.3 → 0.1.1-dev.4

New motion resources are assets/motion.js and assets/motion.css. Update tokens.css and the behavior files together: interactions.js now imports its sibling motion.js, including the English edition under assets/en/. Existing mount function names and DOM contracts remain unchanged. The new tokens are duration-enter and motion-distance; existing timing values stay the same. No external runtime package is required.

Transient receipts keep the original accessible button name. Use a separate live status for the outcome and clear receipts when a new edit makes the result stale. Motion follows the system preference and never delays the semantic state, focus or action. Demo project creation now stays in the patterns page, adds local draft rows and resets on refresh.

## 0.1.1-dev.2 → 0.1.1-dev.3

Existing token names, CSS classes, icon identifiers and hash routes are preserved. English documents use `.md`; Chinese documents use `.zh-CN.md`. Update direct Markdown links if they need to stay Chinese. Online downloads automatically use the selected language. Resource archives contain both editions.

Use `?lang=en` or `?lang=zh-CN` before the hash route for explicit language links. The header switch remembers the preference where browser storage permits it. Switching reloads the page, preserving the route and theme; save any form drafts first.

Standalone controllers with English feedback are available at `assets/en/interactions.js`. The existing `assets/interactions.js` retains Chinese feedback. DOM contracts and exported function names are unchanged. Individually exported SVG titles now contain both names; geometry and identifiers are unchanged.

## 0.1.1-dev.1 → 0.1.1-dev.2

Add `icon-sm/md/lg/xl`, `brand-pressed` and `control-pressed` tokens without removing existing names. Button icons inherit the label color and use 16/20/24 px for sm/md/lg. Empty-state illustration styling applies only to the direct illustration. Border-box control heights are 32/40/48 px, including when component CSS is used alone. Update `tokens.css` and `components.css` together.

Wrap native selects with `xu-select-wrap` and a decorative chevron-down SVG for consistent heights, padding and arrows. Native interactions are retained. See `standards/07-forms.md`. Unwrapped selects keep the system appearance.

## 0.1.0 → 0.1.1-dev.1

Existing token names, CSS classes and the original 48 icon names are preserved. Additional icons are optional. New behavior contracts do not automatically replace product controls.

1. Download the versioned `downloads/xu-ui-resources-*.tar.gz` and `SHA256SUMS` from the same build.
2. Run `shasum -a 256 -c SHA256SUMS` (or `sha256sum -c SHA256SUMS` on Linux), then extract into a separate directory.
3. Retain `MANIFEST.json`: it records the resource version, source revision, dirty-tree status and per-file hashes. Offline resources include the repository `LICENSE` file.
4. Update token and component CSS together, optionally replace the sprite or individual SVGs, and check both themes, application states and keyboard behavior.

Pin the complete prerelease version and checksum; a prerelease is not a stable compatibility promise. Roll back the entire previous resource set rather than mixing token and style versions.

## Native XU Editor

Copy `xu/xuui_tokens/` into the application module and import it as `tokens #xuui_tokens`. Use `tokens.editor_styles(dark)` and draw with `paint_styled`; use `tokens.canvas(dark)` for the canvas. Theme changes update Styles and background and request repainting.

The adapter targets SDK 0.10.11 and maps Editor colors, border, focus, selection, 16 px text and 8 px radius. Other widgets retain SDK defaults. A simplified Theme is not exported: the older Editor.paint reuses the normal text foreground in selections, so it cannot independently guarantee contrast on the brand selection background. Use the complete Styles mapping.

Custom-drawn native controls require their own accessibility-tree and screen-reader acceptance. CSS and tokens cannot supply missing SDK semantics. Actual device verification covers macOS arm64. Windows, Linux and native screen-reader support remain unverified.

## Web behavior modules

`assets/interactions.js` exports `mountMenu`, `mountTabs`, `mountPagedTable`, `mountTree`, `mountSplitter`, `mountChart`, `mountPhone`, `mountSwitch`, `mountRadio`, `mountSlider`, `mountProgress`, `mountBadge` and `mountDialog`; the English edition is `assets/en/interactions.js`. Each returns a cleanup function: call it on unmount to avoid duplicate listeners. See `src/component-pages.js` and the component contracts for required data/ARIA structure. Replace local demo records and handle real product states before production adoption.

For mobile and widget adoption, follow `standards/14-phone.md` and `components/phone.md`. `xu/xuui_tokens/mod.xu` additionally exports full semantic theme colors (`border`, `brand_hover`, `brand_pressed`, `brand_soft`, `control_pressed`, `success`, `success_soft`, `warning`, `warning_soft`, `info`, `info_soft`, `overlay`) and mobile baseline dimensions (`phone_ios_target`, `phone_touch_target`, `phone_touch_gap`, `phone_gutter`, `phone_bar_height`, `phone_nav_height`, `phone_rail_width`, `phone_sheet_radius`, `phone_input_height`, `phone_refresh_threshold`, `phone_switch_width`, `phone_switch_height`, `phone_slider_thumb`, `phone_progress_height`, `phone_dialog_radius`); device safe areas, IME resizing, pull-to-refresh physics and haptics remain host runtime responsibilities.
