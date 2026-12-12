# EZ Sign Writer — project handoff

## Goal
Streamline writing finished signs from ChatGPT to Robert's Santek EZ Sign 4.2-inch batteryless NFC e-paper display. Piglet (always-on Mac with Xcode) is the intended development host; Robert's iPhone is the eventual native app destination.

## Existing working workflow
Generate PNG at 400×300 landscape or 300×400 portrait, exact RGB black #000000, white #FFFFFF, red #FF0000, yellow #FFFF00; no dithering. Display actual PNG in chat. Archive in Google Drive Documents/EZ Sign (folder ID 1ETJhiNgFtTWD2UwTB8MQRI2SaPhOv8eb, shared by link). Install link https://rharder.github.io/ez-sign-launcher/?id=DRIVE_FILE_ID launches Apple Shortcut Save EZ Sign via HTTPS gateway. Shortcut downloads image, saves to Photos album EZ Sign, opens EZ Sign NFC. Preserve this working path.
Launcher repository: https://github.com/rharder/ez-sign-launcher

## Manufacturer app findings
Main screen: 4.2 Inch 4 Color. Select Position screen has Quick Multi-Image Transfer switch; enabled on iPhone. Tap landscape or portrait to bypass editor. Preview screen has Add (n/20), Delete, selectable numbered thumbnails, Rotate, Save image, Upload. App retained previously loaded Dad Joke image; new images are not automatically imported. Adding Welcome produced two thumbnails; tapping Welcome changed top preview and selection outline. Whether Upload advances queue or retains images after successful write remains untested. Leave NDEF Erase and Write NDEF off. Share Sheet EZ Sign Album was an old user-created Shortcut, not manufacturer integration. No confirmed direct import URL scheme or App Intent. Investigate these before paying for developer membership.

## Native app
Fork https://github.com/rharder/ez-sign-writer from https://github.com/niw/EPaperNFCSwift, MIT. Existing Xcode demo Applications/EPaperNFCDemo.xcodeproj supports fourPointTwoInchBlackWhiteYellowRed, device detection, photo processing, NFC progress and refresh monitoring. No app source changes made yet. See EZ-SIGN-SETUP.md. Protocol reference https://gist.github.com/niw/3885b22d502bb1e145984d41568f202d. Exact Santek hardware compatibility not tested. Earlier discussion identified ISO 14443-A / ISO 7816 APDU, 2-bit pixels, LZO compression; verify against upstream source before implementing. Preserve license.
Robert has Xcode but free Apple developer account; paid NFC capability is a blocker for native iPhone deployment. Do not enroll or purchase without approval.
Desired app: direct Drive image ID import, exact palette preservation, automatic orientation, preview, one-tap NFC write, later App Intents. Keep existing launcher unchanged until tested.

## Hardware alternatives
Robert has several ESP32 boards/accessories, no known NFC module, no USB NFC reader, no Android phone/tablet (Echo Show not useful for this). Look for PN532 or ST25R3916; RC522 less suitable for ISO 14443-4. Verify RF power and protocol support before purchasing. Manufacturer reportedly recommends Sony PaSoRi RC-S300; verify exact compatibility and SDK access. Potential ESP32 Wi-Fi writing station or USB reader on Piglet with Python service. Do not assume either works until tested.

## References
https://www.santekshop.com/pages/sdk
https://www.santekshop.com/pages/faqs
https://device.report/m/62726da09c6e769f85aced982b569296e8a8c36f940a2b9e6c6d66b41e2e640e
https://apps.apple.com/us/app/ez-sign-tm-nfc/id6751824926

## Next steps
1. Clone/open repository as a Codex project on Piglet.
2. Test Quick Transfer upload behavior and persistence; check Shortcuts actions and direct import support.
3. Inspect ESP32 accessories.
4. Decide native app versus hardware station versus improved manufacturer app workflow.
5. Keep project notes updated across devices.

This handoff records conversation findings, not independently verified hardware tests. No local Piglet files were changed by this commit.
