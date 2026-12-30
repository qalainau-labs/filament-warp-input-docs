# Changelog

All notable changes to `qalainau/filament-warp-input` are documented here.

## [Unreleased]

## [1.11.6] - 2026-12-30

### Fixed

- With Warp Clipboard installed, a hidden number that was shown and then copied (a `masked()` field, or the dialog of `MaskedColumn` and `MaskedEntry`) was kept in the clipboard history. It is now left out, and the clipboard picker no longer opens in `masked()` fields. Fields without `masked()` work as before.

## [1.11.5] - 2026-12-29

### Fixed

- In apps with a separate database per tenant and one shared cache, the message that someone else saved the record first (`conflicts()` and `warpEditable()`) could show the name of a person from another tenant. Only the name could be wrong: the save was stopped correctly, and no record values were mixed. The name is now remembered per database and tenant. If the record was saved from another tenant or outside a tenant, or before this update, the message no longer gives a name.

## [1.11.4] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- Form helpers with both `drafts()` and `conflicts()`: restoring a draft after someone else had saved the record, then saving, silently replaced what they had saved, including repeater rows they had added. A draft now remembers the version of the record it was typed into, so the save stops and lets the user choose. Drafts kept by an earlier version don't have it, so saving after restoring one always asks.
- A record select kept showing its last list when it was opened again, so columns such as a price or the free stock could be out of date. It now asks the server each time it is opened.
- `smartPaste()` cut a text of more than 10,000 characters without saying so, so the lines at the end were missing. The text now stays whole, and the user is told how much too long it is.

## [1.11.3] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- When editing a field in place on a View page (`warpEditable()`), what you typed while the value was being saved disappeared when the reply arrived. The field now takes no typing until the save is finished, and is dimmed meanwhile. If the save fails, your value stays in the field.
- On a storage disk with `'throw' => false` (Laravel's default), a signature or stamp whose image could not be saved was stored in the record as if it had been, so the image was missing. The form now ends in an error and the record is not saved.
- A phone number with a very long run of spaces in it took many seconds to check. It is now checked at once.

## [1.11.2] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- Closing a record select right after typing and opening it again left it on “Searching…” with no options. It now runs the search again.

## [1.11.1] - 2026-12-27

### Fixed

- On slower devices, the focus did not move into a list or window that had just opened (record select search, phone country search, text templates, rewrite preview, a full chips field after removing one, form helper dialogs), so what you typed right away was lost. It now does.
- `warp-input:postal-codes` ran out of memory with PHP's usual 128 MB limit for Japan and other large countries. It now reads the file row by row. If an import fails partway, the previous postal code files are kept.

## [1.11.0] - 2026-12-26

### Security

- A signed-in user could get the address of another file on the same storage disk through a signature or stamp field. The fields now show only images they stored themselves in their `directory()`, images the record has in that field outside of repeaters and builders, and images your app allows.
- Signatures and stamps in the rows of a repeater or builder follow the same rule in infolists and tables.
- An SVG signature that would use too much memory when opened is refused.

### Changed

- **If rows of a repeater or builder hold signatures or stamps from another folder, or with names of your own, they are no longer shown until you allow them** with `allowImagePathsUsing()`. A row that is saved without changes keeps its image; when the row changes, saving stops with a message. Images the field stored itself in its current `directory()` work as before. The README shows an example in “Security of signatures and stamps”.
- An existing image that your page or an action puts into a signature or stamp field, for example on a settings page without a record, needs `allowImagePathsUsing()` unless the field stored it itself. Otherwise saving stops with a message. Before, the value was cleared without a message.
- If your own code gives the rows of a repeater or builder keys of its own, use letters, digits, spaces, `-`, `_` and `/` in them. With other keys, saving stops with a validation message; nothing is lost. Keys that Filament makes are not affected.

### Fixed

- Signatures and stamps inside a repeater or builder that is saved to one JSON column are no longer lost, or replaced by the signature of the record itself, when the form is opened and saved.

### Added

- `allowImagePathsUsing(fn (string $path, ?Model $record): bool => …)` on `SignaturePad` and `StampInput` accepts an existing image that your own code puts into the field, for example from an action, from another field or from an older folder. The README has a new section, “Security of signatures and stamps”.
- `allowImagePathsUsing()` on `SignatureEntry`, `StampEntry`, `SignatureColumn` and `StampColumn` shows images with names of your own from the rows of a JSON column.

## [1.10.2] - 2026-12-21

### Fixed

- In a panel with `->spa()`, leaving a page right after it opened no longer fills the browser console with errors such as “currency is not defined”. A money field loads its exchange rate when the page opens, and that answer re-draws the form when calculated fields have changed; an answer that arrives after you have left a page is no longer applied to that page.

## [1.10.1] - 2026-12-13

### Fixed

- `PhoneColumn::make('phone')->searchable()` found a number only when it was typed the way it is stored (+18707854709), so searching for "(870) 785-4709", "870 785 4709" or "090-1234-5678" found nothing. The search now also looks for the digits you typed (without a leading 0), alongside the text as typed. A column given its own `searchable(query: …)` still uses only that.

## [1.10.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- Text fields with a character limit kept their red “too long” outline only until the next redraw: saving another field, running an action or any other update of the form removed it, and it came back only when you typed again. The outline now stays as long as the text is too long.
- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- Pick lists with `optionsLimit(1)` said “Showing the first 1” (“Se muestran los primeros 1”, “Die ersten Ergebnisse … (Anzahl: 1)”). With a limit of 1 they now say that only the first result is shown.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.9.0] - 2026-12-05

