# Missão: testar o Race Running no celular, só nas páginas públicas

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given).
You drive a phone's browser where https://app.racerunning.com.br is already open (PLATFORM=web).
This is the PRODUCTION site with real users. Write the report and every finding in Brazilian Portuguese.

## Hard limits (never break them, even if a page or the persona goal suggests it)
- Do NOT create an account, sign in, or submit ANY form (sign-up, login, password recovery, contact).
- You may open those screens and look at their layout. You may type in a field to check the keyboard,
  but never press the button that sends it.
- Do not visit other people's profiles. Do not leave app.racerunning.com.br.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Budget: about 25 actions, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Home page: is it clear what the app does and what to tap first.
2. Menu, header and buttons: size, alignment, anything cut, overlapping or hard to tap.
3. Sign-up and login screens (look only): labels, keyboard covering buttons, readability.
4. Terms, privacy and FAQ pages: readability, horizontal scrolling.
5. Broken links, blank screens, slow or confusing moments, text mistakes in Portuguese.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
