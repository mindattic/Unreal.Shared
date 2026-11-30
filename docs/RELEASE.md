---
layer: release
status: living
---
# Unreal.Shared — Release charter

> The one finish line this repo is working toward. Every open ticket in this repo sits under one of the epics
> below, and every epic is part of the milestone. Work that does not fit is out of scope until this milestone is
> reached (owner, 2026-11-27, MAT-T319).

## 1. What this is
The shared Unreal plugin (`MindAtticShared`) for every MindAttic Unreal game; today it holds one module,
`MindAtticHeadless`, the off-by-default `--headless` launch mode for scripted and automated testing.

## 2. The milestone: Unreal.Shared 1.0 headless plugin {#milestone}
- **Milestone:** MS-17, "Unreal.Shared 1.0 headless plugin"
- **Published means:** not shipped — a finished internal plugin, consumed from source by each game's `.uproject`
  (`AdditionalPluginDirectories`), tagged v1.0.0 on GitHub.
- **The natural stopping point:** the games consume exactly one thing from this repo, the headless mode, and it is
  already 1.0. Once it has no known bugs, a changelog, a verified list of consumers and a tag, it is done; new
  modules wait until a game actually needs one.

## 3. Done when (acceptance checks)
1. build — `tests/HostProject` (HostProjectEditor) builds clean with the plugin on UE 5.8.
2. harness — `tests/Run-HostProjectTests.ps1` passes its off / flag / env / launcher runs (run on the owner's `/test`).
3. exists — `Plugins/MindAtticShared/MindAtticShared.uplugin` at VersionName 1.0, and GitHub release v1.0.0.

## 4. Epics, in priority order
| Priority | Epic (ticket) | What it delivers | Features |
|---|---|---|---|
| 900 | UNRE-T6 Headless plugin 1.0 | The module correct and its contract documented | UNRE-T8 Plugin correctness (990), UNRE-T9 Contract documented (980) |
| 800 | UNRE-T7 Adoption by the games | Every consumer wired correctly; v1.0.0 tagged | UNRE-T10 Consumer check (890), UNRE-T11 Release tag (880) |

Tasks: UNRE-T5 exhaustive bughunt; UNRE-T12 changelog and consumers; UNRE-T13 audit consuming projects;
UNRE-T14 tag v1.0.0.

## 5. Out of scope (not before this milestone)
This is the last milestone: reaching it finishes the product. Everything permanently outside it (speculative
shared modules, game-specific behaviour, editing the consuming games from here, Unity parity, registry publishing) is
on the **Never in the product** list in `docs/SPEC.md` §2.2. The whole product, built and unbuilt, is
`docs/SPEC.md`.

## 6. Current verified state
- `MindAtticShared` 1.0 with the `MindAtticHeadless` module, `tools/Start-Headless.ps1` and the host-project
  harness (e192c42).
- Enabled today by Unreal.Playground, Unreal.SpaceGod (Cpp and CSharp), SpaceGod.Unreal, SpaceGod.Unreal.Cpp,
  SpaceGod.Unreal.CSharp and Unreal.Eve (`.uproject` scan, 2026-11-27). MindPuck.Unreal does not.

## 7. Decision record
- 2026-11-27 — charter drafted from README, the git log and the open tickets; Legion vote (asked jointly with
  Unreal.Playground): Approve, 9 of 9 voters (plurality quorum reached, consensus 1.0); no dissent.
- Triage: 1 open → done 0, duplicate 0, wont-do 0, kept 1; new: 2 epics, 4 features, 3 tasks (UNR-T128).
- 2026-11-30 — MAT-T373 consolidation: 10 open → done 0, superseded 0, wont-do 0, kept 10; spec: built 5, active 4,
  next milestones 0 stories (MS-17 is the last). Built epic UNRE-T17 recorded closed.
