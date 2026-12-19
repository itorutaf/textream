# Teleprompter fork brief

Fork of Textream for Matt. Mac and iPhone. Personal tool first, built so it can feed his recording and editing setup.

- Date: 2026-12-18
- Upstream: https://github.com/f/textream (MIT), commit `46d4c9f` (2026-11-30)
- Builder: Claude Code on Matt's Mac
- Name: **Offbook** (chosen by Matt, 2026-12-18). Personal use only under this name; see the naming note in section 4.

## 1. What this is

A notch teleprompter that keeps Matt's eyes on the lens while he reads, on the Mac (webcam through OBS) and on the iPhone (front camera). It is a restyled fork of Textream with four additions: a shared script library, Mac and iPhone sync with the phone as a remote, a Dynamic Island prompt, and a take log that records which word was read at which moment so an editor can cut and caption without a separate transcription pass.

### Why fork instead of build

Textream already ships the hard parts: the notch overlay, three scroll modes (word tracking, timed, voice-activated), on-device speech alignment, and an iPhone app that records video without burning in the prompt. It is MIT licensed and active. Rebuilding that is weeks of work that adds nothing Matt would notice.

### Design principles

1. **The prompter is a sensor.** It knows what was said and when. Every take leaves a log an editor can use.
2. **Files are the API.** Scripts are plain files in a folder. Any other tool can add a script by writing a file. Take logs land next to them.
3. **Stay close to upstream.** New features go in new files. Edits to upstream files stay small so `git merge upstream/master` keeps working.
4. **The next action is obvious.** Open the app, the last script is there, one key starts the prompt.
5. **Riskiest thing first.** The Dynamic Island prompt outside the app gets a go/no-go test before anything depends on it.

## 2. What upstream already does (do not rebuild)

| Area | Status |
|---|---|
| Mac notch overlay, floating window, fullscreen | Done (`NotchOverlayController.swift`) |
| Word tracking, timed scroll, voice-activated scroll | Done on both platforms |
| On-device speech models | Done (`Vendor/TranscribeCpp`, local Swift package) |
| iPhone prompt under the front camera, in the app | Done (`PromptReadingPosition`) |
| iPhone video recording, prompt not burned in, saved to Photos | Done (`CaptureController.swift`, `AVCaptureMovieFileOutput`) |
| Browser-based remote view over local Wi-Fi | Done (`BrowserServer.swift`, port 7373) |
| Director mode: push a script over WebSocket, stream reading position at about 10 Hz | Done (`DirectorServer.swift`, HTTP 7575, WS 7576) |
| URL scheme to start a prompt (`textream://read?text=`) | Done (`TextreamService.swift`) |
| "Hide from screen share" toggle | Present, **unreliable on macOS 15+** (see Constraints) |

## 3. What is missing

| Gap | Today |
|---|---|
| Script library | Mac saves single `.textream` files (a JSON array of page strings). iPhone holds one script in `UserDefaults` (`ios.script`). |
| Native sync | None. Only the browser remote. |
| iPhone as a remote | None natively. |
| Dynamic Island prompt | None. The Mac overlay is only shaped like one. No ActivityKit code exists. |
| Mac recording control | None. Mac has no capture code. |
| Take log | None. Reading position exists in memory only (`SpeechRecognizer.recognizedCharCount` on Mac, `PromptSessionController.progress` on iPhone). |

## 4. Features

P0 is the first usable version. P1 follows. P2 is later.

### Restyle

- **F-001 (P0)** App display name, icon, accent color and highlight color changed on both targets.
- **F-002 (P0)** New bundle identifier, document type identifier and URL scheme.
- **F-003 (P0)** Upstream update checker disabled. Links to the upstream site replaced or removed. Upstream credit kept in an About screen and in `LICENSE`.
- **F-004 (P0)** Upstream release tooling removed from the fork (`fastlane/`, `.github/workflows/release.yml`, `docs/` website).

#### Offbook look (applies to F-001)

The idea is a script page: serif type, one warm cue color, a red tally dot while recording.

