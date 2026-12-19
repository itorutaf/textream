# Decisions

DEC-001 to DEC-007 are in section 10 of `fork-brief.md`. New decisions continue here.

| ID | Date | Decision | Why |
|---|---|---|---|
| DEC-008 | 2026-12-18 | Baseline the fork on upstream `2c02f3e` (2026-09-07). **Superseded by DEC-009 the same day.** | Last upstream commit whose iPhone target compiles with Xcode 26.3. Dropped once its cost was clear: it predates the on-device speech models, Mac sentence navigation, both Mac test scripts and the macOS 26 Settings fix. |
| DEC-009 | 2026-12-18 | Baseline on the latest upstream, `46d4c9f` (2026-11-30), with only the foldable-iPhone merge (`984a345`, PR 159) reverted. The revert is commit `4fd2970` on `phase-0/baseline`. The `upstream-baseline` tag points at `46d4c9f`. | Matt's choice. That merge calls iOS 27.1 and 27.2 APIs, and this Mac has Xcode 26.3 with the iOS 26.2 SDK, so the iPhone target does not compile with it present. Reverting just that merge keeps everything else upstream has. The alternatives were updating Xcode now, or DEC-008. |

## DEC-009 notes

- The revert removes `OuterDisplayPrompt.swift` and `PromptFoldLayout.swift` and edits six other iPhone files and `PromptCoreTests.swift`. No Mac file changes.
- One conflict, in `PromptCoreTests.swift`, was resolved by removing only the seven tests PR 159 added. The file differs from upstream by exactly those 102 lines.
- This is the one place the fork changes upstream files wholesale and without `// FORK:` comments. The revert commit is the marker.
- To undo: install an Xcode with the iOS 27.2 SDK, then `git revert 4fd2970`.
- Until then, `git merge upstream/master` can conflict in the eight iPhone files the revert touched.

Checked on 2026-12-18 with the revert applied:

| Check | Result |
|---|---|
| Mac scheme build | Passes |
| `TextreamiOS` build, including its tests | Passes (simulator) |
| `./Tests/run.sh` | 22 tests, 0 failed |
| `./Tests/run-audio-cleanup.sh` | Fails. Upstream bug: the script compiles without the `TranscribeCpp` package. Unrelated to the revert. |
| `TextreamiOS` tests | Did not run. The simulator test runner on Xcode 26.3 fails to connect. |
