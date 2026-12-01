---
codex: 1
project: Unreal.Shared
code: UNRE
layer: stories
status: living
updated: 2026-11-06
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Unreal.Shared — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| UNRE-T1 | 2026-11-06 | docs | closed | Start the permanent ticket log in the ticket database | — |
| UNRE-T2 | 2026-11-06 | feature | closed | A shared Unreal plugin with an off-by-default --headless mode for every MindAttic Unreal game | e192c42 |
| UNRE-T3 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| UNRE-T4 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| UNRE-T5 | 2026-11-24 | fix | closed | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | no confirmed bug; review notes on the ticket |
| UNRE-T6 | 2026-11-27 | feature | closed | The MindAtticHeadless module correct and its contract documented | children done |
| UNRE-T7 | 2026-11-27 | feature | closed | Every consuming Unreal game wired correctly, and 1.0 tagged | children done |
| UNRE-T8 | 2026-11-27 | feature | closed | The plugin, launcher and host-project harness have no known bugs | children done |
| UNRE-T9 | 2026-11-27 | feature | closed | Changelog and consumer list for 1.0 | children done |
| UNRE-T10 | 2026-11-27 | feature | closed | Each consuming .uproject and run script uses the plugin as documented | children done |
| UNRE-T11 | 2026-11-27 | feature | closed | v1.0.0 tagged on GitHub | children done |
| UNRE-T12 | 2026-11-27 | docs | closed | Add CHANGELOG.md with the 1.0 entry and a README section listing the games that enable MindAtticShared today (Unreal.Playground, Unreal.SpaceGod Cpp/CSharp, SpaceGod.Unreal, Unreal.Eve) | dc51a0f |
| UNRE-T13 | 2026-11-27 | chore | closed | Read each MindAttic .uproject that enables MindAtticShared: check its AdditionalPluginDirectories path and that its headless run script calls tools/Start-Headless.ps1; fix the README adoption table; report repos that need a fix or have not adopted it (e.g. MindPuck.Unreal) to the owner rather than editing them | ab7d68e |
| UNRE-T14 | 2026-11-27 | chore | closed | Tag v1.0.0 on main and publish a GitHub release whose notes are the CHANGELOG 1.0 entry | v1.0.0 on 64b62ba, https://github.com/mindattic/Unreal.Shared/releases/tag/v1.0.0 |
| UNRE-T15 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | a06a6d3 |
| UNRE-T16 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| UNRE-T17 | 2026-11-30 | feature | closed | MindAtticShared plugin with the off-by-default MindAtticHeadless module, its launcher and test harness | built: e192c42 |
| UNRE-T18 | 2026-11-30 | feature | closed | The switch, the engine flags, OnReady and the ready line | built: e192c42 |
| UNRE-T19 | 2026-11-30 | feature | closed | OnReady fires once and exactly one MINDATTIC_HEADLESS_READY <Project> line is logged when the first map is up, headless runs only | built: e192c42, Plugins/MindAtticShared/Source/MindAtticHeadless |
| UNRE-T20 | 2026-11-30 | feature | closed | IsActive, SetActiveOverride/ClearActiveOverride, IsRequested and GetSuppliedEngineFlags let tests drive the rule | built: e192c42 |
| UNRE-T21 | 2026-11-30 | feature | closed | tools/Start-Headless.ps1 and the host-project test harness | built: e192c42 |
| UNRE-T22 | 2026-11-30 | feature | closed | tools/Start-Headless.ps1 runs a .uproject or a built exe headless, prints the log path and can wait for the ready line | built: e192c42, tools/Start-Headless.ps1 |
| UNRE-T23 | 2026-11-30 | feature | closed | tests/HostProject and Run-HostProjectTests.ps1 check the off, flag, env and launcher runs against real launches | built: e192c42, tests/Run-HostProjectTests.ps1 |
| UNRE-T24 | 2026-11-30 | feature | closed | The 1.0 tag is what the audited games use: v1.0.0 (UNRE-T11) is cut only after every consuming .uproject resolves the plugin and its headless script calls the shared launcher (UNRE-T10), and the release notes name those games | v1.0.0 (64b62ba); check recorded in note |
| UNRE-T25 | 2026-11-30 | feature | open | Membrane of E2 (filed after the epic rolled up, R13): the bug-free plugin and launcher (UNRE-T8) are what the 1.0 changelog and consumer list (UNRE-T9) describe, proven by one launcher run of the host project to the ready line | — |
