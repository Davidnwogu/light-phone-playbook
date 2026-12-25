# LightOS design conventions

Light reviews submitted tools for fit with LightOS, and users expect tools to feel like the
built-in ones. Find the built-in tool closest to yours (podcasts, music, notes) and copy its
layout before inventing one. Verified on SDK v0.2.3–v0.2.7 UI kit.

## Screens

- No back button on a tool's first screen: built-in tools leave through the phone's home
  button, so a back arrow there reads as non-standard (light-cost-time, 2026-12-11). Sub-screens
  keep theirs.
- Use `LightTopBar` (left and right `LightBarButton`, centre text; there is a fine variant),
  not big `Title`-size headings. Giant headings took a third of the screen in light-audible's
  first version.
- Put actions (refresh, search) in the top or bottom bar, not as list rows; a "Refresh" row
  reads like content.
- `LightBottomBar`: at most 5 items, or at most 3 if any item is text.
- Clip scrolled lists below the top bar so they never draw over it or over a search underline.
- Status ("Connecting…", "Can't reach the server.") as one small line under the top bar, with
  cached content still usable. No pull-to-refresh in the kit.
- Dim unavailable controls with `LightBarButton(enabled = false)`; the kit draws them lighter.
- Text entry: `LightTextField` plus `LightTextInputEditor` (see the SDK's `examples/ui-demo`).
  `LightTextField` only *displays* a value and takes an `onClick`; the editor is a full-screen
  keyboard (external keyboard app or embedded) with Submit, hiding the tool's screen while typing
  (verified v0.4.2, 2026-12-10, light-cost-time). So nothing can update "as you type" next to the
  field: for live results (a calculator) build an on-screen pad from `LightText` + `lightClickable`.
- `LightTextField` draws its `placeholder` in the same size and colour as a real value (v0.4.2,
  LP3, 2026-12-23, light-cost-time). An example such as "80" looks already entered, so a disabled
  Save seems broken. Use a neutral placeholder ("0") and say on screen what is still missing.
- On the phone the editor hands off to the LightOS keyboard app (`LocalExternalTextEntry`). Its
  numbers layer shows a down arrow (back to letters) where Submit sits; the tool can't change
  that or open on the numbers layer (`TextEntryRequest` has no such option, v0.4.2). For
  number-only entry where Submit must stay visible, use your own pad screen instead.
- Long text gets cut off in both the keyboard app and the SDK's editor: neither scrolls (read at
  v0.4.7 and light-keyboard `a553320`, 2026-12-23). For long text, embed the keyboard in your own
  screen: `LightEmbeddedLp3Keyboard` with an `EnQwertyLp3KeyboardViewModel` over a
  `TextFieldKeyboardCallback` and a `TextFieldState` (verified v0.4.4, LP3, 2026-12-23,
  light-git-inbox). Its `editor` package is self-contained and can be copied. Costs: the tool
  doesn't get features Light adds to the keyboard app (copy, paste and clear since 2026-12-10),
  and a system back would leave the screen with the typed text; on the LP3 it did nothing.
- `LightEmbeddedLp3Keyboard` takes an `overlay` drawn in place of the keys, at the same height; it
  hides the `bottomBar` and shows a ⌄ that calls `onOverlayDismissed`. Pass both only while it is
  open, or the symbol pages' own ⌄ stops working. Whatever appears under a closing overlay catches
  the second tap of a double tap (it typed a key, and ⌄ hit SAVE), so ignore taps for about 300 ms.
  Call `cancelHeldKeys()` on opening (verified v0.4.4, 2026-12-24, light-git-pipeline).
- Clipboard: Compose's `LocalClipboard` with `ClipData.newPlainText` passes the SDK's build checks
  and works on the LP3 (verified v0.4.4, 2026-12-24, light-git-pipeline). The SDK has no clipboard
  API of its own (searched v0.4.8). LightOS shows a popup at the bottom left for a few seconds
  after a copy. Light's own Notes doesn't exchange text with it in either direction, so it seems to
  keep its own clipboard. Copying between two tools is untested.
- Dictation (voice key) is off in tools by default (verified v0.4.4, 2026-12-13). LightOS keeps
  a system keyboard setting for showing the voice key (`keyboardShowVoice`, shared with the
  keyboard app), but `rememberKeyboardOptions(allowDictationKey = false)` in
  `sdk/client/.../LightKeyboardManager.kt` strips it unless the tool opts in, and the embedded
  fallback `defaultKeyboardOptions()` in `LightTextInputEditor.kt` hard-codes
  `displayVoice = false`. Both cite "dictation not available in LP3 keyboard as of 0.0.19";
  the SDK pins `light-keyboard` v0.0.21. Users see the key in the built-in Notes and Messages
  only. Untested: whether passing `allowDictationKey = true` makes the external keyboard app
  show a working voice key in a tool.
- No speech-to-text API in the SDK and none on the dependency allow-list (v0.4.4). For voice
  input, record with `LightAudioRecorder` (needs `RECORD_AUDIO`) and transcribe off the phone.

## Make the main jobs one tap from launch

Ask the user how they open the tool. In light-audible, resuming and picking a book were equally
common, so the Library opens first with a pinned now-playing bar (title · chapter plus
play/pause) at the bottom. Resume is one tap; a new book is two.

## Audio player (podcast-style)

Top to bottom, centred except back: back at top-left, bold title, current item line (status
there while loading or failing), secondary info line, `LightTouchableProgressBar` (drag to
seek), controls row `SKIP_BACKWARD_FIFTEEN` / `PLAY`·`PAUSE` / `SKIP_FORWARD_FIFTEEN`, position.
Secondary actions (list, download, speed) in the bottom bar.

- Skips are **15 s**, matching the kit's icons and the LightOS lock screen.
- Show the current chapter or track; put the full list behind a list button rather than
  duplicating it across screens.

## Icons

`LightIcons` includes PLAY, PAUSE, SKIP_BACKWARD_FIFTEEN, SKIP_FORWARD_FIFTEEN, REWIND,
FAST_FORWARD, LIST, SEARCH, REFRESH, DOWNLOAD_ARROW, DOWNLOADED_ARROW, BACK and more. Check
`sdk/ui/.../LightIcons.kt` at your tag.

## Reviewing a design

The SDK's `examples/audio-demo` PlayerScreen shows the top bar + scroll + bottom icon bar
pattern. A visual mock-up in the brainstorming companion helped settle layouts before coding.
Check every screen on the emulator and then on the device, because the small screen changes
how text wraps (a now-playing title cut to a few letters only showed up on screen).
