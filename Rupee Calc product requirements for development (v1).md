# Rupee Calc: product requirements for development (v1)

31 Dec 2026 · @Chandra Sekhar Siddabattula

## 1. Overview

Rupee Calc is a fast Android calculator that shows every number in the Indian digit grouping (12,34,567), spells large amounts in Crore, Lakh and Thousand, and bundles everyday money tools: GST, EMI, unit and currency converters, history and voice input. Version 1 contains all of it. iOS follows later from the same Dart code.

- **App name:** Rupee Calc (working name, to be confirmed).
- **Users:** everyday people in India. No login, no backend of our own.
- **Platform:** Android first (minSdk 24, targetSdk 36), iOS later. Portrait and landscape.
- **Modes:** Basic, and Advanced (Basic plus 10 memory slots). No scientific functions.
- **Offline:** the calculator, memory, history, GST, EMI and unit converter work with no network. Only currency rates, voice recognition and ads use the network.

* **Application ID:** `in.terminalpoint.rupeecalc`. Use it as the Android `applicationId` and namespace. It cannot be changed after the app is published.
* **Privacy policy:** https://www.terminalpoint.in/privacy
* **Google Play account:** personal, so Google requires a closed test with at least 12 testers opted in for 14 days in a row before production access.

### Technology

| Area | Choice |
| --- | --- |
| Framework | Flutter (latest stable), Dart |
| State | `flutter_riverpod` |
| Arithmetic | `decimal` package (no floating-point errors) |
| Settings, memories, session | `shared_preferences` |
| History | `drift` with `drift_flutter` (SQLite) |
| Currency rates | HTTP `GET` to the Frankfurter API, with `http` |
| Voice | `speech_to_text` |
| Widget | `home_widget` plus native Kotlin |
| Ads | `google_mobile_ads` |
| Tests | `flutter_test`, `integration_test` |
| CI | GitHub Actions: analyze, test, build |

### UI design reference

