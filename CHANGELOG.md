# Changelog

## 1.0 (2026-11-30)

The first release of the MindAtticShared plugin (`MindAtticShared.uplugin` version 1, "1.0").

- **MindAtticHeadless**, an off-by-default `--headless` launch mode for scripted and automated testing (UNRE-T2). On
  with `--headless` or `-headless` on the command line, or `MINDATTIC_HEADLESS=1`; with neither it does nothing. When
  on, it adds `-RenderOffScreen` (not with `-nullrhi`), `-unattended`, `-nosplash` and `-nosound` where missing and
  mutes the engine's volume.
- **The ready signal** (UNRE-T19): `OnReady()` fires once when the first map is up, then exactly one log line
  `MINDATTIC_HEADLESS_READY <ProjectName>`.
- **Test hooks** (UNRE-T20): `IsActive`, `IsRequested`, `SetActiveOverride` / `ClearActiveOverride`,
  `HasSignalledReady` and `GetSuppliedEngineFlags`.
- **The launcher** `tools/Start-Headless.ps1` (UNRE-T22): runs a `.uproject` or a built exe headless with the full
  flag set on the real command line, prints the log path, and with `-Wait` waits for the ready line.
- **The harness** `tests/HostProject` and `tests/Run-HostProjectTests.ps1` (UNRE-T23): off, flag, environment and
  launcher runs checked against real launches.

Enabled today by Unreal.Playground, SpaceGod.Unreal and Unreal.Eve, plus the archived Unreal.SpaceGod (Cpp and
CSharp), SpaceGod.Unreal.Cpp and SpaceGod.Unreal.CSharp (`docs/overview.md`, "Games that use it").
