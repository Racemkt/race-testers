# Missão: testar a área logada do Race Running no celular

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given).
You drive a phone browser on https://app.racerunning.com.br (PLATFORM=web). This is the PRODUCTION app.
Write the report and every finding in Brazilian Portuguese. Ignore the persona goal about creating an account.

## Sign in
Open the login screen ("Entrar"), read test_account.md and sign in with e-mail and password.
Never use Google, never create an account, never write the password or e-mail in any file under results/.
If sign-in fails twice, report it and stop.

## Hard limits (never break them)
- Only use the test account. Do NOT change e-mail, password or profile privacy, do NOT delete the account,
  do NOT connect or authorize Strava, Garmin or any external service, do NOT send messages or share links.
- You may add ONE fictitious race whose name starts with "TESTE" and one expense on it, and delete only those.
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
- Budget: about 35 actions, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Home dashboard, header, menu (open, close, every section, "Utilidades", bottom area).
2. Minhas provas, Meus gastos, Minha temporada, Calendário Race, Checklist, Conquistas, Calculadora de ritmo, Perfil (look only).
3. Forms: add the TESTE race, keyboard and buttons, error messages, then delete it.
4. Small text, small touch targets, cut or overlapping content, horizontal scrolling, empty states, slow screens.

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
