# Changelog

For the PrimeIcons history up to 7.0.0, see [CHANGELOG_ARCHIVE.md](CHANGELOG_ARCHIVE.md).

## 1.4.0

Nine new arrow, navigation and editing icons, bringing the set to 351. Every existing codepoint, CSS
class and component name is unchanged, so upgrading from 1.3.0 is a version bump with no migration.

### Added

- `arrows-compare` icon (`U+EA57`), two offset arrows pointing towards each other for comparing or
  swapping two items. Available as `oi-arrows-compare`, `pi-arrows-compare` and `OiArrowsCompare`.
  Thanks to @tokainz.
- `arrows-repeat` icon (`U+EA58`), two angular arrows forming a loop for reposting and sharing.
  Available as `oi-arrows-repeat`, `pi-arrows-repeat` and `OiArrowsRepeat`. Thanks to @tokainz.
- `arrows-split` icon (`U+EA59`), one line branching into two arrows. Available as
  `oi-arrows-split`, `pi-arrows-split` and `OiArrowsSplit`. Thanks to @tokainz.
- `arrows-merge` icon (`U+EA5A`), two lines joining into one arrow. Available as
  `oi-arrows-merge`, `pi-arrows-merge` and `OiArrowsMerge`. Thanks to @tokainz.
- `chevrons-up-down` icon (`U+EA5B`), chevrons pointing apart for expanding or opening a select.
  Available as `oi-chevrons-up-down`, `pi-chevrons-up-down` and `OiChevronsUpDown`. Thanks to
  @tokainz.
- `chevrons-down-up` icon (`U+EA5C`), chevrons pointing together for collapsing. Available as
  `oi-chevrons-down-up`, `pi-chevrons-down-up` and `OiChevronsDownUp`. Thanks to @tokainz.
- `arrow-u-turn-left` icon (`U+EA5D`), an arrow turning back to the left, a straight-lined
  alternative to `undo`. Available as `oi-arrow-u-turn-left`, `pi-arrow-u-turn-left` and
  `OiArrowUTurnLeft`. Thanks to @tokainz.
- `arrow-u-turn-right` icon (`U+EA5E`), an arrow turning back to the right, usable as redo.
  Available as `oi-arrow-u-turn-right`, `pi-arrow-u-turn-right` and `OiArrowUTurnRight`. Thanks to
  @tokainz.
- `crop` icon (`U+EA5F`), two overlapping crop corners for cropping images. Available as
  `oi-crop`, `pi-crop` and `OiCrop`. Thanks to @tokainz.
- "Newly added" section in the documentation site's icon catalog, listing every icon added since the
  PrimeIcons fork, newest first.

## 1.3.0

Seven new weather and nature icons, bringing the set to 342. Every existing codepoint, CSS class
and component name is unchanged, so upgrading from 1.2.0 is a version bump with no migration.

### Added

- `cloud-rain` icon (`U+EA50`), a cloud with rain lines for rainy weather. Available as
  `oi-cloud-rain`, `pi-cloud-rain` and `OiCloudRain`. Thanks to @tokainz.
- `cloud-bolt` icon (`U+EA51`), a cloud with a lightning bolt for thunderstorms. Available as
  `oi-cloud-bolt`, `pi-cloud-bolt` and `OiCloudBolt`. Thanks to @tokainz.
- `cloud-snow` icon (`U+EA52`), a cloud with snowflakes for snowfall. Available as
  `oi-cloud-snow`, `pi-cloud-snow` and `OiCloudSnow`. Thanks to @tokainz.
- `waves` icon (`U+EA53`), stacked wavy lines for water, sea and floods. Available as `oi-waves`,
  `pi-waves` and `OiWaves`. Thanks to @tokainz.
- `wind` icon (`U+EA54`), curved air lines for wind and breeze. Available as `oi-wind`, `pi-wind`
  and `OiWind`. Thanks to @tokainz.
- `drop` icon (`U+EA55`), a single water droplet for water, liquids and humidity. Available as
  `oi-drop`, `pi-drop` and `OiDrop`. Thanks to @tokainz.
- `snowflake` icon (`U+EA56`), a six-armed snowflake for snow, winter and cold. Available as
  `oi-snowflake`, `pi-snowflake` and `OiSnowflake`. Thanks to @tokainz.

## 1.2.0

Six new icons, bringing the set to 335. Every existing codepoint, CSS class and component name is
unchanged, so upgrading from 1.1.0 is a version bump with no migration.

### Added

- `music` icon (`U+EA4A`), a music note for songs and audio content. Available as `oi-music`,
  `pi-music` and `OiMusic`. Thanks to @tokainz.
- `microphone-slash` icon (`U+EA4B`), a struck-through microphone for a muted input. Available as
  `oi-microphone-slash`, `pi-microphone-slash` and `OiMicrophoneSlash`. Thanks to @tokainz.
- `shuffle` icon (`U+EA4C`), crossed arrows for random playback order. Available as `oi-shuffle`,
  `pi-shuffle` and `OiShuffle`. Thanks to @tokainz.
- `repeat` icon (`U+EA4D`), a looped arrow for repeating a playlist. Available as `oi-repeat`,
  `pi-repeat` and `OiRepeat`. Thanks to @tokainz.
- `repeat-one` icon (`U+EA4E`), the repeat loop with a "1" for repeating a single track. Available
  as `oi-repeat-one`, `pi-repeat-one` and `OiRepeatOne`. Thanks to @tokainz.
