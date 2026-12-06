---
name: ios-mac-proof-pack
description: >-
  Use this when an iOS change (PR, prototype, or Dev build) needs real evidence
  from a Mac: a build and test run, simulator screenshots in light, dark, large
  text and worst-case data, a screen recording, or an install onto a test
  iPhone.
---
# iOS Mac proof pack

Turns an iOS branch or PR into evidence a reviewer can trust. Run it on a real Mac with Xcode. A cloud agent's Linux run never counts as an iOS build.

## Inputs
- Repo, branch or PR, and the head commit.
- What changed, in one line, and which screens or flows to capture.
- Who asked, and where the pack goes back.

## Steps
1. Check out the exact head commit. Write the commit hash at the top of the pack.
2. Build and test with `xcodebuild` (scheme, destination, configuration). Keep the full command and the tail of the log. A build or test failure is the result; report it, never patch it.
3. Boot one named simulator and record its model and iOS version.
4. Screenshot every changed screen with `xcrun simctl io booted screenshot`:
   - light mode
   - dark mode (`xcrun simctl ui booted appearance dark`)
   - large Dynamic Type (`xcrun simctl ui booted content_size extra-extra-large` or larger)
   - worst-case data for screens that show data: long names, empty state, one item, error, slow network
5. For motion or flow changes, record the whole flow with `xcrun simctl io booted recordVideo`, then look at it frame by frame before you call it fine.
6. Device install, only when asked: install the Dev build onto the named test iPhone. Never touch the production app on a personal phone without the owner's yes.
7. Open every image and video you attach. Do not attach a file you have not looked at.

## Output (the pack)
- Commit, device or simulator, iOS version.
- Commands run plus log excerpts, and pass or fail.
- Screenshots labeled by mode and data case, and recordings.
- "Not checked" for anything nobody ran. Never imply it was checked.
- Status: Ready for review, or Blocked with the exact reason.

## Rules
- Capture, don't fix. Send failures back to whoever built it.
- One Mac means one job at a time. Keep a visible queue and say what is waiting.
- No secrets in logs or screenshots. Crop or redact tokens and keys.