| Element | Spec |
|---|---|
| Display name | Offbook |
| Bundle ID | `com.<matt's reverse domain>.offbook` for both targets; tests `.offbook.iosTests` |
| URL scheme | `offbook://` (keep `read?text=` working the same way) |
| Document type | `com.<same>.offbook.document`, extension `.offbook`; still open `.textream` files |
| Prompt typeface | Serif is the default on both platforms. Upstream already has the option (`FontFamilyPreset.serif` on Mac, `PromptFontFamily.serif` on iPhone); change the default from `.sans`. |
| Upcoming words | Warm white `#F3EEE4` |
| Words already read | Dimmed `#7D776C` |
| Current word (cue) | Coral `#F0997B`. Add a `coral` case to `FontColorPreset` (Mac) and `PromptColorPreset` (iPhone) and make it the default cue color. Keep the upstream presets. |
| Pill background | Black `#0B0B0B`. The Dynamic Island allows only black, so the Mac pill matches it. |
| Tally dot | Red `#E24B4A`, 7 pt, with elapsed time in small sans type under the text. Shown only while recording is confirmed: iPhone record mode, or OBS reporting an active recording on the Mac. Never shown as decoration. |
| App accent color | Coral `#F0997B` in `AccentColor.colorset` on both targets |
| App icon | Black rounded square, a short serif line of text with one coral word. Draw it; do not reuse the upstream icon. |
| Chrome (settings, editor, lists) | System sans, unchanged. Serif is for the script text only. |

Check contrast on the real notch and on the iPhone outdoors at low brightness before locking the dimmed color.

**Naming note.** "Offbook" is already used on the App Store by apps for actors: Off Book! (line learning) and OffBook Studio (self-tape recording, which now includes a teleprompter overlay). That does not matter for a build that stays on Matt's own devices. If this is ever distributed, pick a different name first. The name appears only in display strings, identifiers and assets, so the change is small.

### Script library

- **F-010 (P0)** Library folder of plain files, one script per file, Markdown or text. Front matter optional. The Mac app shows a sidebar list with title, word count and estimated read time.
- **F-011 (P0)** A file added to the folder by any other program appears in the list without a restart.
- **F-012 (P0)** iPhone app shows the same list and can create, edit and delete scripts.
- **F-013 (P1)** Import existing `.textream` files into the library.

### Sync and remote

- **F-020 (P0)** iPhone finds the Mac on the local network with no typing (Bonjour). The Mac is the source of truth for the library.
- **F-021 (P0)** Script changes on either device reach the other within a few seconds while both apps are open. Last write wins, with the losing copy kept as a conflict file.
- **F-022 (P0)** iPhone remote for the Mac prompter: start, pause, jump back a sentence, jump forward, speed, stop.
- **F-023 (P1)** Sync status shown on the iPhone ("Synced with <Mac name>").

### Dynamic Island

- **F-030 (P0)** In the iPhone app, the prompt is drawn as a pill wrapped around the Dynamic Island, in read mode and record mode, with all three scroll modes.
- **F-031 (P0, gated by the spike in Phase 2)** After leaving the app, a Live Activity keeps the prompt going in the Dynamic Island in timed mode.
- **F-032 (P1)** Lock Screen presentation of the same Live Activity showing the current line.

### Take log and recording hooks

- **F-040 (P0)** Every prompt session writes a take log (JSON) with timestamps for each word reached, pauses, jumps and manual markers. Format in section 7.
- **F-041 (P0)** Mac: optional OBS link over obs-websocket. Start and stop recording with the prompt, and align the take log to the recording start.
- **F-042 (P1)** Mac: drop an OBS chapter marker when the reader jumps back (a likely retake) or presses a marker hotkey.
- **F-043 (P0)** iPhone: the take log is saved for each in-app recording and synced to the Mac's library folder under `takes/`.
- **F-044 (P1)** A URL scheme and a Director-style WebSocket command to load a script by library ID, so another tool can queue a script.

### Out of scope

Editing, captioning, cutting and posting. Those belong to the recording and editing tool that reads the take logs. No cloud accounts. No App Store release.

## 5. Constraints found in research (2026-12-18)

These shaped the plan. Re-verify each one on Matt's devices.