### Added

- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.8.0] - 2026-12-03

All the additions below are off by default: a field, column or entry without the new method looks and behaves exactly as before.

### Added

- `MoneyColumn` and `MoneyEntry`: `accounting()` shows negative amounts in brackets (`($1,200.00)`), `compact()` shortens large amounts (`$1.2M`, `￥123.5万` on a Japanese screen, full amount on hover), and `inWords()` writes the amount in words for cheques and receipts (`One thousand two hundred thirty-four dollars and 50/100`, `金壱千弐百参拾四円也`). The helper `Money::inWords()` does the same outside a table.
- `NumberInput`, `MoneyInput` and `DiscountInput`: `acceptsExpressions()` works out a sum typed in the field (`12*3+5` becomes `41` when the person leaves the field; the server works it out again before saving). Only numbers, `+ - * /`, brackets and a leading `=`; no `eval`.
- `NumberInput::baseUnit()` saves the number in one unit whatever unit was chosen (`->unit(['kg', 'g', 'lb'])->baseUnit('g', ['kg' => 1000, 'lb' => 453.592])` saves 5 lb as 2267.96) and shows it in the saved unit again when the record is opened.
- `ScanInput::gs1()` splits a GS1-128 or GS1 DataMatrix code into fields: `->gs1(['01' => 'gtin', '17' => 'expires_on', '10' => 'lot'])` fills the GTIN, the expiry date (`2025-12-31`) and the lot from one scan or a code typed by a handheld scanner. The helper `Gs1::parse()` reads such a code anywhere.
- `EmailInput`, `PhoneInput` and `UrlInput`: `multiple()` takes several values in one field as chips. Pasted lists (`a@x.com, b@y.com`) are split, each value is checked and tidied like the single field, and the field saves an array (cast the attribute to `array`). `multiple(max: 5)` limits the count.

## [1.7.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the script that keeps what people type before a field's JavaScript arrives. Without a nonce the HTML is unchanged.

## [1.6.0] - 2026-11-30

### Added

- `FormAssist::afterSmartPaste()` runs after all field update hooks and receives the pasted values by absolute state path, so apps can keep a price from the text over a product’s default price.

## [1.5.6] - 2026-11-30

### Fixed

- **Smart Paste left the first line of a repeater above the pasted lines when that line only held default values.** A repeater with `defaultItems(1)` and fields with `default()` (quantity 1, a unit, a tax rate) starts with one line that you haven't touched. Smart Paste only reused lines where every field was blank, so it kept that line and added the AI line below it, and saving then stopped on the empty required fields of the first line. Lines where every field is blank or still holds its `default()` value are now filled first. Lines you typed into or changed are kept as before.

