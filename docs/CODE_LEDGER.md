# Code ledger: Unreal.Shared

Every tracked source file and the ticket in this repo's tree that accounts for it (MAT-T484; method:
`mindattic-agent-standard/docs/build-up.md`). Regenerate with
`powershell -File MindAttic.Agency/shared/buildup/code-ledger.ps1 -Repo Unreal.Shared`. Rows marked `assigned`
are written by agents and kept on regeneration; a folder row (ending in `/`) covers every file under it.

**Accounted: 9 of 9 files (100%).** Unseated: 0. Unaccounted: 0.

## Assigned

| Path | Ticket | How | Note |
|---|---|---|---|
| `Plugins/MindAtticShared/Source/MindAtticHeadless/` | UNRE-T18 | assigned | the module: the switch, engine flags, OnReady and the ready line, and the test hooks (S UNRE-T2, T19, T20); R12: history credited UNRE-T2 alone |
| `tests/` | UNRE-T23 | assigned | the host project and its launch harness |
| `tools/Start-Headless.ps1` | UNRE-T22 | assigned | the launcher |

## Every file

| Path | Status | Ticket | From | Other tickets in its history |
|---|---|---|---|---|
| `Plugins/MindAtticShared/Source/MindAtticHeadless/MindAtticHeadless.Build.cs` | accounted | UNRE-T18 | assigned |  |
| `Plugins/MindAtticShared/Source/MindAtticHeadless/Private/MindAtticHeadless.cpp` | accounted | UNRE-T18 | assigned |  |
| `Plugins/MindAtticShared/Source/MindAtticHeadless/Public/MindAtticHeadless.h` | accounted | UNRE-T18 | assigned |  |
| `tests/HostProject/Source/HostProject.Target.cs` | accounted | UNRE-T23 | assigned |  |
| `tests/HostProject/Source/HostProject/HostProject.Build.cs` | accounted | UNRE-T23 | assigned |  |
| `tests/HostProject/Source/HostProject/HostProject.cpp` | accounted | UNRE-T23 | assigned |  |
| `tests/HostProject/Source/HostProjectEditor.Target.cs` | accounted | UNRE-T23 | assigned |  |
| `tests/Run-HostProjectTests.ps1` | accounted | UNRE-T23 | assigned |  |
| `tools/Start-Headless.ps1` | accounted | UNRE-T22 | assigned |  |
