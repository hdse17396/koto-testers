# Brief: KOTO (film camera simulator, iOS) – first session and the PRO decision

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Then read briefs/improve.md: its walkthrough steps, improvement list and extra
`findings.json` fields all apply too. This brief only adds what is specific to KOTO.

## About this test environment (not bugs)
- The iOS Simulator has no camera. KOTO shows a generated colourful demo scene in
  the viewfinder instead. Treat that scene as the real view: shooting, developing
  and saving still work on it.
- Never buy anything and never sign in to an Apple Account. If you tap a purchase
  or trial button and an Apple sign-in or payment sheet appears, take a screenshot,
  dismiss it, and write down that you WOULD have pressed it (or not) and why.
- This is a test build: the paywall shows the real plans and prices (yearly with a
  free trial, and monthly), but the buy button is intentionally inactive. That is
  NOT a bug: do not report it. Judge the paywall as if the button worked, and write
  whether you would have pressed it. If the paywall instead says 「暫時無法載入方案」,
  report it once as "Plans did not load", severity major.
- The darkroom may make you wait before photos are developed. Waiting counts as
  part of the experience: say how it felt, do not wait more than 2 minutes.

## What matters most to the team
Nobody has paid for KOTO PRO yet. Besides your goal, pay close attention to:
1. The first 60 seconds: did you understand what to do, and how long until your
   first developed photo?
2. Every paywall you see: when it appeared, what you were doing, what you
   understood PRO gives you, the prices and trial you saw, and whether it felt
   pushy, confusing or fair.
3. Locked items (cameras, films, frames, video cameras, instant develop,
   watermark): could you tell they were locked BEFORE you tried them?

## New in this build: the shooting screen
The shooting screen was redesigned to work like a real camera. Please also judge it:
- Top: camera name + film (tap to change), frame counter, front/back lens, gallery.
- Right edge: a thin rail (camera / film / frame drawer, import, 寫真館, camera guide, settings).
- Panel under the viewfinder: histogram, ISO, aperture, shutter speed and an exposure scale.
  Tap it for 拍攝設定; drag it sideways for exposure compensation; double-tap to reset.
- Row of settings: white balance / film filters, AF, metering, drive (bracketing), flash, timer.
- Bottom corners: shutter-speed dial (left) and aperture dial (right); tap one to open a big dial
  and turn it. P / A / S / M sit on an arc under the shutter. Holding the shutter locks exposure (AE-L).
- Fully automatic cameras (compacts, instants) show AUTO and stay in P.
Try at least: change camera and film from the drawer, switch P/A/S/M, turn a dial, shoot one photo.
Add to findings.json: `"shooting_screen": {"understood_in_seconds": 20, "found_film_change": true,
"used_dials": true, "felt_like_a_real_camera": "yes|partly|no", "most_confusing": "...", "best_detail": "..."}`

## Report language
Write report.md, the persona's opinion and every improvement in Traditional
Chinese (繁體中文). Keep JSON keys in English.

## Extra field in findings.json
Add next to the other fields:
`"paywall": {"times_seen": 2, "first_seen_after_actions": 5, "first_seen_during": "...", "understood_value": "...", "prices_seen": "...", "would_start_trial": "yes|maybe|no", "main_reason": "..."}`

Budget: about 40 actions this time (instead of 30), then write the report.
