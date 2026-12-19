# CLAUDE.md

Put this file in the root of the fork. Read `docs/fork/fork-brief.md` fully before writing code.

## Project overview

This repo is Offbook, Matt's fork of Textream (https://github.com/f/textream, MIT), a teleprompter for Mac and iPhone. The fork restyles the app (serif script text, coral cue color, red tally dot while recording; exact values in the fork brief, section 4) and adds a script library, Mac and iPhone sync with the phone as a remote, a Dynamic Island prompt, and a take log with OBS hooks. It is a personal tool. Nothing here ships to the App Store.

## Tech stack

* Swift and SwiftUI, AppKit for the Mac overlay windows
* Mac target: macOS 15.0+, Swift 5 language mode
* iPhone target: iOS 26.0+, Swift 6 with complete concurrency checking
* Xcode 26 or later
* Speech: Apple Speech framework plus the vendored local package `Textream/Vendor/TranscribeCpp`
* Networking: Network framework (Bonjour, WebSocket). No third-party packages unless Matt approves one.
* No backend, no database, no accounts

## Project structure

```
Textream/
├── Textream.xcodeproj
├── Textream/            Mac app (upstream)
│   └── OBS/             NEW: obs-websocket client
├── TextreamiOS/         iPhone app (upstream)
├── TextreamiOSTests/    iPhone tests (upstream)
├── Shared/              NEW: code compiled into both targets
│   ├── Library/         script library on plain files
│   ├── Sync/            Bonjour discovery, WebSocket protocol, remote commands
│   └── TakeLog/         take log model and writer
├── LiveActivity/        NEW: widget extension for the Dynamic Island
└── Vendor/TranscribeCpp upstream local package, do not edit
Tests/                   upstream Mac test scripts
docs/fork/               fork brief, OBS setup notes, spike results, decisions
```

Target, folder and type names from upstream stay as they are. Only user-visible names and identifiers change.

## Development commands

```bash
# list schemes first; the Mac scheme is not shared in the repo
xcodebuild -list -project Textream/Textream.xcodeproj

# Mac
xcodebuild -project Textream/Textream.xcodeproj -scheme Textream -configuration Debug build
./Tests/run.sh
./Tests/run-audio-cleanup.sh

# iPhone (simulator for UI and unit tests; real device for camera, mic, recording, Live Activity)
xcodebuild -project Textream/Textream.xcodeproj -scheme TextreamiOS \
  -destination 'platform=iOS Simulator,name=<installed iOS 26 simulator>' build test

# pull upstream changes
git fetch upstream && git merge upstream/master
```

## Conventions

* New features go in new files under `Shared/`, `Textream/OBS/` or `LiveActivity/`. Edit upstream files only to add a call site, a setting or a view hook, and keep each such edit to a few lines.
* Mark every edit inside an upstream file with a `// FORK:` comment on the line above it, so merges are easy to resolve.
* Match the style of the file you are in. The Mac target uses `ObservableObject` and `@Published` in places and the iPhone target uses `@Observable`. Do not convert one to the other.
* The iPhone target must compile with zero concurrency warnings. No `nonisolated(unsafe)` or `@unchecked Sendable` in new code without a comment that explains why it is safe.
* Errors the user can act on are shown in the UI. Everything else goes to `Logger` with the bundle identifier as subsystem.
* User-visible time is 12-hour clock time.
* One feature per branch, named `phase-N/short-name`. One pull request per phase.

## Data

There is no database. State lives in three places:

* Settings: `UserDefaults` (upstream keys unchanged; new keys prefixed `fork.`)
* Scripts: plain `.md` or `.txt` files in the library folder
* Take logs: JSON files in `<library>/takes/`, format in section 7 of the fork brief. Changing the format means bumping `schema` and noting it in `docs/fork/decisions.md`.

## Configuration

No environment variables. Per-machine values are set in the app's Settings and never committed:

* Library folder location (Mac)
* OBS WebSocket host, port and password (stored in Keychain, never in `UserDefaults` or logs)
* Signing team (Xcode, per developer)

## Shipping

* Mac: Archive, or copy the Debug build into `/Applications`. No notarization needed for Matt's own Mac.
* iPhone: Run from Xcode onto Matt's phone. With a free Apple account the build expires after 7 days and must be re-run.

## Rules

Always:

1. Work through the phases in the fork brief in order. State which phase and which feature ID (F-###) you are working on.
2. Plan before coding. For each phase, write a short plan, list the upstream files you will touch, and wait for Matt's OK.
3. Build both targets and run all three test suites before saying a phase is done. Say which checks ran and which could not (for example, anything that needs a real iPhone).
4. For anything involving camera, microphone, recording, Live Activities or OBS, give Matt a numbered manual test to run on his devices and wait for the result.
5. Record each choice between alternatives in `docs/fork/decisions.md` (ID, date, decision, why).
6. Keep `LICENSE` and the upstream copyright notice. Keep an upstream credit in the About screen.
7. Fix the cause of a bug. If a fix is temporary, say so and open a follow-up item.

Never:

1. Rename upstream targets, folders, files or types.
2. Edit `Vendor/TranscribeCpp`.
3. Change the speech tracking or alignment logic. Observe its output instead.
4. Add analytics, accounts, cloud services or a network call to any server other than the Mac on the local network and OBS on localhost.
5. Build the out-of-app Dynamic Island feature (F-031) before the Phase 2 spike results are written to `docs/fork/island-spike.md` and Matt has seen them.
6. Claim the overlay is hidden from screen capture. On macOS 15 and later that flag is not reliable. Point to `docs/fork/obs-setup.md`.
7. Put script text, take logs or the OBS password in logs or commit them to the repo.
8. Push to upstream or open a pull request against `f/textream`.