1. **Dynamic Island, outside the app.** The compact presentation is two small areas on either side of the camera. The expanded view appears only on a long press and an app cannot hold it open. Developers report that very frequent updates (several per second) stopped working on iOS 18. Expect a few words at a time, not a scrolling paragraph. Apple's Human Interface Guidelines for Live Activities and the ActivityKit documentation are the references.
2. **Microphone, outside the app.** iOS generally gives the microphone to one app at a time. If Matt leaves the app and records in another camera app, voice tracking will not work. Outside the app, plan for timed scroll only.
3. **"Invisible" on the Mac.** `NSWindow.sharingType = .none` no longer hides a window from ScreenCaptureKit on macOS 15 and later, and Apple's engineers say there is no public API that prevents capture. OBS screen capture on current macOS can therefore record the overlay. The workable answer is in OBS: capture the FL Studio window or application, not the whole display. Test this in Phase 0 and document the scene setup.
4. **OBS control.** obs-websocket is built into OBS 28 and later (default port 4455). `StartRecord`, `StopRecord` and `GetRecordStatus` are standard. `CreateRecordChapter` needs OBS 30.2 or later and the Hybrid MP4 format.
5. **Signing.** With a free Apple account the iPhone build expires after 7 days and iCloud is not available. The plan therefore syncs over the local network, not iCloud. A paid developer account removes the 7-day limit but is not required.
6. **Toolchain.** The iPhone target needs Xcode 26, the iOS 26 SDK and an iPhone on iOS 26. The Mac target needs macOS 15 or later. Camera, microphone and recording must be tested on a real iPhone.

## 6. Build phases

Each phase ends with something Matt can run. Do not start a phase until the previous one meets its done-when list.

### Phase 0: Fork and baseline

1. Fork `f/textream` to Matt's GitHub. Clone it. Add `upstream` as a remote. Tag `upstream-baseline`.
2. `xcodebuild -list -project Textream/Textream.xcodeproj`, then build the Mac scheme and the `TextreamiOS` scheme unmodified.
3. Run `./Tests/run.sh`, `./Tests/run-audio-cleanup.sh` and the `TextreamiOS` tests.
4. Run the Mac app and the iPhone app on Matt's devices. With OBS open, check whether the notch overlay shows up in (a) display capture and (b) window or application capture of FL Studio.

Done when: both apps run unmodified on Matt's devices, tests pass, and the OBS capture result is written into `docs/fork/obs-setup.md`.

### Phase 1: Restyle (F-001 to F-004)

Keep target names, folder names and Swift type names as they are. Change only what the user sees and what must be unique: display name, product name, bundle ID, document type ID, URL scheme, icons, accent and highlight colors, links, update checker. Touchpoints are listed in section 8.

Done when: both apps launch under the new name with the new look, no screen or menu shows the upstream name except the About credit, and the update checker makes no network call.

### Phase 2: Dynamic Island spike (go/no-go for F-031)

Timebox: half a day. Throwaway branch.

1. Add a widget extension with a minimal Live Activity. Compact leading shows the previous word, compact trailing shows the next two or three words.
2. Start it from the app in timed mode. Go to the Home Screen. Measure how often the island actually updates over two minutes, on a real iPhone, on battery.
3. Open the stock Camera app and record video. Check whether the activity keeps updating and whether the app keeps its background time.
4. Try the system-driven options that need no app updates: `Text(timerInterval:)` and pre-scheduled content states.

Go if a reader can follow at about 2 words per second with updates the system does not drop. Otherwise F-031 ships as "current line on the Lock Screen and expanded view, word chunks in the island at whatever rate holds", and that limit is written into the README. Report the numbers to Matt before building the production version.

### Phase 3: Script library (F-010 to F-012)

New code under `Textream/Shared/Library/` (compiled into both targets). Mac: user picks the library folder once, access kept with a security-scoped bookmark. iPhone: app container. Watch the folder for changes.

Done when: dropping a `.md` file into the folder from Finder shows it in the Mac list within two seconds, and the last-opened script is selected at launch.

### Phase 4: Sync and remote (F-020 to F-022)

New code under `Textream/Shared/Sync/`. The Mac advertises a Bonjour service and hosts a WebSocket. The iPhone browses, connects, and exchanges library changes and remote commands. Reuse the patterns in `DirectorServer.swift` including its token check. Add `NSLocalNetworkUsageDescription` and `NSBonjourServices` to the iPhone plist.

Done when: a script edited on the iPhone appears on the Mac and the reverse, and the iPhone can start, pause and stop the Mac prompt from across the room.

### Phase 5: Dynamic Island, production (F-030, F-031)

Build F-030 in the app first. Build F-031 to whatever the spike proved.

Done when: Matt records a 60-second take on the iPhone reading from the island pill, and the saved video has no prompt in it.

### Phase 6: Take log and OBS (F-040, F-041, F-043)

New code under `Textream/Shared/TakeLog/` and `Textream/Textream/OBS/`. Observe reading position where it already exists; do not change the tracking code.

Done when: a take recorded through OBS and a take recorded on the iPhone each produce a log whose word times land within about 300 ms of the spoken words when checked against the video.

## 7. Take log format (v1)