- `repeat-slash` icon (`U+EA4F`), the repeat loop struck through for repeat turned off. Available as
  `oi-repeat-slash`, `pi-repeat-slash` and `OiRepeatSlash`. Thanks to @tokainz.

## 1.1.0

Six new icons, bringing the set to 329. Every existing codepoint, CSS class and component name is
unchanged, so upgrading from 1.0.0 is a version bump with no migration.

### Added

- Documentation site, built with VitePress in `docs/`. It has a searchable catalog with a page for
  every icon, and guides for the webfont, the Vue components, accessibility and migrating from
  PrimeIcons. Run it locally with `pnpm docs:dev`.
- `drag-indicator` icon (`U+EA44`), a 2×3 dot grip for drag handles. Available as `oi-drag-indicator`,
  `pi-drag-indicator` and `OiDragIndicator`. Thanks to @tokainz.
- Sidebar icons to pair with the existing `sidebar`: `sidebar-right` (`U+EA45`), `sidebar-close`
  (`U+EA46`), `sidebar-open` (`U+EA47`), `sidebar-right-close` (`U+EA48`) and `sidebar-right-open`
  (`U+EA49`). Available as `oi-*`, `pi-*` and `OiSidebarRight`, `OiSidebarClose`, `OiSidebarOpen`,
  `OiSidebarRightClose`, `OiSidebarRightOpen`. Thanks to @tokainz.

## 1.0.0

First stable release. The packages are unchanged from `1.0.0-beta.1`; this promotes that build
after the beta period without further edits to the icons.

- `@openvue/openicons` and `@openvue/openicons-vue` both leave prerelease and publish to the
  `latest` tag. Installing either without a tag now resolves to 1.0.0.
- Install instructions drop the `@beta` tag, and the npm badge tracks `latest`.

The set is 323 icons. Every codepoint, CSS class and component name from the betas is unchanged,
so upgrading from `1.0.0-beta.0` or `1.0.0-beta.1` is a version bump with no migration.

## 1.0.0-beta.1

Documentation only; the packages are unchanged from `1.0.0-beta.0`.

- Install instructions and the npm badge point at the `beta` tag. The published
  `1.0.0-beta.0` readme still told readers to install `@alpha`, which resolves to
  `0.0.1-alpha.1` — the build from before the ten new icons.
- The readme lists the icons added in this release with their class and component names.

## 1.0.0-beta.0

The set is now maintained from its own source rather than round-tripped through IcoMoon, and
ships as Vue components alongside the webfont.

### Added

- **10 icons**, bringing the set to 323: `battery`, `bluetooth`, `code-branch`, `keyboard`,
  `laptop`, `layers`, `rss`, `sidebar`, `terminal`, `wifi-slash` (`U+EA3A`-`U+EA43`). Drawn on the
  same 24x24 grid and weight as the rest of the set.
- **`@openvue/openicons-vue`**, tree-shakeable Vue 3 components for every icon, with a `size` prop
  and `fill="currentColor"`. Importing two icons costs 1.3 KB.
- **`docs/index.html`**, a self-contained catalog: keyword search, 15 categories, size, density,
  colour and theme controls, and copyable class, import, inline-SVG and codepoint snippets.
- **`pnpm add-icon`**, which registers an icon into `selection.json` — the step that previously
  required the IcoMoon app. Codepoints are assigned by increment and never reused.
- **`pnpm normalize` / `pnpm check`**, which rewrite `raw-svg/` into one canonical form (24x24
  viewBox, `<path>` only, paint-free so icons inherit `currentColor`) and verify that no
  geometry moved.

### Changed

- `raw-svg/` filenames now match the names already in `selection.json`: `asteriks` to `asterisk`,
  and `sort-{alpha,numeric}-alt-{down,up}` to `sort-{alpha,numeric}-{down,up}-alt`. No CSS class,
  component name or codepoint changed.
- Published files are an allowlist rather than an ignore list. The package contains the fonts,
  stylesheets and `raw-svg/` only.

### Removed

- `demo.html` and `demo-files/`, IcoMoon's generated preview, superseded by `docs/index.html`.
  Neither was ever part of the published package.

No existing icon's codepoint moved.

## 0.0.1-alpha.1

First release of OpenIcons, a community continuation of PrimeIcons 7.0.0 under the
[OpenVi Foundation](https://github.com/openvi-foundation).

Published as `@openvue/openicons`. The unscoped `openicons` name is blocked by npm's
package-name similarity filter; the project itself is still called OpenIcons.

### Breaking changes

- **Renamed the CSS class prefix from `.pi` / `.pi-*` to `.oi` / `.oi-*`.** The stylesheet is
  now `openicons.css` and the font family is `openicons`.
- **Removed the `pi-prime` icon.** It was the PrimeTek logo mark, which the MIT license does
  not cover.

### Migration

Existing markup keeps working — no template changes required:

```diff
- import 'primeicons/primeicons.css';
+ import '@openvue/openicons/primeicons.css';
```

That entry point loads `openicons-compat.css`, which aliases every legacy `.pi-*` class onto
the new font. To move to the new prefix, import `@openvue/openicons/openicons.css` instead and rename
`pi pi-check` to `oi oi-check` throughout.

### Other

- Renamed the font files to `fonts/openicons.*`.
- Renamed the spin keyframes from `fa-spin` to `oi-spin`, a leftover from Font Awesome.
- Removed an IcoMoon account token that had been committed in `selection.json`.
- Rebranded package metadata, license attribution, and embedded font metadata.
