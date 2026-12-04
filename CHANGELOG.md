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