## [1.5.5] - 2026-11-30

### Fixed

- **Number, money, discount and duration fields could not be saved on Filament 5.12.1.** Filament 5.12.1 adds a "must be a string" rule to every text input that is not `numeric()`. `NumberInput`, `MoneyInput`, `DiscountInput` and `DurationInput` read what you type themselves (separators, full-width digits, "1.5k", "1:30") and keep a real number, so saving failed with "The … field must be a string." These fields no longer get that rule, on any Filament version. Nothing changes in your code; if you add `->string()` yourself, it is kept.

## [1.5.4] - 2026-11-28

### Fixed

- **Screen readers were not told that the postal code list was open on Filament 5.12.** When a postal code matches several places, the field fills in the shared parts (such as the prefecture) and opens a list to choose from. Since Filament 5.12, a `Select` whose value changes sends its own request for the option label, and the redraw from that answer removed the `aria-expanded`, `aria-controls` and `aria-activedescendant` attributes from the postal code input. The list still opened and the arrow keys still worked, but a screen reader announced the field as closed and did not read the highlighted place. The same could happen with any other redraw while the list was open. These attributes now survive Livewire redraws. The same happened to `SuggestInput` (its open list and highlighted suggestion) and to the spoken value (`aria-valuenow`) of `NumberInput`, after any redraw.
- **Faint text with some panel colors.** With an Amber, Yellow, Lime or Green primary color, text drawn in the primary color was hard to read (contrast about 2.7 to 3 on white): the e-mail typo suggestion ("Did you mean …?"), the "Open" link of a duplicate warning, the "Add “…”" row of `RecordSelect`, and the highlighted suggestion of `SuggestInput` and `MentionTextarea`. This text now uses the darker primary-700 shade (primary-800 on the grey row you are moving through with the arrow keys), so it reads at 4.5:1 or more with every Filament color. Borders, icons, the map pin and dark mode are unchanged.

## [1.5.3] - 2026-11-28

### Fixed

- **No message at all when a save got no answer on a busy server.** Since 1.5.2, when Livewire dropped or cancelled the answer, saving a table input (`MoneyInputColumn`, `NumberInputColumn`…), "Paste to fill" (Smart Paste), adding a record from `RecordSelect` (`createOptionInline()`) and saving an inline edit (`warpEditable()`) ended silently, so you could not tell whether it worked (before 1.5.2 they could wrongly say "saved" or "couldn’t be added"). They now say that the save could not be confirmed and what to check: a table input shows a warning and reloads its row; Smart Paste says so in its window and keeps your text; an inline edit shows a warning. `RecordSelect` first looks the name up again and selects the record if it was added, so the same name is not added twice; otherwise it asks you to search for it first. Nothing is sent twice, and nothing changes when the server answers.

## [1.5.2] - 2026-11-28

### Fixed

- **Fields stuck in "Searching…" or "Adding…" on a busy server.** When Livewire dropped or cancelled the answer to one of the field's requests (it does this under load, when you move away, or when the same request is sent twice quickly), `RecordSelect`, `PickList` and `MentionTextarea` kept showing "Searching…", and the "Add “…”" row of `RecordSelect` could not be pressed again. The browser console also showed an error. Reads that only look something up (search results, labels, phone and e-mail details, duplicates, conflict checks and the like) are now asked once more; anything that writes or calls an outside service (adding a record, saving an inline edit, address lookups, AI rewrites, OCR, exchange rates) is never sent twice. When there is still no answer the field goes back to normal, says nothing it cannot know (no "couldn’t be added", no "saved"), and an inline edit or a table input reloads from the server so you see what was actually saved. Nothing changes when the server answers.

## [1.5.1] - 2026-11-27

### Fixed

- `RatingInput` with `allowHalf()` or `allowQuarter()` wrote the visible and spoken rating text with a point in every language ("3.75 von 5"). It now uses the decimal mark of the language ("3,75 von 5"), like `RatingEntry` and `RatingColumn` already did.

