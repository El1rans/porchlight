# 41 - Other languages, starting with Hebrew (branch `feat/localisation`)

> **Draft v1.** Statements marked **[Guess]** are assumptions that have not been checked on a real
> PC or with the owner yet. "Open questions" at the end lists the decisions that need an answer
> before building starts.

Porchlight is only in English, and the person in front of the PC is often a parent who reads
another language more easily. This milestone moves every piece of interface text into resource
files and adds Hebrew as the first translation, including a right-to-left layout.

## Goals

- **One place for text.** Every user-visible string in the WPF app, the Core logic that produces
  user text (alerts, update outcomes, verdicts, the check-up report) and the web console comes from
  a resource file. English stays the neutral (fallback) language.
- **Hebrew.** A full Hebrew translation, with the window laid out right to left: nav rail on the
  right, text right-aligned, directional icons mirrored.
- **A language setting.** Settings > General gets a "Language" card: **Match Windows** (default),
  **English**, **עברית**. Stored as `Appearance.Language` in `settings.json`; a file without it
  loads as Match Windows. Match Windows picks Hebrew when the Windows display language is Hebrew
  (`he` / `iw`, any region) and English otherwise.
- **Numbers and dates follow Windows.** Display formatting uses the Windows regional format
  (`CurrentCulture`); the language setting changes only the text (`CurrentUICulture`).
- **Adding the next language is a translation job, not a code job:** a new `Strings.<lang>.resx`
  per assembly, one row in the language list and, for another right-to-left language, nothing more.
- Every page stays usable at 900x600 in Hebrew at Normal and Extra large text size.

## Non-goals

- Translating what Windows or other tools say: winget output, service and printer names, driver
  names, app names and descriptions, Windows error text and the AnyDesk window. They are shown as
  received.
- Translating logs. `%APPDATA%\Porchlight\logs` stays English so support can read it.
- Translating `README`, `CHANGELOG`, release notes and the specs.
- Switching language live without a restart (see "Applying a change").
- A per-user Hebrew gender form. The Hebrew text uses neutral wording (see "Writing Hebrew").
- Languages other than Hebrew in this milestone.

## Design

### 1. Resource files

- **Format: `.resx`**, one `Strings.resx` (English, neutral) and one `Strings.he.resx` per
  assembly that produces user text:
  - `src/Porchlight.App/Resources/Strings.resx` - XAML and view models.
  - `src/Porchlight.Core/Resources/Strings.resx` - Core text that reaches the user (alerts,
    `WingetExitCodes.DescribeOutcome` messages, safety/backup verdicts, check-up report, tray
    tooltip, setup texts).
  - The web console strings are a separate file, see section 6.
- **Accessor class.** `PublicResXFileCodeGenerator` generates a strongly typed `Strings` class, so
  a missing key is a compile error and XAML uses `{x:Static res:Strings.Updates_PageTitle}`.
  **[Guess]** The generator still works in the SDK-style project with `EnforceCodeStyleInBuild`
  and `TreatWarningsAsErrors`; if the generated file trips analyzers it is excluded from analysis
  with a `.editorconfig` section for `*.Designer.cs`.
- **Key names:** `<Feature>_<Element>[_<Variant>]`, Pascal case, for example
  `Updates_UpdateAllButton`, `Printers_ClearQueue_Done`, `Alerts_LowDisk_Title`. Keys are grouped by
  feature so parallel feature work rarely touches the same block.
- **Placeholders** use composite format (`{0}`, `{1}`), never string concatenation, so a translator
  can move the value inside the sentence. Each key with placeholders has a `<comment>` saying what
  each one is ("{0} = app name, {1} = version").
- **Plurals.** English has one/other; Hebrew has one/two/other for some nouns. A small helper
  `PluralText.Pick(count, one, other, two = null)` in Core chooses the key; strings never use
  "app(s)". The `two` form is optional and falls back to `other`.
- **What is not moved:** log messages, exception messages that are only logged, settings keys,
  file names, URLs, winget IDs, registry paths and anything sent to another program.

### 2. Moving the existing text (extraction)

Rough size from `main` on 2026-11-29: about 490 literal `Text`/`Content`/`Header`/`ToolTip`/
`Title`/`AutomationProperties.Name` attributes across 33 XAML files, 18 `StringFormat` texts,
about 1,650 capitalised string literals in C# (Core and App) and 377 interpolated strings.
**[Guess]** Roughly half of the C# literals are log or exception text that stays English; the
real user-text count is closer to 800.

