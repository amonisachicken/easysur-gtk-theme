# Changelog

## v1.1.0 — 2026-12-04

First public release.

### Added

- EasySur Light titlebar: macOS 10.1x-style vertical gray gradient
  (`#f4f4f4 → #e6e6e6 → #d9d9d9`), darker title text and a visible bottom lip.
- Matching, subtler Dark titlebar gradient (`#414141 → #373737 → #2e2e2e`).
- Softer backdrop titlebar gradient for both variants.
- Global GTK 4 `windowcontrols` styling so custom titlebars used by Pantheon
  System Settings and Pantheon Tweaks render close / minimize / maximize.
- Granite `@titlebar_gradient_a/b` and Metacity 3 gradient wired to the same palette.
- Pre-built Light and Dark theme archives attached to the release.

### Changed

- The default installer theme name is now `EasySur`.
- `index.theme` no longer forces an icon or cursor theme that is not shipped.
- Fixed the unescaped `<` in `metacity-theme-3.xml`.

### Credits

Based on [WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme)
by vinceliuice and contributors (MIT).

## v1.2.0 — 2026-12-09

### Added

- MATE support: gradient definitions for the Metacity 1 theme used by Marco,
  in addition to the existing Metacity 3 gradient.
- Cinnamon support: the Muffin window frame uses the same Metacity 3 theme;
  documented GTK and window-border setup.
- MATE/Cinnamon installation commands and a MATE Caja screenshot.
- Metacity 3 attached/dialog backgrounds now use the same gradient.

### Changed

- XFCE/XFWM4 decoration work is explicitly deferred to a separate
  `easysur-xfce-theme` repository.

## v1.2.1 — 2026-12-09

### Added

- Link to the companion
  [EasySur XFCE Theme](https://github.com/amonisachicken/easysur-xfce-theme)
  repository, which ports EasySur to XFCE with gradient XFWM4 decorations,
  XFCE panel contrast fixes and xfce4-terminal color schemes.

### Changed

- The XFCE row in the desktop-support table now points at the companion
  repository instead of describing XFWM4 support as planned.

### Fixed

- Metacity 3: `metacity-theme-3.xml` now draws the titlebar gradient with the
  full titlebar height (`height`) instead of the title text height
  (`title_height`). Marco 1.26+ prefers metacity-theme-3.xml, so the gradient
  previously rendered only across the top ~16 px of the titlebar, leaving the
  lower half flat.