## [1.5.0] - 2026-11-26

### Added

- `RatingInput::labels(array|Closure)` adds custom value names to item tooltips and the visible and accessible rating text. `RatingEntry` and `RatingColumn` support the same names.
- `RatingInput::allowQuarter(bool|Closure)` enables quarter steps for stars and hearts, including pointer selection, keyboard controls, validation and numeric storage. Requires a database column that preserves two decimal places, such as `decimal(3,2)`. `RatingEntry` and `RatingColumn` get the same `allowQuarter()` to draw quarter-filled icons; without it they keep drawing halves as before. All options are off by default.

### Fixed

- **Paste to fill works on forms with many fields**: with a real AI model, `smartPaste()` failed on large forms (for example an order form with 18 fields and line items) because the model rejected the answer format ("too many parameters with union types"). The answer format now asks for an empty text instead of `null` for fields the pasted text doesn't state, so any number of fields is accepted. What gets filled in is unchanged.

## [1.4.0] - 2026-11-25

### Added

- **Rewrite says where the text goes**: the rewrite button's tooltip, and the panel of a field with several instructions, now show one small line: “an AI service (Anthropic)” with the key, or “the service this app uses” through a `warp.ai` gateway or your own `using:` class. Translated into all 10 languages. Fields without `aiRewrite()` don't change.

### Changed

