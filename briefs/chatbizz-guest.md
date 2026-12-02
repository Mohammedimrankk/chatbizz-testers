# Mission: test ChatBizz as a guest who hasn't signed up yet

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where ChatBizz is already installed and open.
ChatBizz is a chat app with a local shop marketplace in India: people chat, and
order groceries and other products from nearby shops.
Goal: find bugs, crashes and confusing moments in what a person can do **before
signing up**, and report them precisely and verifiably.

## IMPORTANT: this app talks to the LIVE service with real users and shops
Stay inside these limits for the whole test. Breaking one is worse than any bug you could find.
- **Never request a login code.** You may type a phone number to check the screen, but never
  tap the button that sends the code (Continue / Next / Send code / Verify). A real number
  would get a real SMS.
- **Never log in or sign up**, by phone or e-mail. Don't type any password.
- **Never contact a shop:** no chat, no call, no WhatsApp or phone links, no "send list",
  no reviews, no reports.
- **Never pay or check out.** Adding to the cart is fine; when checkout asks you to
  sign in, that's the end of that path.
- Don't open links that leave the app (maps, phone dialer, browser) more than once
  to check they open; then come straight back.
- If the app ever shows you as signed in, stop and write that as a blocker finding.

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

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- Permission prompts (location, notifications): answer the way your persona would. Try
  "Don't allow" at least once if your persona is cautious, and check the app still works.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real
  user would: change ONE thing at a time (scroll, go back, another button) until you get through.
- Budget: about 30 actions, then write the report. Stop earlier only if the app crashes
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. **First launch:** the Welcome screen, what it says and whether it's clear. Tap
   "Agree and continue" only to look at the phone-number screen. Type a number to check the
   field and keyboard, then go back **without** sending a code.
2. **"Browse shops without an account":** the shop list (search, distance or order, empty
   or loading states, slow network if your persona has one).
3. **A shop's page:** products, categories, photos (swipe the gallery), sizes and prices,
   product details sheet, shop info, map or address.
4. **Cart as a guest:** add and remove items and change quantities. Check that the total is
   right, then open checkout and confirm it asks you to sign in. Stop there.
5. **Layout on THIS device:** cut text, overlapping prices, buttons hidden by the keyboard,
   notch or home bar, large text sizes, dark mode contrast, right-to-left if your language
   needs it. ChatBizz is in English, so check that it still makes sense for your persona.
6. **Accessibility:** when `screen.py` ends with an `accessibility check` line, look at
   those controls. Report each kind once, minor unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they sign up? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Shop list", "screens": ["05", "06"]}]}`
