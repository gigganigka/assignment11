# COINBOUND — Assignment 11: Data and Saves

## Student verification — confirmation recorded 2026-12-03

> I personally tested the game for Assignment 11. Everything works.

«Я лично проверил игру по заданию 11. Всё работает».

The project author confirmed this personal playtest. This current confirmation supersedes earlier preparation notes that gameplay testing was pending.

Unity **6000.6.2f1**. A 2D landscape platformer for Windows and phone controls. Collect coins, fight three enemy types, reach the exit and defeat the boss.

This continues [Assignment 10](https://github.com/gigganigka/assignment10), with the previously prepared campaign and jump fixes. Assignment 11 uses a separate repository and a shared `campaign` scene driven by three `LevelData` assets.

## Open and run

1. Open this project folder in Unity Hub with Unity 6000.6.2f1 and let packages restore.
2. Open `Assets/mainmenu.unity`, press Play, then **NEW RUN**. Existing saves enable **CONTINUE**.
3. If preparing build profiles/UI, run **Tools > Mobile Game > 1. Prepare Project and Bake UI**.
4. Run **Tools > Assignment 11 > Run Data and Save Checks** in Unity. These checks use an isolated temporary save directory.

Controls: A/D or arrows, Space to jump, X to fire; on a phone use MOVE, JUMP and FIRE. Windows/Web/iOS export commands remain under Tools > Mobile Game. iOS produces an Xcode project; building a signed native iPhone application requires the Apple build/signing environment. Unity Remote is editor input testing, not an installed iPhone app.

## Health behaviour

- Finish a level with **1 HP → start the next with 1 HP**. Scene creation no longer fills health.
- Continue after a pause, return to menu or app restart restores the saved remaining HP and checkpoint.
- An explicit **RESTART**, **NEW RUN** or selection of a level starts a fresh attempt with full configured health.
- Hearts heal only when collected. Their collected flags are saved, so continuing cannot collect the same heart again.
- Original level1/level2/bosslevel scene-to-scene transitions also carry HP; they remain for compatibility. The main campaign uses the shared data scene.

## Data assets

All active campaign balance comes from `Assets/Resources/Data` (AI uses the shared `EnemyTuning` type).

| Asset | Controls |
|---|---|
| PlayerStats | HP, movement, jump, gravity, invincibility, firing and player projectiles |
| PatrollerStats / ShooterStats / ChargerStats | Health, speed, perception, warning/cooldown, attacks, projectiles and body/probe sizes |
| BossStats | Health, phase threshold, attack timing, spread, rain and projectiles |
| ItemStats | Coin score, healing, hazard damage, clear/time bonus and collection radius |
| AppDefaults | Default settings, permitted setting ranges, volume steps and effect gains |
| Level_01 / Level_02 / Level_03 | Terrain/platforms, spawns, items, hazards, goal, time, boss and exit |
| GameCatalog | References to these assets and the reused art/projectile prefab |

**Live balance proof:** stop Play Mode, change PlayerStats.moveSpeed or jumpVelocity in the Inspector, press Play and start NEW RUN. No code changes are needed. A saved attempt retains its HP and collected items; use a fresh attempt when comparing balance values.

The same `DataLevelController` rebuilds `Assets/campaign.unity` from whichever LevelData the save selects. The editor scene initially contains a base-map preview, which is replaced in Awake. Edit LevelData rather than preview geometry. Level 2 includes a data-authored stepping platform at the original moving-platform crossing.

Format constants, array indexes, layer IDs, rendering/layout dimensions, float tolerances and safety bounds are not gameplay balance. Earlier assignment scenes and documentation are retained as historical material; their serialized scene values are not used to tune the current campaign.

## JSON saves and menus

The save is `Path.Combine(Application.persistentDataPath, "save.json")`; **Tools > Assignment 11 > Open Save Folder** locates it in the editor. Do not store saves in Assets or the repository.

The versioned file stores unlocks/completed levels, run/best score, current level/HP, checkpoint position/time, collected item flags, remaining enemy/boss HP and settings. Writes happen on level completion, settings changes, pause/focus loss/quit, item collection and explicit menu transitions. A temporary file and replacement are used; unsupported file systems use a guarded copy fallback. Missing, malformed, incompatible or invalid saves fall back to defaults. A save failure leaves gameplay running and reports a status message.

- **LEVEL SELECT** shows locked/unlocked levels and completed markers.
- **NEW RUN** preserves unlocks, best score and settings.
- **RESET PROGRESS** opens a confirmation panel. Confirming clears scores, unlocks and the current run, while keeping settings. Cancel changes nothing.
- Web builds flush writes to IndexedDB through a queued `.jslib` bridge. Browser/private-mode storage restrictions still require testing on the target phone and deployment origin.

## Verification and hand-in

[Setup and phone checks](Docs/Assignment11/START_RU.md), [script map](Docs/Assignment11/SCRIPT_MAP.md), [actual validation status](Docs/Assignment11/VALIDATION.md), [video script](Docs/Assignment11/VIDEO_EN.md).

Offline source/reference/geometry checks and the JS flush-queue test passed. **The project author personally tested the game and confirmed that everything works.** The included sample JSON is a format reference. Inspector/save screenshots and the narrated video are submission attachments.

AI assistance and real decisions are recorded in AI_LOG.txt and DECISIONS.md. The student's personal gameplay confirmation is recorded in the current verification section.