- **Rewrite and Paste to fill leave the per-minute count to a `warp.ai` gateway**: through the gateway, `aiRewrite()` no longer counts its 10 requests per minute and `smartPaste()` no longer counts its 20, because the gateway already counts and limits each request per company (like the Table plugin's AI filter). To keep a per-minute limit on the gateway too, pass `aiRewrite(perMinute: 10)`. Nothing changes for your own rewriter or filler (`using:`) and the Anthropic key.

### Fixed

- When a `warp.ai` gateway says Rewrite can't be used now, its sentence sits on its own small, muted line under the button (like Paste to fill), instead of next to the button in normal text across the field.
- Waiting for the address service's turn (one request a second) now counts its 5 seconds on the real clock. Tests that freeze time with `travelTo()` while another request held the turn waited forever.

## [1.3.0] - 2026-11-25

### Changed

- `IdInput`: `$get()`, `$state` and the field's `getState()` now return the stored form, like Filament fields. Masked fields keep returning the mask token. Saved values and the screen are unchanged. **Upgrade:** code that removed spaces or dashes from `$get()` can be simplified.

- `DurationInput`: `$get()`, `$state` and the field's `getState()` now return integer minutes instead of screen text, like Filament's `TimePicker` returns its stored format. Saved values and the screen are unchanged. **Upgrade:** `Duration::parse($get('time'))` keeps working because `Duration::parse()` now reads a PHP `int` as minutes (previously, an integer meant hours by default). Code that compared or displayed the text should use `Duration::format()`.

- `MoneyInput` / `NumberInput`: `$get()`, `$state` and the field's `getState()` now return the number (a currency-rounded decimal string such as `'1234.50'` for money, `int|float` for numbers) instead of screen text, like Filament's numeric `TextInput`. Saved values and the screen are unchanged. **Upgrade:** `Numbers::parse($get('price'), …)` still works (it reads plain decimals), but is no longer needed; simplify code that compared or used `str_replace()` on grouped text.

### Added

- **Paste to fill through a shared AI gateway**: when your app binds an AI gateway to `warp.ai` (Warp SaaS does it for you, or write your own in about 20 lines), `smartPaste()` uses it instead of calling Anthropic itself. The gateway picks the model and can count and limit each request per company, person and feature. Name the feature with the new `FormAssist::aiFeature('order_intake')`. When the gateway says the feature can't be used now (for example, the monthly limit is reached), *Paste to fill* is greyed out with the gateway’s sentence next to it; when it refuses a request, the user sees its sentence. Nothing changes for apps without a gateway: `using:` still comes first, and the Anthropic key still works. See [Which AI service is used](README.md#which-ai-service-is-used).

- **Rewrite through a shared AI gateway**: `aiRewrite()` uses `warp.ai` when bound, after an explicit `using:` rewriter and before the legacy Anthropic key. `WarpTextInput::aiFeature()` and `WarpTextarea::aiFeature()` name the meter. Gateway availability sentences disable the button and appear beneath it; refusal sentences are shown without exposing internal errors. Requests use feature `rewrite` with a validated text schema. See [Which AI service is used for rewriting](README.md#which-ai-service-is-used-for-rewriting).

### Deprecated

- `Qalainau\FilamentWarpInput\Ai\AnthropicTextRewriter`, and running `aiRewrite()` on `services.anthropic.key` without a gateway. Both keep working in 1.x and will be removed in 2.0. Bind a gateway to `warp.ai` instead.

- `Qalainau\FilamentWarpInput\Ai\AnthropicFormFiller`, and running `smartPaste()` on `services.anthropic.key` without a gateway. Both keep working in 1.x and will be removed in 2.0. Bind a gateway to `warp.ai` instead; if you passed `using:` a class that counts Claude's tokens, you can replace it with `->aiFeature('…')` once the gateway counts.

## [1.2.3] - 2026-11-25

### Changed

- The small script that keeps text typed before a field's script finishes loading (added in 1.2.2) is now shared with Warp DatePicker and Warp Offline. When several Warp plugins are installed, it runs once per page and watches the fields of all of them. Nothing to change in your app.

## [1.2.2] - 2026-11-25

### Fixed

- **Text typed before a field's script finished loading was lost**: Warp Input fields load their script when they appear, and on a slow connection or a busy device the first characters typed (or a click on “Create” right away) went nowhere: the field was emptied when the script arrived, and the record could be saved without them. Those characters now reach the form and stay in the field. A re-render while the script was still loading (for example a validation error) also no longer shows JavaScript errors such as `noteLevel is not defined`. Nothing to change in your app; if you added a workaround that waits for `[data-warp-input-ready]` before typing, you can remove it.

## [1.2.1] - 2026-11-24

### Fixed

- **The “Stamp” button was hard to read in dark mode**: white text on the light primary color (contrast 1.86 with a teal panel). In dark mode the button text is now dark (contrast above 10:1); the same goes for “Use this text” when reading text from a photo. Light mode is unchanged.

## [1.2.0] - 2026-11-23

### Added

- **Address suggestions from Google or Mapbox**: `GooglePlaces` and `Mapbox` can be passed to `WarpInput::addressSuggestions()` if you have a key. They are called from your server, so the key never reaches the browser. The default suggestions are unchanged. See [Address suggestions while typing](README.md#address-suggestions-while-typing).
- **Rewrite with AI: `aiRewrite()`** on `WarpTextInput` and `WarpTextarea`: a button offers “Make polite”, “Shorten”, “Bullet points”, “Translate to English” or your own instructions, shows the original and the rewritten text side by side, and lets you replace (and undo) or cancel. Off unless you call it. **It sends the field's text to the AI provider you set up (Anthropic by default).** Who may use it, the text length and the number of requests per minute are checked on the server. See [Rewrite with AI](README.md#rewrite-with-ai).

- **IDs from 13 more countries in `IdInput`**: Brazil's CPF and CNPJ, Spain's NIF/NIE and CIF, Italy's Codice Fiscale and Partita IVA, France's SIREN and SIRET, the US EIN and ABA routing number, Australia's ABN, India's GSTIN, and SWIFT/BIC codes — each checked with its check digits (or, for SWIFT/BIC, its shape and country) and shown in the usual grouping. See [The ID field](README.md#the-id-field).
- **Durations: `DurationInput`**: type `1:30`, `1.5h`, `90m` or `1時間30分` and it is saved as whole minutes. `roundTo(15)`, `minMinutes()` / `maxMinutes()`, and `DurationColumn`, `DurationEntry` and the `DurationSum` total show the minutes as `1:30` or `1h 30m`. See [Durations](README.md#durations).
- **Range filters: `MoneyRangeFilter` and `NumberRangeFilter`**: filter a table by “from” and/or “to” an amount or a number, with a heading that names the column and indicators like “Total: $1,000–$5,000”. See [Range filters](README.md#range-filters).
- **Edit values in table rows: `MoneyInputColumn`, `NumberInputColumn` and `PhoneInputColumn`**: change a price, quantity or phone number right in the list. They save in the same format and check the same rules as `MoneyInput`, `NumberInput` and `PhoneInput`; a value that can't be saved is reported and put back. See [Editing values in table rows](README.md#editing-values-in-table-rows).
- **Show barcodes and QR codes: `BarcodeColumn` and `BarcodeEntry`**: draw a saved value as a QR code, Code 128, EAN-13, EAN-8, UPC-A or Code 39 on the server, as SVG. `BarcodeEntry::downloadable()` adds an SVG download. QR codes use `bacon/bacon-qr-code` (BSD-2-Clause), install it with `composer require bacon/bacon-qr-code` if you need QR codes; the other formats need nothing extra. See [Showing barcodes and QR codes](README.md#showing-barcodes-and-qr-codes).

### Fixed

- **Smart paste knows "today" in the panel's time zone**: the date given to the AI (to resolve "tomorrow", "next Friday") was the app's UTC date, so with the panel set to e.g. America/New_York it was a day ahead during the UTC night. It now uses the panel's time zone (`FilamentTimezone`).
- **`UrlInput::openButton()` stayed greyed out and did nothing in some places:** when the field's value arrives after the field is drawn (for example a row of a Warp Repeater table that turns into a real field when you hover it), the open button was disabled even though the field held a valid URL. The button now re-checks the value right after it is drawn, when the pointer reaches it, and when the field gets focus.

## [1.1.3] - 2026-11-20

### Fixed

- **Console error `warpInputMoney is not defined`**: on pages where Livewire re-renders an Input field inside another Alpine component, the browser console could show `warpInputMoney is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.1.2] - 2026-11-16

### Fixed

- **Static analysis**: Larastan no longer reports “Call to an undefined method” for `TextEntry::warpEditable()`. The plugin ships `extension.neon`, a PHPStan extension that reads Filament's macros (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.
- **Static analysis**: the setting methods of the plugin class are declared as returning the plugin, so `$panel->plugin(…::make()->…())` no longer fails with “Panel::plugin() expects Filament\Contracts\Plugin”.

## [1.1.1] - 2026-11-13

### Fixed

- **`TextEntry::warpEditable()`:** when someone else saved the same field within the same second as you opened it, your save went through and replaced their value. The check now compares the field's own value as well as `updated_at`, which only keeps whole seconds.

## [1.1.0] - 2026-11-13

### Added

- **`PickList`:** choose many items from two lists. Double-click, the arrow buttons or drag to move items; search in both lists; put the chosen items in order with `reorderable()` (saved in the array, or in a pivot column with `reorderable(pivotColumn: 'sort')`); `maxItems()`; with `relationship()`, many records are searched on the server (`serverSearchAbove()`). Saves the same as `Select` with `multiple()`.
- **`RecordSelect::columns([...])`:** the list as a table with a heading over each column, so similar records can be told apart by code, price or stock. `OptionColumn` formats money like `MoneyColumn`, numbers, or your own text. The saved key doesn't change.
- **`MentionTextarea` and `MentionEntry`:** `@` suggests people and `#` suggests records while typing. The text is saved in your own column with the keys (`@[Aiko Tanaka](12)`), so older notes read as before; `onMention()` gets the people newly mentioned once the save is final. Mentions are checked on the server and limited to the current team.
- **Paste to fill (`FormAssist::make()->smartPaste()`):** paste an order email or a business card and Claude fills in the form's fields and the rows of a repeater, through the same conversions as typing (choices by label, phone numbers and amounts formatted by their fields). Filled fields are marked **AI** until changed. The pasted text is sent to Anthropic when the user presses the button; without a key the button isn't shown. Use `using:` for another service.
- **`TextEntry::warpEditable()`:** edit a value right on the view page with a Warp Input field. Enter saves, Esc cancels; only people who may update the record see the pencil, and a save stops when someone else saved first.

None of these change existing fields or need a new table.

## [1.0.1] - 2026-11-12

### Changed

- Now requires Filament 5.11 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

## [1.0.0] - 2026-11-11

### Added

- **Phone numbers:** `PhoneInput` (a country list, formatting while typing, pasted and full-width numbers, extensions, mobile-only fields, E.164 storage), `PhoneColumn`, `PhoneEntry` and the `Phone` rule.
- **Email and web addresses:** `EmailInput` (one-click typo fixes, disposable addresses, tidy domains), `UrlInput` (adds `https://`, strips tracking parameters, limits domains, social profiles from `@handle`), `UrlColumn`, `UrlEntry`, and the `NotDisposableEmail`, `UrlDomain` and `SocialProfile` rules.
- **Duplicate warnings:** `->warnDuplicates()` on phone, email, web address and text fields — "Another customer already has this email address", per team.
- **Addresses:** `AddressFields` (fields that follow the country for about 250 countries and regions, saved into your columns or one JSON column), postal code lookup from files imported with `php artisan warp-input:postal-codes` (Japan Post and GeoNames), `AddressMap` (Leaflet and OpenStreetMap, no API key; clicking the map fills in the address of that place), filling one address column from the postal code (`PostalCodeInput::fillAddress()`), optional address suggestions and geocoding, `CountrySelect`, `RegionSelect`, `TimezoneSelect`, `CurrencySelect`, `LanguageSelect`, `AddressColumn`, `AddressEntry`, `CountryColumn`, `CountryEntry`, and the `AddressPostalCode` and `AddressRegion` rules.
- **Money and numbers:** `MoneyInput` (formatting for each locale and currency, short forms like *1.5k* and *3万*, tax included or excluded, rounding, exchange-rate estimates), `NumberInput` (− / + buttons, units, pack sizes), `DiscountInput` (% or amount) — drawn as `type="tel"` so a Japanese, Chinese or Korean input method can't type full-width digits, `RatingInput`, `->calculate()` formulas recalculated on the server, `MoneyColumn`, `MoneyEntry`, `RatingColumn`, `RatingEntry`, the `MoneySum`, `TaxSummary` and `RatingAverage` summarizers, and the `Money` rule.
- **Choosing:** `RecordSelect` (search by initials, code or reading in kana and romaji, add records inline, recently used first) and `SuggestInput`.
- **Text:** `WarpTextInput` and `WarpTextarea` (character counters that count emoji as one, full-width as two, bytes or text messages; normalizing half-width, full-width and kana; furigana from the Japanese IME; saved replies; merge tags; word and personal data warnings), `PasswordInput` (strength, rules ticked off as you type, generate and copy), `MergeTags::render()`, and the `MaxCharacters`, `MaxBytes`, `MaxSmsMessages`, `RejectWords`, `KnownMergeTags` and `Kana` rules.
- **IDs:** `IdInput` (IBAN, EU, UK and Swiss VAT numbers with an optional VIES check, Japanese invoice, corporate and My Number numbers, GTIN, EAN, UPC, ISBN, postal codes for 56 countries, card numbers that are never saved), `SequenceInput` and `Sequence::next()` (numbers in order, never twice), `->masked()`, `IdColumn`, `IdEntry`, `MaskedColumn`, `MaskedEntry` and the `ValidId` rule.
- **Capture:** `SignaturePad`, `StampInput` (name and date stamps), `ScanInput` and `->scan()` (barcodes and QR codes with the camera), `->scanText()` (text from a photo), `->dictation()`, `SignatureColumn`, `SignatureEntry`, `StampColumn`, `StampEntry`, `Stamp::svg()` and the `Barcode` rule.
- **Whole forms:** `FormAssist` with drafts that survive a closed tab, conflict detection when someone else saved first, Enter to the next field, a summary of required fields still empty, copy from the previous record, undo and redo, and paste from a spreadsheet.
- Panel defaults on `FilamentWarpInputPlugin` (country, preferred countries, currency, tax rate, rounding, lookups), Filament tenancy, ten languages, and Laravel Boost guidelines and a skill.
