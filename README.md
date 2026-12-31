# WT3 Assist

Internal cheat plugin for **War Trigger 3** (Unity 5.5.5p2, x86 Mono) built on **BepInEx 5**.

## Features

- **ESP** — enemy boxes, names, distance, health bars, real bone positions (head/chest colliders)
- **Aimbot** — configurable FOV/distance/head-or-chest targeting
- **Silent aim** — redirects `PlayerController.targetPoint` at fire time; camera never moves
- **Magic bullet** — fires a server-side damage claim at your silent-aim target, ignores walls/LOS
- **Orbit rage mode** — circles the nearest enemy while claiming kill-zone damage, anti-hack state synced
- **Rage** — rapid fire, kill aura, instant kill-all (`applyPlayerDamage` client-trusted damage claims), teleport-to-enemy, big heads, frame kills (attackerID spoofing)
- **Movement** — flyhack (WASD/Space/Ctrl/Shift boost, camera-relative), noclip, speed hack, spinbot (body-only), third person
- **Legit** — no spread, no recoil, infinite ammo
- **SERVER tab** — raw master-server protocol commands:
  - `banPlayer` (cmd 252) — temp-ban arbitrary userIDs
  - `kickPlayer` (cmd 253) — disconnect players
  - `sendCreditsToPlayer` (cmd 19) — negative-amount credit drains
  - `sendMessageToPlayer`/`sendMailToPlayer` (cmd 7/10) — DM/mail spam
  - `closeMatch` (cmd 68), session nuke (cmd 18/12/3), command fuzzer
- **Reporting** — mass-report enemies via `HackBanLogger.php` (unauthenticated endpoint)
- **Account tools** — one-click account creation + login, guest login
- **Anti-ban** — HWID rotation every boot (`DeviceIdentifier.GetIdentifier` + `getip.php` transpiler), anti-hack report suppression (`kickAntiHack`, `detectCheatTool`, `checkForMODs`, `exilePlayer`), ban/kick command suppression (250–255), `Application.Quit` blocking, dev backdoor arming (`exiledCode`/`autoBan`)

## Install

1. Install BepInEx 5.x into the game folder (`winhttp.dll`, `doorstop_config.ini`, `BepInEx/core/`).
2. Drop the built `WT3Assist.dll` into `BepInEx/plugins/`.
3. Launch via Steam. Press **Insert** for the menu.

## Build

Compile with `csc /nostdlib` against the game's `War Trigger 3_Data/Managed` DLLs
(`mscorlib`, `System`, `System.Core`, `UnityEngine`, `Assembly-UnityScript`,
`Assembly-UnityScript-firstpass`, `Boo.Lang`) plus `BepInEx/core/0Harmony.dll` and `BepInEx.dll`.

Do **not** reference `Assembly-CSharp-firstpass.dll` — `IRecyclable` there causes CS1703
duplicate-identity errors. Access `CharacterControllerScript`/`GravityCharacterMotor`
members via reflection.

### CLR 2.0 gotchas (this runtime will eat you)

- No `System.Action`, no `Type`/`MethodInfo`/`FieldInfo` `==`/`!=` operators — use `ReferenceEquals`
- No `Environment.CurrentManagedThreadId` — `yield return` transpilers crash; use plain `List<CodeInstruction>` loops
- Harmony prefix/transpiler methods must not use any .NET 4.x APIs anywhere in their bodies

## Notes

Educational purposes only. This game was effectively abandoned by its developer;
the entire server model is client-trusted, which is why most of this works at all.
The master server (Nexeon, Chicago) does not authorize privileged commands —
that's not a feature of this plugin, it's a feature of their protocol.
