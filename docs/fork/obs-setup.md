# OBS setup

How to record with OBS so the prompter overlay is not in the video.

**Status (2026-12-18): capture test not run yet.** The facts in section 1 were read from this Mac. Section 3 is the test Matt runs; section 4 holds the results and is empty until he does. Do not treat section 2 as confirmed.

## 1. This Mac, as found

| Item | Value |
|---|---|
| macOS | 27.3 |
| OBS | 33.0.3 (updated from 32.2.1 on 2026-12-19; 32.2.1 crashes at launch on macOS 27.2 and later) |
| FL Studio | FL Studio 2024 (`com.image-line.flstudio`) |
| obs-websocket | Off. Port 4455, authentication on. |
| Recording format | MKV in every OBS profile |

How the overlay asks to be hidden (`Textream/Textream/NotchOverlayController.swift`, upstream `46d4c9f`):

- Every overlay panel is at window level `.screenSaver`.
- Each sets `sharingType = .none` when "Hide from screen share" is on, `.readOnly` when it is off (lines 280, 327, 361, 400). The setting defaults to on (`NotchSettings.swift:567`).
- The external-display panel (`ExternalDisplayController.swift`) does not set `sharingType` at all.

What the existing scene collections capture (macOS Screen Capture sources):

| Scene collection | Capture type |
|---|---|
| Faturoti_Talking_Head | Application: FL Studio |
| Faturoti_Short_Form | Application: FL Studio |
| Faturoti__Horizontal, Faturoti__Horizontal_v2 | Window |
| Faturoti__Full_Livestream_System (and Aligned, v2, v3) | Window |
| Faturoti__Twitch_Horizontal | Application: FL Studio, **plus a Display capture** |
| Untitled | Application: FL Studio, **plus a Display capture** |

## 2. What to expect (not yet confirmed here)

- **Display capture** records everything drawn on the display. On macOS 15 and later `sharingType = .none` does not keep a window out of ScreenCaptureKit, so the overlay is expected to appear whether the toggle is on or off.
- **Application capture of FL Studio** and **window capture of an FL Studio window** record only FL Studio's own windows. The overlay belongs to a different app, so it is expected to stay out.

If the test agrees, the rule is: record from a scene that uses application or window capture, never display capture. Talking Head and Short Form already do. Twitch Horizontal and Untitled would need their display source removed or hidden while the prompter is up.

## 3. Manual test

1. Build and open the unmodified Mac app from the repo root:

   ```bash
   xcodebuild -project Textream/Textream.xcodeproj -scheme Textream -configuration Debug -derivedDataPath Textream/build/dd CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= build && open Textream/build/dd/Build/Products/Debug/Textream.app
   ```

2. Paste a few lines of text and start the prompt so the notch overlay is on screen. Leave "Hide from screen share" on (the default).
3. Open FL Studio, then OBS.
4. **Test A, display capture.** Switch to the "Untitled" scene collection (it has a Display source) or add a macOS Screen Capture source set to Display. Is the overlay in the OBS preview? Record five seconds and check the file as well.
5. **Test B, application capture.** Switch to "Faturoti_Talking_Head". Is the overlay in the preview? Record five seconds and check the file.
6. **Test C, window capture.** Switch to "Faturoti__Horizontal_v2". Same check.
7. **Test D, the toggle.** In the prompter's settings turn "Hide from screen share" off, restart the prompt, and repeat Test A. This shows whether the flag does anything on macOS 27.3.
8. Tell Claude the four answers. They go in section 4.

## 4. Results

| Test | Capture | Toggle | Overlay in preview | Overlay in recorded file |
|---|---|---|---|---|
| A | Display | on | pending | pending |
| B | Application: FL Studio | on | pending | pending |
| C | Window | on | pending | pending |
| D | Display | off | pending | pending |

## 5. Needed later, not now

- **F-041 (Phase 6)** needs obs-websocket switched on: OBS, Tools, WebSocket Server Settings, Enable WebSocket server. Keep authentication on. The password goes into the app's settings and is stored in the Keychain.
- **F-042 (P1)** uses `CreateRecordChapter`, which needs OBS 30.2 or later (33.0.3 is fine) and the Hybrid MP4 recording format. Every profile records MKV today, so the profile used with the prompter would have to change to Hybrid MP4.