- The extraction is done **feature by feature, one commit per feature folder**, English only, with
  no visible change. Each commit builds and passes the tests, so the work can be reviewed and paused
  safely.
- Interpolated user text (`$"Updated {name} to {version}"`) becomes
  `string.Format(CultureInfo.CurrentCulture, Strings.Updates_Updated, name, version)`.
- `AutomationProperties.Name` strings are moved too, so Narrator reads Hebrew.
- Demo fakes (`Demo/` folders) keep English sample data such as app names; only their labels move.

### 3. Culture at startup

- `ILanguageService` / `LanguageService` in `Porchlight.App.Shell`, same pattern as `IThemeService`
  and `ITextScaleService`. `Resolve(AppLanguage setting, CultureInfo windowsUiCulture)` is a pure
  function in Core (`Porchlight.Core.Settings.LanguageResolver`) that returns `en` or `he`.
- `App.OnStartup` applies the language **first, before the theme and before any window or
  view model exists**: sets `CultureInfo.DefaultThreadCurrentUICulture` and
  `Thread.CurrentThread.CurrentUICulture`, and `Strings.Culture` in both assemblies.
- `CurrentCulture` is left as Windows set it. **Rule for all code from now on:**
  `InvariantCulture` for data we parse or store (winget output, JSON, logs, the web console API);
  `CurrentCulture` for text the user sees. The extraction pass reviews the 146 existing
  `InvariantCulture` uses and switches the display ones (for example `SensorFormatter`,
  `DiskInsightsTextFormatter`, update history dates).
- WPF bindings format with the element's `Language`, not `CurrentCulture`, so `LanguageService`
  overrides `FrameworkElement.LanguageProperty` metadata once at startup with the current culture's
  `XmlLanguage`. **[Guess]** This is needed for `StringFormat` bindings to pick up Hebrew; to be
  checked on a real PC.

### 4. Applying a change