One JSON file per session, named `<ISO timestamp>-<script slug>.take.json`, in `<library>/takes/`.

```json
{
  "schema": 1,
  "takeId": "2026-12-18T19-40-03Z",
  "device": "mac",
  "script": { "id": "weekly-update", "title": "Weekly update", "text": "full script text as read" },
  "mode": "wordTracking",
  "recording": { "engine": "obs", "file": "/path/from/obs.mp4", "startedAt": "2026-12-18T19:40:03.120Z" },
  "events": [
    { "t": 0.00, "type": "start" },
    { "t": 3.42, "type": "word", "wordIndex": 11, "charOffset": 57 },
    { "t": 20.10, "type": "jump", "fromChar": 240, "toChar": 180, "cause": "speech" },
    { "t": 31.00, "type": "pause" },
    { "t": 33.50, "type": "resume" },
    { "t": 41.20, "type": "marker", "label": "" },
    { "t": 58.90, "type": "stop" }
  ]
}
```

- `t` is seconds from recording start, or from prompt start when nothing is recording.
- `recording.engine` is `obs`, `ios-capture` or `none`.
- A `jump` backward caused by speech is a likely retake. The editor should keep the last pass over each stretch of text.
- The script text is stored in the log so the log stays valid after the script is edited.

## 8. Fork touchpoints in upstream (commit `46d4c9f`)

| What | Where |
|---|---|
| Bundle ID `dev.fka.textream` (both targets), tests `dev.fka.textream.iosTests` | `Textream.xcodeproj/project.pbxproj` |
| Document type `dev.fka.textream.document`, URL scheme `textream`, Services menu entry | `Textream/Info.plist` |
| Update checker (`repoOwner = "f"`, `repoName = "textream"`) | `Textream/Textream/UpdateChecker.swift` |
| Links to github.com/f/textream and textream.net | `ContentView.swift` (About view), `TextreamApp.swift`, `TextreamiOS/Views/SettingsView.swift` |
| Overlay windows, `sharingType`, window level, `DynamicIslandShape` | `Textream/Textream/NotchOverlayController.swift` |
| Settings, ports 7373 and 7575, `hideFromScreenShare` (default on) | `Textream/Textream/NotchSettings.swift` |
| Mac reading position | `SpeechRecognizer.recognizedCharCount` |
| iPhone reading position, jump, record toggle | `TextreamiOS/Models/PromptSessionController.swift` |
| iPhone script storage (single script) | `TextreamiOS/Models/AppModel.swift` |
| iPhone capture | `TextreamiOS/Capture/CaptureController.swift` |
| Entitlements (sandbox, mic, user-selected files, network client and server) | `Textream/Textream/Textream.entitlements` |
| Deployment targets: macOS 15.0 (Swift 5), iOS 26.0 (Swift 6, strict concurrency) | project settings |

## 9. Open questions for Matt

| # | Question | Blocks |
|---|---|---|
| 1 | Reverse-domain prefix for the bundle ID (for example a domain Matt owns). | Phase 1 |
| 2 | Paid Apple Developer account, or free account with a 7-day re-install on the iPhone? | Convenience only |
| 3 | Which macOS and OBS versions are on the recording Mac? | Phase 0 capture test, F-042 |
| 4 | Where should the library folder live (for example inside the folder his editing tool already watches)? | Phase 3 |

## 10. Decisions so far

| ID | Decision | Why |
|---|---|---|
| DEC-001 | Fork Textream. | Only candidate with Mac and iPhone targets; MIT; active. NotchPrompter is Mac only and its license bars commercial use. Tele is Mac-only Electron. |
| DEC-002 | Keep upstream target, folder and type names. | Keeps merges from upstream cheap. |
| DEC-003 | Sync over the local network, Mac as source of truth. | Works with a free Apple account; no cloud service; matches how the reel's app behaves. |
| DEC-004 | Scripts are plain files in a folder. | Lets other tools add scripts and read take logs with no API work. |
| DEC-005 | Test the out-of-app Dynamic Island prompt before building on it. | iOS limits on island size, update rate and microphone make it the least certain feature. |
| DEC-006 | Do not rely on hiding the overlay from capture. Solve it in the OBS scene. | The window flag stopped working against ScreenCaptureKit on macOS 15+. |
| DEC-007 | Name and look: Offbook. Serif script text, coral cue, red tally dot only while recording. | Matt's pick from three options. Name is fine for personal use; taken on the App Store by actor apps, so rename before any distribution. |
