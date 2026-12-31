# WT3 Assist

Internal cheat plugin for **War Trigger 3** (Unity 5.5.5p2, x86 Mono) built on **BepInEx 5**.

## Features

- **ESP** — enemy boxes, names, distance, health bars, real bone positions (head/chest colliders)
- **Aimbot** — configurable FOV/distance/head-or-chest targeting
- **Silent aim** — redirects `PlayerController.targetPoint` at fire time; camera never moves
- **Rage** — rapid fire, kill aura, instant kill-all (`applyPlayerDamage` client-trusted damage claims), teleport-to-enemy, big heads
- **Exploits** — flyhack, noclip, speed hack, spinbot, third person
- **Legit** — no spread, no recoil, infinite ammo
- **Account tools** — one-click account creation + login, guest login
- **Anti-ban** — HWID spoof (`DeviceIdentifier.GetIdentifier`), anti-hack report suppression (`kickAntiHack`, `detectCheatTool`, `checkForMODs`, `exilePlayer`), ban/kick command suppression (250–255), `Application.Quit` blocking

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

## Notes

Educational purposes only. This game was effectively abandoned by its developer;
the entire server model is client-trusted, which is why most of this works at all.