- Changing the language shows "Porchlight will switch language after it restarts" with a
  **Restart now** button (reusing the restart path `IAppLifetime` already has for "Restart as
  administrator", without elevation). Choosing **Later** keeps the current language until the next
  start.
- **Why restart and not live switching:** `{x:Static}` is evaluated once. Live switching would need
  a binding-based markup extension on every one of ~490 attributes, view models re-raising every
  text property, and a full re-layout to flip `FlowDirection`. Language is chosen once per PC, so
  the restart is the simpler and safer trade.

### 5. Right-to-left layout in WPF

- **Where it is set.** `LanguageService` sets `FlowDirection.RightToLeft` on `MainWindow`,
  `SetupWindow` and `HelperNameDialog` (the only three windows) when the UI culture is right to
  left (`CultureInfo.TextInfo.IsRightToLeft`). `FlowDirection` inherits, so every page, card and
  control below follows.
- **What WPF mirrors for free:** grid column order, `StackPanel` order, `HorizontalAlignment`,
  `Margin`/`Padding` left and right (about 625 asymmetric margins need no change), scroll bars,
  `TextAlignment` (Left means "start"), and Fluent control templates (check boxes, toggles,
  sliders, combo boxes). The nav rail moves to the right of the window and the tab strip starts at
  the right.
- **What must stay left to right** - each gets `FlowDirection="LeftToRight"` on the element:
  - Values that are not words: paths, URLs, IP and MAC addresses, the AnyDesk address on Get help,
    winget IDs, version numbers, the web console access key and link, and the `Consolas` log views
    (`ComponentCard`, Updates details, Web console).
  - Graphs with a time or value axis: `Sparkline`, the fan curve editor and the lighting colour
    wheel. **[Guess]** Time running left to right is what Hebrew readers expect for a chart (as in
    most Hebrew software); to be confirmed with the owner.
  - Any `Image` that is a photo or logo (WPF mirrors `Image` content under right to left).
- **Icon glyphs are not mirrored by WPF.** Segoe Fluent Icons draws a glyph the same way in either
  direction, so directional glyphs are swapped through resources: `Glyph_ChevronForward`
  (E76C right / E76B left), `Glyph_Back`, `Glyph_Forward` and any arrow. Non-directional icons
  (warning E7BA, check E73E, shield E83D and so on) stay as they are. From a scan of `main`, the
  only directional glyph in XAML is the chevron in `CleanupView.xaml` (E76C). **[Guess]** Glyphs
  set from C# (for example on Recent changes) need the same review, and "undo" should mirror too.
- **Mixed-direction text.** English app names, numbers with units ("103.2 Mbps") and paths inside a
  Hebrew sentence can be reordered by the Unicode bidi algorithm. Each placeholder that holds a
  name, number or path is wrapped with first-strong isolates (U+2068 ... U+2069) by a helper
  `BidiText.Isolate(value)` in Core, applied in the format helper rather than in the resource text.
  **[Guess]** WPF's text engine honours the isolate characters; if not, Left-to-right embedding
  (U+202A ... U+202C) is the fallback.
- **Fonts.** **[Guess]** The Fluent theme's `Segoe UI Variable` has no Hebrew glyphs and WPF falls
  back to `Segoe UI`, which does. If the fallback looks uneven, the Hebrew build sets the app's
  `FontFamily` to `Segoe UI` in `Styles.xaml` through a resource the language service swaps.
- **Tray.** The tray menu is a Win32 menu (`TrayNative`): in right to left it is created with
  `MFT_RIGHTORDER | MFT_RIGHTJUSTIFY` and shown with `TPM_RIGHTALIGN | TPM_LAYOUTRTL`. Balloon text
  is plain text; Windows lays it out by its own reading order. The 63/255 character limits in
  `TrayIcon` apply to Hebrew too, so Hebrew alert texts are checked against them in tests.
- **Text length.** Hebrew is usually shorter than English, so truncation is less of a risk than in
  German; the fixed-width items from spec 37 "Known limits" are rechecked anyway.

### 6. Web console and check-up report

- **Web console.** The page gets `lang` and `dir` from the PC's language: the server injects them
  into `index.html`, and a new public static file `/strings.<lang>.json` (embedded in Core next to
  `app.js`) replaces the 12 English literals in `app.js`. The page uses CSS logical properties
  (`margin-inline-start` and so on) so one stylesheet works both ways. Still read-only: no new
  route takes input. **[Guess]** The phone viewer and the PC user speak the same language; if not,
  the page could follow the phone browser's `Accept-Language` instead (open question 4).
- **Check-up report.** `CheckupHtmlRenderer` writes `<html lang="he" dir="rtl">` and takes its
  headings from Core resources; `CheckupTextRenderer` uses the same strings. Values gathered from
  Windows stay as they are.

### 7. Installer

- Add `Name: "hebrew"; MessagesFile: "compiler:Languages\Hebrew.isl"` to `[Languages]` in
  `installer/Porchlight.iss` and translate the few custom messages. Inno Setup then shows its
  language picker. **[Guess]** `Hebrew.isl` ships with Inno Setup 6 on the CI runner; check before
  relying on it.
- The installer does not write the app's language setting. The app's Match Windows default does
  the right thing on a Hebrew Windows without coupling the two.

### 8. Writing Hebrew

- Plain, short and friendly, same as the English rule in spec 00.
- Hebrew imperatives are gendered. To address anyone, buttons use the infinitive or a noun
  ("לעדכן הכול", "הפעלה מחדש") and instructions use "יש ל..." or the plural form. **[Guess]** This
  matches how Windows 11 in Hebrew words its buttons.
- A short glossary in `docs/localisation/glossary-he.md` fixes the terms used across pages
  (update, startup apps, restore point, check-up, web console), so the same English word is always
  the same Hebrew word.
- **Who translates:** **[Guess]** Claude drafts the Hebrew file from the glossary, and the owner
  reviews it on a real PC before release. Open question 1.

### Pieces

- Core: `Settings/AppLanguage` (enum: `System`, `English`, `Hebrew`), `Settings/LanguageResolver`,
  `AppearanceSettings.Language` (default `System`), `Localisation/PluralText`,
  `Localisation/BidiText`, `Resources/Strings.resx` + `Strings.he.resx`.
- App: `Shell/ILanguageService` + `LanguageService`, `Resources/Strings.resx` + `Strings.he.resx`,
  `Features/Settings/LanguageViewModel` + `LanguageCard` (own card on General, resolved from the
  container like `TextSizeCard`), glyph resources in `Themes/Styles.xaml`.
- Web console: `Assets/strings.en.json`, `Assets/strings.he.json`.
- Installer: Hebrew language entry.
- Satellite assemblies (`he/Porchlight.App.resources.dll`) are bundled by single-file publish.
  **[Guess]** Confirm with the release build that the published `Porchlight.exe` alone shows
  Hebrew, with no `he\` folder next to it.

### Delivery in steps

1. **41a - Infrastructure and extraction.** Resource files, accessor classes, `LanguageService`,
   setting and card (English only in the list), and all text moved, feature by feature. No visible
   change for English users. Lands as its own PR.
2. **41b - Right-to-left.** `FlowDirection`, the left-to-right exceptions, glyph swaps, bidi
   isolates, tray menu and web console direction, tested with the pseudo-languages below.
3. **41c - Hebrew.** Glossary, `Strings.he.resx` in both assemblies, web console strings,
   installer, Hebrew added to the language list. Owner review on a real PC before release.

## Tests

- **Resource parity (`LocalisationResourceTests`, App and Core):** every key in `Strings.resx` is
  in `Strings.he.resx` and the reverse; no value is empty; each pair has the same placeholder
  indices (`{0}`, `{1}`); every format string formats without throwing.
- **No hard-coded XAML text (`XamlTextTests`):** scans every `.xaml` under `src/Porchlight.App`
  and fails on a literal `Text`, `Content`, `Header`, `ToolTip`, `Title`, `PlaceholderText` or
  `AutomationProperties.Name` that is not a binding, `{x:Static}` or glyph. A short allow-list
  covers symbols such as "%" and "•".
- **Web console parity:** `strings.en.json` and `strings.he.json` have the same keys, and every key
  `app.js` uses exists (found with a simple regex over `t('...')` calls).
- **`LanguageResolverTests`:** Match Windows + `he-IL` gives Hebrew; + `iw` gives Hebrew; + `en-US`
  or `fr-FR` gives English; explicit English on a Hebrew Windows gives English.
- **`SettingsStoreTests`:** a file without `Language` loads as `System`; the value round-trips by
  name.
- **`LanguageServiceTests`:** Hebrew sets `RightToLeft` on a test window and the UI culture;
  English sets `LeftToRight`. Glyph resources hold the mirrored code points in Hebrew.
- **`PluralTextTests`, `BidiTextTests`:** one/two/other selection, fallback to other; isolates
  wrap a value once and leave empty strings alone.
- **Tray limits:** every Hebrew alert title and body formats within 63/255 characters with a long
  sample app name.
- **`LanguageViewModelTests`:** saved value selected on open without writing; choosing persists via
  `Update` and offers a restart.
- **Pseudo-languages (DEBUG builds only, not shown in Release):**
  - *Pseudo* - each string wrapped in `[!! ... !!]` and 30% longer, to spot text that was missed or
    truncated.
  - *Pseudo right to left* - the English strings with the window in right to left, to check layout
    before the Hebrew file exists.
- `AppCompositionTests` (existing) validates the container with the new registrations.
- **Manual pass on a real PC, in Hebrew, at 900x600 and at Extra large:** every page and tab,
  Setup, the helper-name dialog, the tray menu and a tray alert, a check-up report saved as HTML,
  the web console on a phone, the installer. Look for clipped text, wrong icon direction, English
  that was missed, and numbers or app names in the wrong place inside a sentence.

## Acceptance criteria

- [ ] Settings > General shows "Language" with Match Windows / English / עברית; the choice
      survives a restart, and changing it offers a restart.
- [ ] On a Hebrew Windows with the default setting, Porchlight opens in Hebrew.
- [ ] In Hebrew every page, dialog, tray menu, alert, check-up report and the web console show
      Hebrew text; only text that comes from Windows or other programs stays as received.
- [ ] In Hebrew the window is right to left: nav rail on the right, text right-aligned, directional
      icons mirrored; addresses, IDs, versions, logs and charts stay left to right.
- [ ] Numbers and dates follow the Windows regional format in both languages.
- [ ] Narrator reads Hebrew names for buttons and cards.
- [ ] Every page is usable at 900x600 in Hebrew at Normal and Extra large text size.
- [ ] The installer offers Hebrew.
- [ ] English users see no change after 41a.
- [ ] Build has no warnings; tests pass, including the parity and no-hard-coded-text tests.

## Open questions

1. **Who checks the Hebrew?** Claude can draft it; does the owner (or a family member) review the
   whole file, or only the glossary and a screenshot pass?
2. **Gender wording.** Neutral infinitive/plural forms (proposed), or a fixed form addressed to the
   parent?
3. **Charts in right to left.** Keep time running left to right (proposed), or mirror charts too?
4. **Web console language.** Follow the PC's language (proposed) or the phone browser's language?
5. **Restart to switch** (proposed) - acceptable, or is live switching worth the extra work?
6. **Order of delivery.** Ship 41a on its own first (proposed), or hold everything for one release?