The approved screens are on this link: [Rupee calculator UI plan](https://claude.ai/artifact/ADzH7FJLKowLrpPk3azuZ9). It shows the main screen, Advanced mode with memories, the settings screen and the landscape layout, each in light and dark. It is private to the owner, so an AI coding tool cannot open it. Section 2 therefore repeats every size, colour and layout rule in text. If the link and this document ever disagree, the link wins for how things look and this document wins for how things behave.

### How to use this document with an AI coding tool

1. Give the tool this whole document and the screenshots of the design.
2. Ask it to work through the milestones in section 9, one at a time, and to stop after each one with passing tests.
3. Requirement IDs (such as R-CALC-03) are stable. Refer to them in prompts and commit messages.
4. Anything marked **Open** in section 11 needs your answer before the tool builds it.

## 2. UI specification

Sizes are in logical pixels (dp) on a 390 × 844 portrait reference phone. Layouts must flex to other screen sizes. Use one font, **Outfit** (weights 300, 400, 500, 600), with tabular numerals. Bundle the font file in the app’s assets, because the app must work offline.

### Design tokens

Create one theme token set for each palette and brightness. Teal is the default and is fully specified. Colour values are hex unless shown.

| Token | Light | Dark |
| --- | --- | --- |
| Background (160° gradient) | #F6F9FB to #E1EAEF | #0F2B3A to #081A25 |
| Ink (main text) | #14262F | #EAF4F7 |
| Muted text | #52707C | #93AAB6 |
| Accent | #0E7C6D | #3CC9B2 |
| Clear key and destructive red | #B8322B | #FF8A80 |
| Surface (cards, header controls) | #FFFFFF | white at 7% |
| Line (dividers) | #D3E0E6 | white at 12% |
| Digit key fill / border | #FFFFFF / #B7CAD3 | white at 6% / white at 22% |
| Operator key fill / border | #E4F3EF / #9CCFC4 | accent #3CC9B2 at 10% / at 45% |
| Pressed key fill | #C9E8E0 | accent at 30% |
| Selected segment fill / text | #0E7C6D / #FFFFFF | #3CC9B2 / #04241F |
| Segment track | #E6EEF2 | white at 8% |
| Equals key (160° gradient) / text | #138F7E to #0C6577 / #FFFFFF | #35C2AE to #1B8E9A / #04241F |
| Filled memory slot fill | #E4F3EF | accent at 16% |
| Toggle knob | #FFFFFF | #04241F |

### Colour palettes

The user picks one in Settings. Each changes the accent, and every accent-based token above (operator fill and border, pressed fill, selected segment, equals gradient, filled slot) is derived from it with the same opacities.

| Palette | Accent in light | Accent in dark |
| --- | --- | --- |
| Teal (default) | #0E7C6D | #3CC9B2 |
| Ocean | #1565A8 | #5BB0F0 |
| Indigo | #4B4FC4 | #9AA0FF |
| Saffron | #A94A06 | #FFA24D |
| Rose | #B8325E | #FF8FB1 |

### Screen 1: main screen, Basic mode (portrait)

Phone padding is 20 on the sides and top, 24 at the bottom, with 12 between blocks, top to bottom:

1. **Header** (44 high): app name “₹ Rupee Calc” on the left (19, weight 600, the ₹ in accent); a Basic / Advanced segmented switch in the middle (14, weight 500, 7 × 13 padding, selected segment filled); a round settings button (40) on the right.
2. **Display** (fills the remaining height, content spread top to bottom):
   - **Amount in words** at the top, 16, weight 300, accent colour, left aligned, e.g. “12 Crore, 15 Lakh, 13 Thousand”.
   - **Expression line**, 20, weight 300, muted, e.g. “12,00,00,000 + 15,13,000”, with a bordered **backspace key** at the far right (at least 48 × 48, corner radius 14).
   - **Result**, 50, weight 300, right aligned, with a ₹ sign (28, accent). Shrink the font to fit long numbers.
3. **Divider** (1 high, line colour).
4. **Keypad**: 4 columns, 5 rows, gap 8, key height 74, corner radius 18, border 1.5. Digits and operators use weight 300 at size 30. The `00` and `+/−` labels use size 22.

Key layout, row by row: `C`, `+/−`, `%`, `÷` / `1`, `2`, `3`, `×` / `4`, `5`, `6`, `−` / `7`, `8`, `9`, `+` / `.`, `0`, `00`, `=`.

Key colours: digits in ink on the digit fill; `+/−`, `%` and the four operators in accent on the operator fill; `C` in red; `=` in the equals gradient with weight 500 and no visible border. A pressed key shows a 2 border in accent and the pressed fill, so the user can see which key was tapped. Also give a short haptic tick if haptics are on.

6. **Ad slot** (optional, 50 high): a banner under the keypad, drawn as a dashed box in the design. See section 6.

### Screen 2: Advanced mode (portrait)

Same header, with Advanced selected. Between the display and the keypad is a **memory panel** (12 padding, corner radius 20, surface fill, 1 line border):

- A top row with a hint on the left (“Tap a slot to insert it. Press and hold to clear.”, 13, muted) and an **STO** button on the right (accent border 1, radius 14, 15, weight 600).
- A grid of slot buttons, 5 per row, gap 6, each 50 high with corner radius 12. A slot shows its label (M1 to M10, 11, weight 600) and its value (13). A filled slot has an accent border and the filled-slot fill. An empty slot has a dashed muted border and shows “—”.
- **Slots shown:** 5 slots (one row) while fewer than 5 slots hold a value. When 5 or more hold a value, show all 10 (two rows).

The keypad is shorter here: key height 62, gap 6, radius 16, text 28 (20 for `00` and `+/−`).

### Screen 3: landscape

The phone is 844 × 390 with 16 top and bottom and 20 side padding. The app is always in Advanced mode here. Three columns with 12 between them:

- **Left column, 300 wide:** top row with the app name (16, weight 600) and an “Advanced” pill on the left and the settings button (40) on the right; then, at the bottom, the words line (15), the expression line (15) with the backspace key (at least 48 × 48), and the result (40).
- **Middle column, memory:** an STO button (34 high) above the slots. With fewer than 5 filled slots, show 5 slots in one column and make the column 104 wide. With 5 or more, show 10 slots in two columns and make it 150 wide.
- **Right column, keypad:** fills the remaining width, 4 columns, key height 64, gap 6, text 26.
- No ad slot in landscape.

### Screen 4: settings

A header with a round back button (44) and the title “Settings” (26, weight 500). Below it, groups on the surface colour with corner radius 18 and a 1 line border. Each group has an uppercase 13, weight 600 title in muted text above it. Rows are at least 56 high with 16 side padding and a 1 divider between rows. Groups and rows:

| Group | Row | Control |
| --- | --- | --- |
| Appearance | Theme | Three-way segment: System, Light, Dark. Default System |
| Appearance | Colour theme | Five round swatches (26, 10 apart). The selected one has a 2 ink ring with 3 offset. The row’s second line shows the palette name |
| Calculator | Default mode | Two-way segment: Basic, Advanced. Default Basic |
| Calculator | Amount in words | Switch (50 × 30). Default on |
| Calculator | Haptic feedback | Switch. Default on |
| Calculator | Clear all memories | Red label, second line “3 of 10 slots in use” (the live count). Asks for confirmation |
| GST | GST rate | Number 0 to 100, default 18 |
| About | Decimals | Read-only text: “Hidden from ₹1,00,000 upward. Full precision is kept for further calculations.” |
| About | Version | Read-only, for example 1.0.0 |

The design shows the GST row dimmed because it was planned for a later phase. In v1 it is a normal, active row.

Add a **Privacy policy** row to the About group. It opens https://www.terminalpoint.in/privacy in the browser.

### Screens not yet designed

History, the Tools list, GST, EMI, Units, Currency, voice input, confirmation dialogs and the widget have no mock-up yet. Build them with the same tokens, type sizes, corner radii and key styles as above. See section 11 for where they are opened from.

## 3. Calculator requirements

The engine lives in pure Dart under `lib/core/` with no Flutter imports. It uses the `decimal` package for every number, never `double`.

### Entering and calculating

| ID | Requirement |
| --- | --- |
| R-CALC-01 | Support add, subtract, multiply and divide with the keys `+`, `−`, `×`, `÷`. |
| R-CALC-02 | Multiply and divide run before add and subtract. Operators of the same level run left to right. `2 + 3 × 4 = 14`. |
| R-CALC-03 | Pressing a second operator straight after an operator replaces the first one. |
| R-CALC-04 | A number holds one decimal point at most. Pressing `.` on an empty entry gives `0.`. A leading `0` is replaced by the next digit. `00` on an empty entry or on `0` does nothing visible. |
| R-CALC-05 | An entered number holds at most 15 integer digits and 8 decimal places. Extra key presses are ignored. |
| R-CALC-06 | `+/−` flips the sign of the number being entered, or of the last result. With nothing to flip it does nothing. |
| R-CALC-07 | Percent, see below. |
| R-CALC-08 | `=` calculates. A trailing operator is dropped. The expression line shows the finished expression followed by `=`, and the result becomes the first number of the next expression if an operator is pressed. A digit pressed after `=` starts a new expression. Pressing `=` again does nothing. |
| R-CALC-09 | The large result row shows the number being typed, or the result after `=`. There is no live preview line. |
| R-CALC-10 | `C` clears the expression, the result and any error. |
| R-CALC-11 | Backspace removes the last digit of the current number, or the last operator. After `=`, it clears the display. Swiping left or right across the display does the same as the backspace key. |
| R-CALC-12 | The expression line shows formatted numbers and the symbols `+ − × ÷`. When it is wider than the screen it scrolls so the end stays visible. |

### Percent

| Situation | Meaning | Example |
| --- | --- | --- |
| `%` after a number that follows `+` or `−` | That percentage of the running total to the left of the operator | `200 + 10%` is `200 + 20 = 220` |
| `%` after a number that follows `×` or `÷` | The number divided by 100 | `200 × 10%` is `200 × 0.1 = 20` |
| `%` on a single number | The number divided by 100 | `50%` is `0.5` |

The running total to the left is the value of everything before the `+` or `−`, with precedence applied. For `100 + 50 + 10%` it is 150, so the result is 165. The percent is stored as a flag on the number and resolved when the expression is evaluated.

### Indian formatting

| ID | Requirement |
| --- | --- |
| R-FMT-01 | Group digits the Indian way: the last three digits, then pairs. `1000` is `1,000`, `100000` is `1,00,000`, `10000000` is `1,00,00,000`. Grouping updates while the user types, and works for negative numbers. |
| R-FMT-02 | Write the formatter to work on the decimal string, so no digit is lost to floating point. |
| R-FMT-03 | A number still being typed is shown exactly as typed, including a trailing `.`, with grouping applied to its integer part. |
| R-FMT-04 | For results and recalled values below 1,00,000 in size, show up to 8 decimal places without trailing zeros. Cut surplus decimals off, do not round. |
| R-FMT-05 | For results and recalled values of 1,00,000 or more in size (positive or negative), show no decimals. Cut them off, do not round. `1,50,000.75` shows as `1,50,000`. |
| R-FMT-06 | The full-precision value is kept for further calculation, memory and history. Only the display is cut. |

### Amount in words

| ID | Requirement |
| --- | --- |
| R-WORD-01 | Show the integer part of the displayed value in the words line, from the largest unit down: Crore, Lakh, Thousand, then the remaining number as digits. Separate parts with a comma and a space. |
| R-WORD-02 | Examples: `12,15,13,000` gives “12 Crore, 15 Lakh, 13 Thousand”. `10,500` gives “10 Thousand, 500”. `7,25,000` gives “7 Lakh, 25 Thousand”. `999` gives “999”. |
| R-WORD-03 | A Crore count above 99 is grouped the Indian way, for example “1,00,000 Crore”. |
| R-WORD-04 | A negative value starts with “Minus “. A value whose integer part is 0, an error, or an empty entry shows no words line. |
| R-WORD-05 | The line follows the number being typed, and follows the result after `=`. The Amount in words setting turns it off. |

### Errors

| ID | Requirement |
| --- | --- |
| R-ERR-01 | Dividing by zero shows “Cannot divide by zero” in place of the result, in the error colour. |
| R-ERR-02 | A result with more than 15 integer digits shows “Number too large”. |
| R-ERR-03 | The next key press after an error clears it and starts fresh. |
| R-ERR-04 | No sequence of key presses may crash the app. |

## 4. Modes, memory and keeping your work

### Modes and rotation

| ID | Requirement |
| --- | --- |
| R-MODE-01 | There are two modes. Basic shows the calculator only. Advanced adds the memory panel. The header switch changes between them. |
| R-MODE-02 | Switching mode never changes the expression, the result or any memory value. |
| R-MODE-03 | Landscape is always Advanced. When the phone rotates to landscape the app switches to Advanced, and it stays in Advanced when the phone rotates back to portrait. The user can switch back to Basic by hand in portrait. |
| R-MODE-04 | In landscape the mode switch is replaced by an “Advanced” label. |
| R-MODE-05 | On a cold start, the mode is the Default mode setting. Basic is the default. |
| R-MODE-06 | Do not lock the screen orientation. Portrait and landscape are both supported. |

### Keeping the calculation

| ID | Requirement |
| --- | --- |
| R-SESS-01 | One session object holds the expression tokens, the result, the error state, the mode and the STO armed flag. It lives in a Riverpod notifier created at the app root, not inside a screen widget. |
| R-SESS-02 | The session survives rotation, mode switches, opening Settings or any tool, and returning. Nothing is lost. |
| R-SESS-03 | The session is saved to `shared_preferences` shortly after each change (wait 300 ms between saves) and restored at launch, so the same sum shows after Android restarts the app. |
| R-SESS-04 | `C` clears the session. The mode is not cleared. |

### Memory

| ID | Requirement |
| --- | --- |
| R-MEM-01 | There are 10 slots, M1 to M10, shown only in Advanced mode. Basic mode hides them but keeps their values. |
| R-MEM-02 | Values are saved at full precision as decimal strings and survive app restarts. |
| R-MEM-03 | **Store.** Tap `STO`, then tap a slot. After the first tap `STO` shows as selected and the hint reads “Tap a slot to store 12,15,13,000” (the current value). Tapping `STO` again cancels. The armed state ends once a value is stored. |
| R-MEM-04 | If the expression is unfinished when `STO` is tapped, it is calculated first, as if `=` were pressed, and the result is stored. If the display is empty or shows an error, nothing is stored and a short message “Nothing to store” appears. |
| R-MEM-05 | Storing into a filled slot asks first: “Replace M1 (5,000) with 12,15,13,000?” with Replace and Cancel. |
| R-MEM-06 | **Retrieve.** Tapping a filled slot (when `STO` is not selected) puts its value into the expression where a number belongs: on an empty entry or after an operator it is added as a new number, and if a number is being typed it replaces that number. The expression line shows the slot name (for example `M1 × 2 + 500`), and the engine uses the stored full-precision value. |
| R-MEM-07 | Tapping an empty slot when `STO` is not selected does nothing. |
| R-MEM-08 | **Clear.** Long-pressing a filled slot clears it, with a haptic tick. “Clear all memories” in Settings clears every slot after a confirmation. |
| R-MEM-09 | Show 5 slots while fewer than 5 slots hold a value, and show all 10 once 5 or more do. This applies in portrait and in landscape. |
| R-MEM-10 | A slot’s preview follows the display rules in section 3: values of 1,00,000 or more show without decimals. |
| R-MEM-11 | There is no M+ or M−. |

## 5. Tools

These tools share the engine and the formatter. Their screens are not designed yet, so build them in the style of section 2. Money results in the tools (GST, EMI, currency) always show 2 decimals, rounded half up, with Indian grouping. The 1,00,000 decimal cut-off applies only to the calculator display.

### History

| ID | Requirement |
| --- | --- |
| R-HIST-01 | Each time `=` produces a result, save an entry: the expression, the full-precision result and the time. Memory references are saved as the numbers they stood for. |
| R-HIST-02 | Keep the newest 500 entries. Delete the oldest when a new one is added beyond 500. |
| R-HIST-03 | The history screen lists entries newest first, grouped by day. Each row shows the expression and the result with Indian formatting. Show “No calculations yet” when empty. |
| R-HIST-04 | Tapping an entry loads its expression into the calculator and returns to it. |
| R-HIST-05 | If the user edits a loaded expression and presses `=`, save the result as a new entry that records the original entry’s id. The original entry stays unchanged. |
| R-HIST-06 | Delete one entry by swiping it away. “Clear all” deletes every entry after a confirmation. |
| R-HIST-07 | Store history in a `drift` SQLite database that is opened the first time it is needed, not at launch. |

### GST

| ID | Requirement |
| --- | --- |
| R-GST-01 | Inputs: an amount and a GST rate. The rate starts at the Settings value (default 18) and can be changed on the screen for that calculation. The allowed range is 0 to 100 with up to 2 decimals. |
| R-GST-02 | **+GST** adds tax: base = amount, GST = amount × rate / 100, total = base + GST. |
| R-GST-03 | **−GST** extracts tax from an inclusive amount: base = amount × 100 / (100 + rate), GST = amount − base, total = amount. |
| R-GST-04 | Show base, GST and total. Also show the GST split into two equal halves labelled CGST and SGST. |
| R-GST-05 | A button copies the total into the calculator. |
| Example | ₹1,180 inclusive at 18% gives base ₹1,000.00 and GST ₹180.00. ₹1,000 plus GST at 18% gives ₹1,180.00. |

### EMI

| ID | Requirement |
| --- | --- |
| R-EMI-01 | Inputs: principal (₹, up to 15 digits), annual interest rate in percent (0 to 100, up to 2 decimals) and tenure, with a Years / Months switch. Tenure is 1 to 50 years, or 1 to 600 months. |
| R-EMI-02 | Let r = rate / 12 / 100 and n = months. EMI = P × r × (1 + r)^n / ((1 + r)^n − 1). When the rate is 0, EMI = P / n. |
| R-EMI-03 | Show EMI per month, total interest (EMI × n − P) and total payable (EMI × n). |
| R-EMI-04 | Show a message and no result for missing or invalid inputs. |
| Example | ₹10,00,000 at 8.5% for 20 years gives an EMI of about ₹8,678. |

### Unit converter

| ID | Requirement |
| --- | --- |
| R-UNIT-01 | Four groups: **Length** (mm, cm, m, km, inch, foot, yard, mile), **Weight** (mg, g, kg, quintal, tonne, ounce, pound), **Temperature** (°C, °F, K) and **Area** (sq cm, sq m, sq km, sq ft, sq yd, acre, hectare). A quintal is 100 kg. |
| R-UNIT-02 | Do not include regional units such as bigha or guntha, because their size differs between states. |
| R-UNIT-03 | Two fields, “from” and “to”, each with a unit picker, and a swap button. The result updates as the user types. |
| R-UNIT-04 | Length, weight and area convert through one base unit (metre, kilogram, square metre) using exact factors held as `Decimal`. Temperature uses its formulas. |
| R-UNIT-05 | Show up to 8 decimals, cut off not rounded, without trailing zeros, with Indian grouping. |

### Currency converter

| ID | Requirement |
| --- | --- |
| R-CUR-01 | Rates come from the free [Frankfurter API](https://frankfurter.dev/docs/), which needs no API key. Fetch with `GET https://api.frankfurter.dev/v2/rates?base=INR`. Read the response format from the docs, write a parser, and test it against a saved sample response. |
| R-CUR-02 | Offer INR, USD, EUR, GBP, AED, SGD, AUD, CAD, JPY, CHF and any others the API returns from a fixed popular list. Hide a currency the API does not return. |
| R-CUR-03 | Two fields with currency pickers, a swap button, and a line such as “1 USD = ₹83.45”. |
| R-CUR-04 | Save the last successful response and its time. Show “Rates updated” with that time. Convert from the saved rates when offline. |
| R-CUR-05 | After the first frame, fetch fresh rates when the saved ones are over 12 hours old and a network is available. A Refresh button fetches on demand. Time out after 10 seconds and fail quietly. |
| R-CUR-06 | With no saved rates and no network, show “Connect to the internet once to download rates”. |
| R-CUR-07 | Show “Rates: Frankfurter. Reference rates, not for trading.” on the screen. |

Keep the rates provider configurable. Put the fetching code behind one `RatesProvider` interface and read the base URL from a build-time value (`--dart-define=RATES_BASE_URL`, defaulting to `https://api.frankfurter.dev`), so a different provider can be swapped in without touching the screens. No fallback provider is chosen yet; until one is, the app keeps showing the saved rates when a fetch fails.

### Voice input

| ID | Requirement |
| --- | --- |
| R-VOICE-01 | A microphone button starts listening with the `speech_to_text` package in the `en_IN` locale. |
| R-VOICE-02 | The microphone permission is requested on the first tap, after a short explanation, and never at launch. If it is denied, show a message with a button to the system settings. |
| R-VOICE-03 | A parser turns the recognised text into calculator tokens. It understands digits and number words (hundred, thousand, lakh, crore, point), and the operator words plus, add, minus, subtract, times, multiplied by, into, divided by, percent and equals. |
| R-VOICE-04 | Show “Heard: …” with Use and Try again. Use puts the tokens into the expression through the same rules as the keypad. |
| R-VOICE-05 | Write unit tests for at least 30 spoken phrases, for example “twelve lakh plus five thousand”, “12 lakh + 5000”, “two point five times four”. |

### Home screen widget

| ID | Requirement |
| --- | --- |
| R-WID-01 | Version 1 ships a shortcut widget: a small tile showing the app name and icon that opens the calculator when tapped. |
| R-WID-02 | Build it with the `home_widget` package, a Kotlin `AppWidgetProvider`, a layout XML and a provider-info XML. It follows the system light and dark setting. |
| R-WID-03 | A widget with working keys is outside v1. |

## 6. Settings, themes and ads

### Settings

Every setting applies immediately, without a restart, and is saved in `shared_preferences`.

| Setting | Values | Default | Storage key |
| --- | --- | --- | --- |
| Theme | System, Light, Dark | System | `theme_mode` |
| Colour theme | Teal, Ocean, Indigo, Saffron, Rose | Teal | `palette` |
| Default mode | Basic, Advanced | Basic | `default_mode` |
| Amount in words | on, off | on | `words_on` |
| Haptic feedback | on, off | on | `haptics_on` |
| GST rate | 0 to 100, up to 2 decimals | 18 | `gst_rate` |
| Privacy options | opens the consent form; shown only when the consent platform requires it | hidden | none |

“Clear all memories” is an action, not a setting. It asks “Clear all 10 memory slots?” with Clear and Cancel, and then empties every slot.

The About group also has a **Privacy policy** row that opens https://www.terminalpoint.in/privacy.

### Themes

| ID | Requirement |
| --- | --- |
| R-THEME-01 | Theme follows the phone’s setting by default. Light and Dark override it. |
| R-THEME-02 | The five palettes in section 2 each have a light and a dark variant. Changing the palette or theme repaints the whole app at once. |
| R-THEME-03 | All colours come from one theme extension of tokens. No screen hard-codes a colour. |
| R-THEME-04 | Text contrast is at least 4.5:1 in every palette, in light and dark. Check the new palettes when deriving their tokens. |

### Haptics

When haptic feedback is on, every key press gives a light tick (`HapticFeedback.selectionClick`), and a long-press clear in memory gives a slightly stronger one (`HapticFeedback.lightImpact`).

### Ads

The ad slot is built but controlled by one switch, so it can ship off or on without code changes.

| ID | Requirement |
| --- | --- |
| R-AD-01 | A single build-time constant `adsEnabled` controls everything. When it is false, the Mobile Ads SDK is never started and the slot is not drawn. |
| R-AD-02 | When on, show one anchored adaptive banner under the keypad on the main screen in portrait, as wide as the screen between the side paddings. The design shows a 320 × 50 placeholder. |
| R-AD-03 | Start the SDK after the first frame so launch stays fast. Do not reserve space until an ad has loaded. If it fails to load, show nothing and leave no gap. |
| R-AD-04 | No ad in landscape, in Settings or in the tools. |
| R-AD-05 | Run the Google User Messaging Platform consent flow before requesting any ad, and request ads only when `canRequestAds()` is true. Add the Privacy options row in Settings when the platform says it is required. |
| R-AD-06 | Use Google’s sample ad unit IDs in debug and profile builds, and the real IDs only in release builds, passed in with `--dart-define`. Never click live ads during testing. |
| R-AD-07 | Put the AdMob app ID in `AndroidManifest.xml`. |
| R-AD-08 | The app is not child-directed. Do not set child-directed treatment. |

## 7. Data, permissions and Android configuration

### Stored data

| Data | Where | Format |
| --- | --- | --- |
| Settings | `shared_preferences` | Keys in section 6 |
| Memory slots | `shared_preferences`, key `memories` | JSON list of 10 items, each a decimal string or null |
| Session | `shared_preferences`, key `session` | JSON: expression tokens, result, mode, error, armed flag |
| History | `drift` database `history.db` | Table `entries`: `id`, `expression`, `result` (text), `created_at`, `original_id` (nullable) |
| Currency rates | `shared_preferences`, keys `rates_json` and `rates_time` | Last response text and the time it was fetched |

All numbers that must stay exact are stored as strings, never as doubles.

### Permissions

| Permission | Why | When requested |
| --- | --- | --- |
| `INTERNET` | Currency rates and ads | Declared in the manifest. Flutter adds it for debug builds only, so add it to the main manifest |
| `RECORD_AUDIO` | Voice input | At runtime, on the first tap of the microphone button |

The calculator itself needs no permission.

### Android configuration

- `minSdk` 24 and `targetSdk` 36. Google Play requires new apps to target Android 16 (API level 36) from 31 August 2026 ([Play policy](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en-GB_ALL)). Check the current level again before each release.
- `google_mobile_ads` 9.x needs Flutter 3.38.1 or newer, Dart 3.10 or newer, minSdk 24 and compileSdk 36.
- App label: the app name. Add a launcher icon.
- AdMob app ID in the manifest meta-data.
- A `queries` entry for the speech recognition service, as the `speech_to_text` package documents.
- Release format: a signed Android App Bundle (`.aab`). Version in `pubspec.yaml` as `1.0.0+1`, with the number after the plus rising on every upload.
- Do not lock the orientation.

* **Application ID:** `in.terminalpoint.rupeecalc`, set as `applicationId` and `namespace` in `android/app/build.gradle(.kts)`, and as the package of the Kotlin widget classes.
* **Privacy policy URL** for the Play Console and the in-app row: https://www.terminalpoint.in/privacy

## 8. Non-functional requirements

| ID | Requirement |
| --- | --- |
| R-NFR-01 | **Launch:** cold start under 1 second on a mid-range Android phone, measured on a release build. Only the calculator screen loads at launch. The database, ads SDK, rate fetch and speech engine start later. |
| R-NFR-02 | **Speed:** a key press updates the display in under 100 ms, with no dropped frames while typing quickly. |
| R-NFR-03 | **Offline:** the calculator, memory, history, GST, EMI, unit converter and saved currency rates work in airplane mode. |
| R-NFR-04 | **Accessibility:** every key, button and control has a screen reader label (for example “Divide”, “Backspace”, “Memory 1, 5,000”). Touch targets are at least 48 × 48 dp. The design’s backspace key is 48 × 40 and its landscape version is 44 × 36, so make both at least 48 × 48. |
| R-NFR-05 | **Text scaling:** layouts must not overflow or clip at 130% system font size. Numbers shrink to fit. |
| R-NFR-06 | **Contrast:** at least 4.5:1 for text, and the pressed state must be visible without relying on colour alone (it also changes the border width). |
| R-NFR-07 | **Reliability:** the app never crashes on any key sequence, any rotation, or any network failure. |
| R-NFR-08 | **Privacy:** no account and no tracking by the app itself. The app sends nothing to the developer. Currency requests go to the rates API, voice audio is handled by the phone’s recogniser, and ads (if on) are served by AdMob. State all of this in the privacy policy. |
| R-NFR-09 | **Size and quality:** `flutter analyze` reports no issues, and tests run in continuous integration on every push. |
| R-NFR-10 | **Language:** English only in v1. Keep every visible string in one place so translations can be added later. |

## 9. Project structure, rules and milestones

### Structure

```
lib/
  main.dart
  app/            theme tokens, palettes, routing, orientation guard
  core/           pure Dart, no Flutter imports
    engine/       tokenizer, evaluator, percent rules, errors
    format/       Indian grouping, decimal cut-off, amount in words
    storage/      settings, memories, session, drift database
  features/
    calculator/   display, keypad, mode switch, session notifier
    memory/       STO, slots, dialogs
    history/
    gst/
    emi/
    converters/   units, currency
    voice/        speech wrapper, phrase parser
    ads/          flag, consent, banner
    settings/
test/             unit and widget tests, mirrors lib/
integration_test/
android/          manifest, widget provider (Kotlin)
```

### Rules for the coding tool

1. Follow this document. If something is unclear or missing, stop and ask. Do not invent behaviour.
2. Keep `core/` free of Flutter imports, and use `Decimal` for every number there.
3. Write the tests for a requirement before or together with the code. Name tests after the requirement ID.
4. Use only the packages listed in section 1. Ask before adding another.
5. Keep every colour in the theme tokens and every visible string in one strings file.
6. Keep widgets small. Put logic in notifiers and `core/`, not in `build` methods.
7. Never hard-code ad unit IDs in code that runs in release builds. Read them from `--dart-define`.
8. After each milestone run `flutter analyze` and `flutter test`, fix everything, then commit with the milestone number.
9. Do not change the UI sizes or colours in section 2 without asking.

### Milestones

Finish and test each milestone before starting the next.

| # | Milestone | Done when |
| --- | --- | --- |
| M1 | Project, packages, folders, CI workflow | App runs on a phone; CI is green |
| M2 | Formatter and words | Tests for R-FMT and R-WORD pass |
| M3 | Engine | Tests for R-CALC and R-ERR pass, including a fuzz test of random key sequences |
| M4 | Theme, palettes, fonts | Light, dark and all five palettes switch on a test screen |
| M5 | Main screen, Basic mode | Matches section 2, keys work, pressed state, backspace key and swipe |
| M6 | Session and rotation | R-SESS and R-MODE tests pass; landscape layout matches section 2 |
| M7 | Advanced mode and memory | All R-MEM tests pass; 5 or 10 slots shown |
| M8 | Settings | Every setting persists and applies at once |
| M9 | History | All R-HIST tests pass |
| M10 | GST, EMI and unit converter | Examples in section 5 give the stated results |
| M11 | Currency converter | Parses a saved sample; works offline from cache |
| M12 | Voice input | Phrase tests pass; permission asked only on first tap |
| M13 | Ads and consent | Test ads show with the flag on; nothing starts with it off |
| M14 | Widget | Shortcut widget opens the app |
| M15 | Hardening and release | Acceptance tests in section 10 pass on a physical phone; signed `.aab` built |

## 10. Acceptance tests

Every row must pass as an automated test. Rows marked **Device** must also pass by hand on a physical Android phone before release.

### Calculation and formatting

| ID | Steps | Expected |
| --- | --- | --- |
| T-01 | `2 + 3 × 4 =` | 14 |
| T-02 | `5 + × 3 =` (second operator replaces the first) | 15 |
| T-03 | `200 + 10% =` | 220 |
| T-04 | `200 × 10% =` | 20 |
| T-05 | `100 + 50 + 10% =` | 165 |
| T-06 | `50 %` | 0.5 |
| T-07 | `0.1 + 0.2 =` | 0.3 |
| T-08 | `1000 ÷ 3 =` | 333.33333333 |
| T-09 | `5 ÷ 0 =` | “Cannot divide by zero” |
| T-10 | `999999999999999 × 10 =` | “Number too large” |
| T-11 | Type `12345678` | Shows `1,23,45,678` while typing |
| T-12 | Type a 16th integer digit, or a 9th decimal digit | Ignored |
| T-13 | `5 +/−` | −5 |
| T-14 | Type `.` first | `0.` |
| T-15 | Result 150000.75 | Shows `1,50,000` |
| T-16 | Result −150000.75 | Shows `−1,50,000` |
| T-17 | Result 99999.999 | Shows `99,999.999` |
| T-18 | `150000.75 × 2 =` | Shows `3,00,001`, not `3,00,000` (full precision is kept) |
| T-19 | Result 100000 and 10000000 | `1,00,000` and `1,00,00,000` |
| T-20 | Result 121513000 | Words line: “12 Crore, 15 Lakh, 13 Thousand” |
| T-21 | Result 10500 | Words line: “10 Thousand, 500” |
| T-22 | Result 0.5 or an error | No words line |
| T-23 | Backspace after typing `123` | `12`; after `=` it clears the display |
| T-24 | Swipe across the display | Same as backspace |
| T-25 | 10,000 random key sequences | No exception |

### Modes, memory and rotation

| ID | Steps | Expected |
| --- | --- | --- |
| T-30 | Type `12 + 5`, switch Basic to Advanced and back | Expression unchanged |
| T-31 | Type `12 + 5`, rotate to landscape | Advanced mode, expression unchanged |
| T-32 | Then rotate back to portrait | Still Advanced, expression unchanged |
| T-33 | Store 5000 in M1, restart the app | M1 still shows 5,000 |
| T-34 | `M1 × 2 + 500 =` | 10,500, with `M1 × 2 + 500` on the expression line |
| T-35 | Store into a filled slot | Replace confirmation appears |
| T-36 | `5 + 3` then `STO` then M2 | M2 holds 8 |
| T-37 | Long-press a filled slot | Slot clears |
| T-38 | Fewer than 5 slots filled | 5 slots shown, in portrait and landscape |
| T-39 | Fill a fifth slot | All 10 slots shown |
| T-40 | Type `12 + 5`, force-stop and reopen the app (Device) | Same expression shown |

### Tools

| ID | Steps | Expected |
| --- | --- | --- |
| T-50 | GST: ₹1,000 with +GST at 18% | Base 1,000.00, GST 180.00, total 1,180.00 |
| T-51 | GST: ₹1,180 with −GST at 18% | Base 1,000.00, GST 180.00 |
| T-52 | EMI: ₹10,00,000, 8.5%, 20 years | EMI within ₹1 of 8,678 |
| T-53 | EMI with rate 0 | EMI = principal / months |
| T-54 | 1 km to miles | 0.62137119 |
| T-55 | 100 °C to °F | 212 |
| T-56 | 1 quintal to kg | 100 |
| T-57 | Currency with saved rates, airplane mode (Device) | Converts, shows “Rates updated” time |
| T-58 | Currency with no saved rates, airplane mode (Device) | Shows the “Connect to the internet once” message |
| T-59 | History: do 3 calculations, tap the oldest, edit, press `=` | 4 entries; the original is unchanged |
| T-60 | History: add 501 entries | Only the newest 500 remain |
| T-61 | Voice: “twelve lakh plus five thousand” | Tokens `12,00,000 + 5,000` |
| T-62 | Voice permission (Device) | Asked on the first mic tap only |

### Quality

| ID | Steps | Expected |
| --- | --- | --- |
| T-70 | Release build cold start on a mid-range phone (Device) | Under 1 second |
| T-71 | TalkBack on (Device) | Every control has a label; all targets are 48 dp or larger |
| T-72 | System font at 130% (Device) | No clipped or overflowing text |
| T-73 | Switch each palette in light and dark | Every screen repaints; contrast is 4.5:1 or better |
| T-74 | `adsEnabled` false | No ad SDK call and no slot; true shows a test banner after consent |

## 11. Assumptions and open decisions

### Assumptions made in this document

- Backspace is a visible key on the expression row, plus a swipe on the display. The design has no separate clear-entry key.
- The keypad has a `00` key, not `000`.
- There is no live preview line. The result row shows the number being typed, then the result after `=`.
- Pressing `=` twice does not repeat the last operation.
- On a cold start the mode is the Default mode setting. The saved expression is restored.
- Tools show money with 2 decimals, rounded half up. The 1,00,000 decimal cut-off applies only to the calculator.
- The GST screen also shows the CGST and SGST halves.
- Unit lists and the popular currency list in section 5 are the starting set.
- The four colour palettes other than Teal derive their tokens from their accent colour and need a visual check.
- English only.

### Open: needs your answer

| # | Decision | Suggestion | Decision |
| --- | --- | --- | --- |
| 1 | Final app name | Replace the working name “Rupee Calc” everywhere, including the manifest label | Open |
| 2 | Does the ad slot ship on in v1? | Build it, ship with `adsEnabled` false, turn on after the first release is stable | Open |
| 3 | Where do History, Tools and voice open from? | History icon at the top right of the display; a Tools icon in the header beside Settings; the microphone beside the backspace key. These need mock-ups before M9 | Open |
| 4 | Personal or organisation Google Play account | Decides whether the 12-tester, 14-day closed test applies | Personal account. The 12-tester, 14-day closed test applies |
| 5 | Android application ID, for example `in.yourname.rupeecalc` | Choose once. It cannot be changed after publishing | in.terminalpoint.rupeecalc |
| 6 | Where to host the privacy policy page | Required by Google Play because of the microphone, network and ads | https://www.terminalpoint.in/privacy |
| 7 | Fallback if the Frankfurter service is unavailable | Keep showing saved rates; consider a second provider later | Left open for now. The rates provider is configurable in code |
| 8 | Show a hint, or add a setting, for paise hidden above ₹1,00,000 | Not in v1; decide after feedback | Not in v1 |
| 9 | Backspace key size | Make it 48 × 48 dp or larger to meet touch-target rules | 48 × 48 dp or larger |

### Not in v1

iOS release, a home screen widget with working keys, regional units such as bigha, languages other than English, scientific functions, cloud backup and accounts.
