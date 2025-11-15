SpeechConditionsDemo — MIT App Inventor tutorial

Goal
- Expand the basic speech recognition demo to include TextToSpeech and parsing multiple commands.

Designer (components to add)
- Button: rename `btnSpeak`, Text = "Speak"
- Label: rename `lblResult`, Text = "Waiting...", increase FontSize
- TextBox (optional): rename `txtNumber`, Hint = "Type a number"
- Button (optional): rename `btnCheckNumber`, Text = "Check Number"
- Non-visible: `SpeechRecognizer1` (Sensors)
- Non-visible: `TextToSpeech1` (Media)

Blocks: High-level flow
1) Start speech capture
- when `btnSpeak.Click`
  - call `SpeechRecognizer1.GetText`

2) Handle recognition
- when `SpeechRecognizer1.GotText (text)`
  - set `spoken` to `trim(toLowerCase(text))`
  - call a procedure `HandleSpokenText` with `spoken`

3) `HandleSpokenText(spoken)` (procedure body)
- if `contains?(spoken, "hello")` then
    - set `lblResult.Text` to "Hi there!"
    - call `TextToSpeech1.Speak` with "Hi there!"
  else if `contains?(spoken, "goodbye")` then
    - set `lblResult.Text` to "Goodbye!"
    - call `TextToSpeech1.Speak` with "Goodbye!"
  else if `contains?(spoken, "time")` then
    - set `lblResult.Text` to `join("The time is ", call Clock1.Now)` (add Clock component if you want real time)
    - call `TextToSpeech1.Speak` with same text
  else if `contains?(spoken, "set volume to ")` then
    - extract trailing number (see number extraction below)
    - set `lblResult.Text` to `join("Setting volume to ", volume)`
    - call `TextToSpeech1.Speak` with `join("Setting volume to ", volume)`
  else if `contains?(spoken, "turn on") or contains?(spoken, "turn off")` then
    - determine target and state, update `lblResult.Text`
    - call `TextToSpeech1.Speak` with confirmation
  else
    - set `lblResult.Text` to "I didn't understand. Try 'hello' or 'goodbye' or 'set volume to 5'."
    - call `TextToSpeech1.Speak` with same text

Parsing and extracting numbers (recommended pattern)
- To safely get a number after a phrase like "set volume to 7":
  - set `phrase` = "set volume to "
  - set `startIndex` = `index in text` (spoken, phrase)
  - if `startIndex` > 0 then
      - set `numText` = `segment text` (spoken, startIndex + length(phrase), length(spoken))
      - set `numText` = `trim(numText)`
      - optionally, remove non-digit chars: use `replace all` to strip non-digits (limited in App Inventor)
      - set `volume` = `text to number(numText)` (converts numeric text to a number)
- Note: App Inventor text functions are 1-based; `index in text` returns 1..n or 0 when not found. Use `length of` to compute offsets.

Better command parsing using word lists
- Split spoken into words: `words = split at (spoken, " ")`
- Look at `select list item` (words, 1) to detect verbs such as "set", "turn" etc.
- Example: if first word = "set" and second word = "volume" and third word = "to" then the fourth word is the number.

Example: Blocks pseudo-code you can reproduce in the Blocks editor
- when `btnSpeak.Click`
  - call `SpeechRecognizer1.GetText`

- when `SpeechRecognizer1.GotText(text)`
  - set `spoken` to `trim(toLowerCase(text))`
  - call `HandleSpokenText` with `spoken`

- procedure `HandleSpokenText(spoken)`
  - if `contains?(spoken, "hello")`
      - set `lblResult.Text` to "Hi there!"
      - call `TextToSpeech1.Speak` with "Hi there!"
  - else if `contains?(spoken, "goodbye")`
      - set `lblResult.Text` to "Goodbye!"
      - call `TextToSpeech1.Speak` with "Goodbye!"
  - else if `contains?(spoken, "set volume to ")`
      - set `phrase` to "set volume to "
      - set `i` to `index in text` (spoken, phrase)
      - if `i > 0` then
          - set `numText` to `segment text` (spoken, i + length(phrase), length(spoken))
          - set `numText` to `trim(numText)`
          - set `vol` to `text to number(numText)`
          - if `vol` is a number then
              - set `lblResult.Text` to `join("Volume: ", vol)`
              - call `TextToSpeech1.Speak` with `join("Setting volume to ", vol)`
          - else
              - set `lblResult.Text` to "Couldn't parse number."
  - else
      - set `lblResult.Text` to `join("Heard: ", spoken)`
      - call `TextToSpeech1.Speak` with "I didn't understand that"

Testing tips
- Use AI2 Companion for quick tests: `Connect -> AI Companion` and scan QR.
- Use clear, single commands for initial tests: "Hello", "Goodbye", "Set volume to 7".
- If recognition is off, temporarily display the raw `text` returned from `GotText` in `lblResult` to inspect it.
- Ensure microphone permission is allowed on device.

Advanced ideas
- Add a `Clock` component and show current time when user asks "what time is it".
- Keep a list of allowed commands and show them on the UI.
- Add a tiny state machine if you want multi-step dialogs (e.g., "What do you want to set?" then wait for reply).

Files in this folder
- `SpeechConditionsDemo_README.md` (this file)

If you want I can:
- Create step-by-step block images (I can produce a simple PNG set) — tell me whether you want images for Designer or Blocks or both.
- Prepare a downloadable `.aia` project file you can import into MIT App Inventor (I can generate the project structure and a simple XML representation if you want).  

What would you like next? Options:
1) Produce block screenshots (PNG) for each Blocks group.
2) Generate a ready-to-import `.aia` archive for this example.
3) Walk through live testing steps and the exact phrases to try.
4) Something else (describe).