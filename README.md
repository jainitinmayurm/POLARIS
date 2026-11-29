<div align="center">

# POLARIS

**A 2D sci-fi geometric action shooter built on specular ricochet ballistics, Sandevistan time dilation, and real-time telemetry.**

[![Unity](https://img.shields.io/badge/Unity-6000.3.26f1-000000?style=flat-square&logo=unity)](https://unity.com/)
[![C#](https://img.shields.io/badge/Language-C%23-239120?style=flat-square&logo=csharp)](./Assets/Scripts/)
[![URP 2D](https://img.shields.io/badge/Render%20Pipeline-URP%202D%20(17.3.0)-00B4D8?style=flat-square)](./Packages/manifest.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

</div>

---

## Overview & Story Premise

**POLARIS** (`OOYL-Respawn-SciFi`) is a top-down / isometric 2D sci-fi action shooter built in **Unity 6 (`6000.3.26f1`)** with Universal Render Pipeline (URP) 2D and zero-gravity `Physics2D`.

Taking control of an armed rebel operative across six hostile spaceport sectors (`Level1`–`Level6`), you battle patrolling hunters (`EnemyAI`) using mathematically exact wall ricochets, a predictive multi-bounce laser sight, and a Sandevistan-style time-dilation rig. Clearing each sector unlocks the warp gate to the next, culminating in a final showdown against **The Dark Warlord** (`BossController`)—who taunts *"Your geometry cannot save her, Rebel!"*—to free the captured **Princess** (`PrincessController`) and liberate the sector.

---

## Core Mechanics & Math/Physics Systems

Every major combat and presentation system is driven by explicit 2D vector geometry and unscaled-time compensation:

### 1. Ricochet Ballistics & Trick-Shot Escalation
* **Source:** [`RicochetBullet.cs`](./Assets/Scripts/RicochetBullet.cs), [`PerfectMathBounce.physicsMaterial2D`](./Assets/PerfectMathBounce.physicsMaterial2D)
* **Specular Reflection:** On solid `OnCollisionEnter2D` impact with `BounceWall`-tagged surfaces backed by `PerfectMathBounce` (`friction = 0`, `bounciness = 1`), the bullet reflects off the contact surface normal:
  $$\vec{v}_{\text{out}} = \text{Vector2.Reflect}(\hat{v}_{\text{in}}, \hat{n}) \cdot \|\vec{v}\|$$
  The bullet nudges `0.08` units along $\hat{n}$ to prevent collider sticking and aligns its sprite rotation via `Mathf.Atan2(v.y, v.x) * Mathf.Rad2Deg`.
* **Parameters:** Up to `maxBounces = 2` bounces and an `8s` safety lifetime.
* **Trick-Shot Bonus (`PlayerBullet` only):** Each `BounceWall` reflection increments damage (`+1` per bounce: `1 → 2 → 3`), boosts speed (`speedMultiplierPerBounce = 1.08` in script; `1.12` in `RicochetBullet.prefab`), scales the projectile (`scaleMultiplierPerBounce = 1.02` in script; `1.15` in prefab), shifts color (`baseColor → bounceColor`), and triggers a micro camera shake (`0.04s`, `0.02` magnitude). Optional World Space `"BANK SHOT!"` / `"TRICK SHOT!"` callouts can also be enabled (`showRicochetCallouts`).
* **Time-Dilation Compensation:** When `Time.timeScale` is in `(0.01, 0.99)`, `PlayerBullet` instances multiply `rb.linearVelocity` by `1 / Time.timeScale` in `FixedUpdate` so player shots maintain real-time velocity while `EnemyBullet` projectiles crawl at the dilated timescale.

### 2. Predictive Geometric Laser Sight
* **Source:** [`GeometricLaserSight.cs`](./Assets/Scripts/GeometricLaserSight.cs)
* **Raycasting Pipeline:** Uses `Physics2D.RaycastNonAlloc` (pre-allocated `RaycastHit2D[16]` buffer) along `weaponPivot.right` (or the mouse-to-`firePoint` direction), filtering out the `Bullet` and `CharacterFeet` layers as well as the player's own colliders.
* **Multi-Bounce Preview:** Traces up to `previewBounces = 2` reflections (`3` segments) at up to `maxRayDistance` (`40` script default; `50` in `Level1`/`Level6`) on `BounceWall` hits using `Vector2.Reflect` and a `0.04` normal offset. Terminates early on enemy hitboxes (`CharacterBody`) or non-bouncy surfaces.
* **Visuals:** Auto-creates a `LineRenderer` (`Sprites/Default`, sorting order `15`) with a translucent cyan-to-blue gradient, toggleable at runtime via `V`.

### 3. Sandevistan Time Dilation
* **Source:** [`TimeDilation.cs`](./Assets/Scripts/TimeDilation.cs), [`PlayerController.cs`](./Assets/Scripts/PlayerController.cs)
* **World Dilation:** Pressing `Left Shift` drops `Time.timeScale` to `0.25x` (`dilatedTimeScale = 0.25f`), scales `Time.fixedDeltaTime` proportionally (`0.02f * 0.25f = 0.005f`), and pitches all scene `AudioSource`s down to `0.6` for `duration = 4s` (`cooldown = 6f` script default; `1f` in `Level1.unity`).
* **Unscaled Player Empowerment:** Sets `PlayerController.useUnscaledTime = true`, applying `speedMultiplierDuringDilation = 1.4f` and `fireRateMultiplierDuringDilation = 0.5f` (twice as fast firing via `Time.unscaledTime`). `FixedUpdate` compensates for physics time scaling:
  $$\vec{v}_{\text{player}} = \hat{m} \cdot (\text{moveSpeed} \times 1.4) \cdot \frac{1}{\text{Time.timeScale}}$$
* **Afterimage & Vignette Effects:** Spawns fading cyan `"ChronoAfterimage"` sprite clones every `0.08s` (`ghostLifetime = 0.35s` via `Time.unscaledDeltaTime`), pulses the `ChronoVignette` `CanvasGroup` (`alpha = 0.4 + Mathf.PingPong(elapsed * 2, 0.2)`), and updates `ChronoStatusText` (`READY` / `ACTIVE` / `COOLDOWN`). Automatically restores `Time.timeScale = 1f` on death, disable, or destroy.

### 4. Mouse Aiming, Health & Camera Shake
* **Source:** [`PlayerController.cs`](./Assets/Scripts/PlayerController.cs), [`CameraFollow.cs`](./Assets/Scripts/CameraFollow.cs)
* **Aiming & Animation:** Converts screen cursor position to world space and rotates `WeaponPivot` around Z via `Mathf.Atan2(dy, dx) * Mathf.Rad2Deg`. Feeds `Horizontal`, `Vertical`, `Speed`, `IsMoving`, `AimX`, `AimY`, and `ShootTrigger` into the Animator.
* **Player Health & iFrames:** `maxHealth = 10` script default (`15` in `Level1.unity`, `5` in `Level6.unity` standalone scene copy), with `0.5s` invulnerability frames (`iFrameDuration`) and real-time red sprite flashing (`WaitForSecondsRealtime(0.08f)`).
* **Camera Follow & Shake:** `CameraFollow` uses `Vector3.SmoothDamp` (`smoothTime = 0.15s`) driven by `Time.unscaledDeltaTime` so slow-mo never causes camera jitter, clamps the orthographic viewport to the active level background sprite's `Bounds`, and exposes static `CameraFollow.Shake(duration, magnitude)` with linear falloff and post-shake clamping.

### 5. Real-Time Math Telemetry HUD
* **Source:** [`MathTelemetryHUD.cs`](./Assets/Scripts/MathTelemetryHUD.cs)
* **Live Readout (`Tab` to toggle):** Renders an in-game cybernetic telemetry box displaying:
  * **THETA:** Current `WeaponPivot` angle normalized to `[-180°, 180°]` alongside radians.
  * **TIME:** Active `Time.timeScale` and inverse compensation factor (`1 / Time.timeScale`), highlighting `[SLOW-MO]` when dilated.
  * **|V|:** Player velocity magnitude (`playerRb.linearVelocity.magnitude` in `m/s`).
  * **Sector Warnings:** Temporary alert banner (`ShowWarning`) when attempting to exit a sector with hostiles alive.

### 6. Enemy AI & Multi-Phase Boss ("The Dark Warlord")
* **Hunter NPCs ([`EnemyAI.cs`](./Assets/Scripts/EnemyAI.cs)):** Spot the player within `detectionRadius` (`8f` script / `6f` in `Enemy.prefab`), display a World Space `"Hey, you there!"` alert (`3s`), chase down to `stoppingDistance = 2.5f`, aim with `Atan2`, and fire `EnemyBullet` projectiles (`maxHealth`: `5` script / `2` prefab; `moveSpeed`: `4f` script / `0.55f` prefab; `fireRate`: `0.8s` script / `1.5s` prefab).
* **Final Boss ([`BossController.cs`](./Assets/Scripts/BossController.cs)):** Activates within `detectionRadius` (`15f` script / `7f` in `Villan.prefab`), registers the top-center boss health bar (`maxHealth`: `25` script / `4` in `Villan.prefab`), chases down to `stoppingDistance = 3f`, then strafes perpendicularly (`new Vector2(-toPlayer.y, toPlayer.x) * currentSpeed * 0.7f`):
  * **Phase 1 (`> 50%` HP):** Fires 3-way ricochet fan spreads (`-15°`, `0°`, `+15°`) at `fireRate` (`1.2s` script / `1.5s` prefab).
  * **Phase 2 (`≤ 50%` HP — Enraged):** Tints sprite red (`enrageColor`), triggers heavy camera shake (`0.4s`, `0.45`), accelerates (`5.5f` script / `1.5f` prefab; fire interval `0.6s` script / `0.8s` prefab), and alternates between 5-way fan spreads (`-30°`, `-15°`, `0°`, `15°`, `30°`) and 8-way radial novas (`45°` intervals every `novaInterval = 4f`).
  * **Defeat:** Clears all active `"EnemyBullet"` instances, hides the boss bar, and calls `PrincessController.OnBossDefeated()`.

### 7. Princess Companion & Rescue State Machine
* **Source:** [`PrincessController.cs`](./Assets/Scripts/PrincessController.cs)
* **3-State FSM (`Captured → CombatAlly → VictorySequence`):**
  * **Captured:** Stationary inside optional `cageVisual`, displaying *"Help! Walk close to overload my shackles!"*. Rescued when the player enters `rescueRadius = 2.5f` (`autoRescueOnProximity = true`; or press `E` if disabled).
  * **CombatAlly:** Hides `cageVisual`, maintains `followDistance = 3f` (`moveSpeed = 5f`, backing away below `1.5f`), targets the nearest active `"Enemy"` within `shootingRange = 10f`, and fires `"PlayerBullet"` projectiles every `0.8s` with `Physics2D.IgnoreCollision` against both self and player.
  * **VictorySequence:** Triggered when the boss falls (auto-freeing her if still `Captured`), walks to the player, plays victory dialogue (*"You defeated the Warlord! The sector is saved!"*), waits `2.5s` real time, and invokes `GameManager.Instance.TriggerWinScreen()`.

### 8. Two-Collider Hitbox & Damage Architecture
* **Source:** [`DamageReceiver.cs`](./Assets/Scripts/DamageReceiver.cs), [`TagManager.asset`](./ProjectSettings/TagManager.asset)
* **Separated Physics Layers:** Characters use a solid root `BoxCollider2D` on layer `CharacterFeet` (`9`) for world/wall movement blocking, plus a child `Hitbox` trigger `BoxCollider2D` on layer `CharacterBody` (`10`) carrying `DamageReceiver`. Bullets reside on layer `Bullet` (`8`), ignoring `CharacterFeet` while triggering `DamageReceiver`, which reads `RicochetBullet.CurrentDamage` for trick-shot damage scaling and destroys the projectile.

---

## Controls

Verified from [`InputSystem_Actions.inputactions`](./Assets/Settings/InputSystem_Actions.inputactions) and runtime scripts (`PlayerController`, `TimeDilation`, `GeometricLaserSight`, `MathTelemetryHUD`, `PrincessController`, `IntroVideoPlayer`):

| Action | Keyboard / Mouse | Gamepad | Script / Input Action |
| :--- | :--- | :--- | :--- |
| **Move** | `W` `A` `S` `D` / `Arrow Keys` | `Left Stick` | `PlayerController` / `Player.Move` |
| **Aim** | `Mouse Cursor` | `Right Stick` | `PlayerController.AimWeaponPivotAtMouse()` / `Player.Look` |
| **Fire** | `Left Mouse Button` (hold or click) | `West Button` (`X` / `□`) | `PlayerController.Fire()` / `Player.Attack` |
| **Time Dilation (Sandevistan)** | `Left Shift` | — | `TimeDilation` (`activationKey`) |
| **Toggle Laser Sight** | `V` | — | `GeometricLaserSight` (`toggleKey`) |
| **Toggle Math Telemetry HUD** | `Tab` | — | `MathTelemetryHUD` (`toggleKey`) |
| **Interact / Manual Rescue** | `E` *(when `autoRescueOnProximity` is off)* | `North Button` (`Y` / `△`) | `PrincessController` / `Player.Interact` |
| **Skip Intro Video** | `Any Key` / `Left Mouse Click` *(after `1.5s`)* | — | `IntroVideoPlayer` |

> **Note:** [`InputSystem_Actions.inputactions`](./Assets/Settings/InputSystem_Actions.inputactions) also contains Unity's default template actions (`Jump` on `Space`, `Crouch` on `C`, `Previous` on `1`, `Next` on `2`, and `Sprint` on `Left Shift`/`Left Stick Press`), which are not directly bound in gameplay C# scripts (`TimeDilation` polls `Left Shift` directly via `Keyboard.current`).

---

## Level Progression

Scene order verified from [`EditorBuildSettings.asset`](./ProjectSettings/EditorBuildSettings.asset) and scene/script inspection:

| Build Index | Scene | Description & Key Entities |
| :---: | :--- | :--- |
| `0` | [`Intro.unity`](./Assets/Scenes/Intro.unity) | Plays [`SolarisStartVid.mp4`](./Assets/Videos/SolarisStartVid.mp4) at `1920×1080` via `IntroVideoPlayer` (skippable after `1.5s`, fades to black, loads `Level1`). |
| `1` | [`Level1.unity`](./Assets/Scenes/Level1.unity) | Opening spaceport sector (`Isometric Sci-Fi Spaceport Complex_0`); initializes persistent `Core` (`GameManager`, `Player`, `Main Camera`, `UICanvas`, `EventSystem`), `1` `Enemy` (`Enemy.prefab`), `Collision bonds` (`BounceWall`), `SpawnPoint`, and `LevelTransition`. |
| `2` | [`Level2.unity`](./Assets/Scenes/Level2.unity) | Combat sector (`LVL1 02_0`) with `SpawnPoint`, `4` `Enemy` instances (`Enemy.prefab`), `BounceWall` surface, and enemy-gated `LevelTransition`. |
| `3` | [`Level3.unity`](./Assets/Scenes/Level3.unity) | Combat sector (`LVL1 03_0`) with `SpawnPoint`, `4` `Enemy` instances (`Enemy.prefab`), and enemy-gated `LevelTransition`; triggers `GameManager`'s white-flash transition (`flashFromIndex = 3` → `flashToIndex = 4`). |
| `4` | [`Level4.unity`](./Assets/Scenes/Level4.unity) | Post-flash combat sector (`LVL2 01_0`) with `SpawnPoint`, `4` `Enemy` instances (`Enemy.prefab`), `Collision bonds`, and enemy-gated `LevelTransition`. |
| `5` | [`Level5.unity`](./Assets/Scenes/Level5.unity) | Combat sector (`LVL 02_0`) with `SpawnPoint`, `4` `Enemy` instances (`Enemy.prefab`), and enemy-gated `LevelTransition`. |
| `6` | [`Level6.unity`](./Assets/Scenes/Level6.unity) | Final sector (`LVL 03_0`): **The Dark Warlord** (`Villan.prefab` / `BossController`), `3` `Enemy` instances (`Enemy.prefab`), `BounceWall`, and **Princess** rescue (`Princess.prefab` / `PrincessController`) triggering `"SECTOR LIBERATED!"`. |

* **Persistent `Core` Architecture:** [`GameManager.cs`](./Assets/Scripts/GameManager.cs) keeps `Core` (`Player`, `Main Camera`, `UICanvas`, `EventSystem`) alive via `DontDestroyOnLoad`, destroys duplicate cameras in newly loaded scenes (`DestroyRogueCameras`), refreshes `CameraFollow` bounds, and teleports the player to the active scene's `SpawnPoint` one frame after load.
* **Sector Lock Gate:** [`LevelTransition.cs`](./Assets/Scripts/LevelTransition.cs) scans `EnemyAI`, `BossController`, and active `"Enemy"`-tagged objects; if any remain alive, transition is blocked with a camera shake and `"SECTOR LOCKED: N HOSTILES REMAINING!"` telemetry alert.

---

## Architecture & Project Structure

```text
OOYL-Respawn-SciFi/
├── .gitattributes                            # Git LFS rules for sprites, video, audio, archives
├── LICENSE                                   # MIT License
├── README.md
├── Assets/
│   ├── PerfectMathBounce.physicsMaterial2D   # Zero-friction, bounciness=1.0 material
│   ├── BGscenes/                             # Level background artwork (level1/, level2/)
│   ├── Prefabs/
│   │   ├── Enemy.prefab                      # Hunter NPC prefab (EnemyAI + Hitbox DamageReceiver)
│   │   ├── EnemyRicochetBullet.prefab        # Enemy projectile prefab
│   │   ├── Princess.prefab                   # Princess NPC prefab (PrincessController)
│   │   ├── RicochetBullet.prefab             # Player projectile prefab
│   │   └── Villan.prefab                     # Dark Warlord boss prefab (BossController + Hitbox)
│   ├── Scenes/
│   │   ├── Collision bonds.prefab            # PolygonCollider2D arena bounds prefab (BounceWall)
│   │   ├── Intro.unity                       # Build Index 0 — intro cinematic
│   │   └── Level1.unity ... Level6.unity     # Build Indices 1–6 — playable sectors
│   ├── Scripts/
│   │   ├── Editor/                           # Custom Unity Editor automation & debuggers (7 tools)
│   │   └── *.cs                              # Runtime gameplay & systems scripts (13 scripts)
│   ├── Settings/                             # URP 2D pipeline assets & InputSystem_Actions
│   ├── Sprites/
│   │   ├── Hero/                             # Hero sprite sheets, animations & credits/credits.txt
│   │   ├── npc/                              # Enemy sprite sheets & EnemyAnimator.controller
│   │   ├── Princess/                         # Princess sprite sheet, animations & Princess.controller
│   │   └── Villan/                           # Boss sprite sheets, animations & credits.txt
│   ├── TextMesh Pro/                         # TMP resources, LiberationSans font & EmojiOne assets
│   └── Videos/
│       └── SolarisStartVid.mp4               # Intro video clip
├── Packages/
│   └── manifest.json                         # Unity package dependencies
└── ProjectSettings/
    ├── EditorBuildSettings.asset             # Scene build order (Indices 0–6)
    ├── ProjectVersion.txt                    # Unity 6000.3.26f1
    └── TagManager.asset                      # Custom tags and Physics2D layers
```

### Runtime Scripts (`Assets/Scripts/`)

| Script | Responsibility |
| :--- | :--- |
| [`GameManager.cs`](./Assets/Scripts/GameManager.cs) | Persistent `DontDestroyOnLoad` singleton on `Core`; manages scene loads, `SpawnPoint` teleportation, rogue camera cleanup, hero/boss health bars, death/win screens, `EventSystem` verification, and the `3 → 4` white-flash transition. |
| [`PlayerController.cs`](./Assets/Scripts/PlayerController.cs) | 8-way movement, `Atan2` mouse aiming, `PlayerBullet` spawning with `Physics2D.IgnoreCollision`, unscaled Sandevistan speed/fire-rate compensation, health, real-time iFrames, and death trigger. |
| [`RicochetBullet.cs`](./Assets/Scripts/RicochetBullet.cs) | `Vector2.Reflect` bouncing off `BounceWall`, anti-stuck normal nudge, `PlayerBullet` trick-shot damage/speed/scale/color escalation, and time-dilation speed compensation. |
| [`GeometricLaserSight.cs`](./Assets/Scripts/GeometricLaserSight.cs) | `Physics2D.RaycastNonAlloc` multi-bounce predictive laser path rendered via `LineRenderer`; toggled with `V`. |
| [`TimeDilation.cs`](./Assets/Scripts/TimeDilation.cs) | Sandevistan ability (`Left Shift`): scales `Time.timeScale` to `0.25x` and audio pitch to `0.6`, spawns fading cyan afterimages, and drives `ChronoVignette` / `ChronoStatusText`. |
| [`MathTelemetryHUD.cs`](./Assets/Scripts/MathTelemetryHUD.cs) | Toggleable (`Tab`) TMP telemetry readout displaying aim `THETA` (°/rad), `TIME` scale & inverse compensation, `|V|` velocity magnitude, and sector lock alerts. |
| [`EnemyAI.cs`](./Assets/Scripts/EnemyAI.cs) | Hunter NPC AI with radius-based detection dialogue, chase movement to stopping distance, `Atan2` aiming, directional animations, and `EnemyBullet` firing. |
| [`BossController.cs`](./Assets/Scripts/BossController.cs) | Multi-phase final boss ("The Dark Warlord"): chase/strafe movement, Phase 1 3-way fan spreads, Phase 2 (`≤ 50%` HP) enrage tint with 5-way fans + 8-way radial novas, dialogue, and Princess victory hook. |
| [`PrincessController.cs`](./Assets/Scripts/PrincessController.cs) | 3-state companion NPC (`Captured → CombatAlly → VictorySequence`) with proximity/`E` rescue, player following, auto-targeting `PlayerBullet` cover fire, and win-screen trigger. |
| [`DamageReceiver.cs`](./Assets/Scripts/DamageReceiver.cs) | Trigger bridge placed on `CharacterBody` `Hitbox` children; validates `hostileBulletTag`, reads `RicochetBullet.CurrentDamage`, forwards damage to parent controller, and destroys bullets. |
| [`CameraFollow.cs`](./Assets/Scripts/CameraFollow.cs) | Unscaled `SmoothDamp` orthographic camera tracker with automatic background bounds clamping and static `Shake(duration, magnitude)` trauma API. |
| [`IntroVideoPlayer.cs`](./Assets/Scripts/IntroVideoPlayer.cs) | Runtime `1920×1080` `RenderTexture` + `VideoPlayer` + `AudioSource` playback with skip detection and fade-to-black transition to `Level1`. |
| [`LevelTransition.cs`](./Assets/Scripts/LevelTransition.cs) | Trigger zone that blocks scene progression until `GetRemainingEnemyCount() == 0`, alerting `MathTelemetryHUD` if hostiles remain. |

### Custom Editor Setup Builders (`Assets/Scripts/Editor/`)

The project includes seven Unity Editor tools under the **`Respawn/`** top menu to automate scene wiring, Animator BlendTree generation, UI construction, and diagnostics:

| Editor Tool | Menu Path | Automation Scope |
| :--- | :--- | :--- |
| [`HeroShootSetupBuilder.cs`](./Assets/Scripts/Editor/HeroShootSetupBuilder.cs) | `Respawn/Setup Player Shoot BlendTree` | Ensures hero Animator parameters (`Horizontal`, `Vertical`, `Speed`, `IsMoving`, `AimX`, `AimY`, `ShootTrigger`), builds the 4-directional `PlayerShootBlendTree` (`AimX`/`AimY`), and wires `Any State → Shoot → Idle/MovementTree`. |
| [`PrincessSetupBuilder.cs`](./Assets/Scripts/Editor/PrincessSetupBuilder.cs) | `Respawn/Setup Complete Princess (Animator & Components)` | Generates `Princess.controller` (`Idle` + `WalkBlendTree`), configures `Princess` (`CharacterFeet`, `WeaponPivot`/`FirePoint`, `CharacterBody` `Hitbox`, `PrincessCanvas`, `PrincessController`), and links `BossController.princess`. |
| [`VillanSetupBuilder.cs`](./Assets/Scripts/Editor/VillanSetupBuilder.cs) | `Respawn/Setup Complete Villan (Animator & Components)` | Generates `VillanAnimCtr.controller` (`Idle`, `WalkBlendTree`, `ShootBlendTree`), configures `Villan`/`DarkWarlord` (`Hitbox` + `DamageReceiver`, `WeaponPivot`/`FirePoint`, `BossCanvas`, `BossController`), and assigns `EnemyRicochetBullet.prefab`. |
| [`TimeDilationSetupBuilder.cs`](./Assets/Scripts/Editor/TimeDilationSetupBuilder.cs) | `Respawn/Setup Time Dilation & Verify EventSystem` | Replaces legacy `StandaloneInputModule` with `InputSystemUIInputModule`, verifies `Main Camera` + `CameraFollow`, calibrates `PlayerController` & `TimeDilation`, and builds `ChronoVignette` + `ChronoStatusText`. |
| [`UICanvasBuilder.cs`](./Assets/Scripts/Editor/UICanvasBuilder.cs) | `Respawn/Build Complete UI Canvas` | Builds `UICanvas` (`1920×1080` Screen Space Overlay) with `HeroHealthBar`, `BossHealthPanel`, `TelemetryText` (`MathTelemetryHUD`), `DeathPanel`, `WinPanel`, and persistent `GameManager` button listeners. |
| [`BugsFixerSetupBuilder.cs`](./Assets/Scripts/Editor/BugsFixerSetupBuilder.cs) | `Respawn/Apply All 4 Bug Fixes & Save Scene` | Parents `EventSystem` under `Core`, enables `CameraFollow.clampToBounds`, binds Death/Win UI buttons to `GameManager.RetryToIntro`, logs `LevelTransition` count, and saves scenes/assets. |
| [`SceneDebugger.cs`](./Assets/Scripts/Editor/SceneDebugger.cs) | `Respawn/Debug Scene & Background` | Read-only diagnostic logger printing active scene `SpriteRenderer` bounds, `EventSystem` hierarchy, `Core` children, camera properties, and enemy/transition counts. |

---

## Getting Started / Setup Guide

### Prerequisites
* **Unity Editor:** `6000.3.26f1` (Unity 6 — verified in [`ProjectVersion.txt`](./ProjectSettings/ProjectVersion.txt))
* **Git LFS:** Required for binary sprite sheets, video (`SolarisStartVid.mp4`), audio, fonts, and archives tracked in [`.gitattributes`](./.gitattributes).

### Clone & Run
1. Install Git LFS and clone the repository:
   ```bash
   git lfs install
   git clone <repository-url>
   cd OOYL-Respawn-SciFi
   git lfs pull
   ```
2. Open the folder in **Unity Hub** using Unity **`6000.3.26f1`**.
3. Open [`Assets/Scenes/Intro.unity`](./Assets/Scenes/Intro.unity) (or [`Assets/Scenes/Level1.unity`](./Assets/Scenes/Level1.unity) to jump directly into gameplay with `Core` initialized) and press **Play**.

### Reconstructing or Extending Scenes via Editor Builders
If you are building a new sector or re-wiring a scene from scratch, use the built-in `Respawn/` menu tools alongside the verified layer and tag configuration:

1. **Tags & Physics2D Layers ([`TagManager.asset`](./ProjectSettings/TagManager.asset)):**
   * **Tags:** `Player` (built-in), `Enemy`, `PlayerBullet`, `EnemyBullet`, `BounceWall`, `SpawnPoint`, `Bullet`, `CharacterBody`, `CharacterFeet`.
   * **Layers:** `Bullet` (`8`), `CharacterFeet` (`9`), `CharacterBody` (`10`).
   * **Layer Collision Matrix:** Enable `Bullet ↔ Default` (wall ricochets) and `Bullet ↔ CharacterBody` (hitbox triggers); disable `Bullet ↔ Bullet`, `Bullet ↔ CharacterFeet`, and `CharacterBody ↔ Default/CharacterBody/CharacterFeet`.
2. **Automate Rigging from the Menu Bar:**
   * Run `Respawn/Setup Player Shoot BlendTree` to configure the Hero `AnimatorController`.
   * Run `Respawn/Setup Time Dilation & Verify EventSystem` to calibrate `PlayerController`, `TimeDilation`, `CameraFollow`, `InputSystemUIInputModule`, and `ChronoVignette`.
   * Run `Respawn/Build Complete UI Canvas` to construct `UICanvas` and wire HUD/panel references to `GameManager`.
   * Run `Respawn/Setup Complete Villan (Animator & Components)` and `Respawn/Setup Complete Princess (Animator & Components)` in boss/rescue scenes.
   * Run `Respawn/Apply All 4 Bug Fixes & Save Scene` if you need to re-parent `EventSystem` under `Core`, enable camera bounds clamping, and re-bind panel retry/restart buttons.
3. **Scene Wiring Checklist for Gameplay Levels (`Level1`–`Level6`):**
   * Place an empty `SpawnPoint` GameObject (tagged `SpawnPoint`) where the persistent player should appear.
   * Ensure walls meant to reflect shots are tagged `BounceWall` with solid colliders (and [`PerfectMathBounce.physicsMaterial2D`](./Assets/PerfectMathBounce.physicsMaterial2D)).
   * Place a `LevelTransition` trigger zone (`BoxCollider2D` with `Is Trigger` enabled) at the sector exit.
   * Keep `Core` (`GameManager`, `Player`, `Main Camera`, `UICanvas`, `EventSystem`) in `Level1`; `GameManager` persists it via `DontDestroyOnLoad` and destroys duplicate scene cameras automatically.

---

## Tech Stack

| Category | Technology / Version |
| :--- | :--- |
| **Game Engine** | Unity `6000.3.26f1` |
| **Language** | C# |
| **Rendering** | Universal Render Pipeline (`com.unity.render-pipelines.universal` `17.3.0`) — 2D Renderer |
| **Input** | Unity Input System (`com.unity.inputsystem` `1.20.0`) |
| **UI & Text** | Unity uGUI (`2.0.0`) & TextMesh Pro |
| **2D Tooling & Physics** | Unity Physics 2D, 2D Animation (`13.0.6`), 2D Tilemap / Extras (`6.0.3`), 2D Aseprite (`3.0.2`), 2D PSD Importer (`12.0.2`), 2D SpriteShape (`13.0.0`) |
| **Media & Assets** | Unity Video (`com.unity.modules.video`), Git LFS |

---

## Credits & Attribution

* **Hero Character Sprites ([`Assets/Sprites/Hero/credits/credits.txt`](./Assets/Sprites/Hero/credits/credits.txt)):**
  Modular Liberated Pixel Cup (LPC) character layers (body, head, angry expression, hair, Inverness jacket, pants, boots, weapon) sourced from [OpenGameArt.org](https://opengameart.org/) under **OGA-BY 3.0**, **CC-BY-SA 3.0**, **CC-BY 3.0+ / 4.0**, and **GPL 3.0**.
  *Authors:* `bluecarrot16`, `JaidynReiman`, `Benjamin K. Smith (BenCreating)`, `Evert`, `Eliza Wyatt (ElizaWy)`, `TheraHedwig`, `MuffinElZangano`, `Durrani`, `Johannes Sjölund (wulax)`, `Stephen Challener (Redshrike)`, `Thane Brimhall (pennomi)`, `laetissima`, `Fabzy`.
* **Villain / Boss Character Sprites ([`Assets/Sprites/Villan/credits.txt`](./Assets/Sprites/Villan/credits.txt)):**
  Modular LPC character layers (body, neutral expression, red glow sword, Xeon helmet, plate armor, metal gloves) sourced from [OpenGameArt.org](https://opengameart.org/) under **OGA-BY 3.0**, **CC-BY-SA 3.0**, and **GPL 3.0**.
  *Authors:* `bluecarrot16`, `JaidynReiman`, `ElizaWy`, `Stephen Challener (Redshrike)`, `Johannes Sjölund (wulax)`, `Benjamin K. Smith (BenCreating)`, `Evert`, `TheraHedwig`, `MuffinElZangano`, `Durrani`, `tskaufma`, `Michael Whitlock (bigbeargames)`, `Matthew Krohn (makrohn)`, `Napsio (Vitruvian Studio)`.
* **Princess Sprites (`Assets/Sprites/Princess/`):**
  No bundled `credits.txt` file is included under `Assets/Sprites/Princess/`.
* **NPC / Enemy & Background Art (`Assets/Sprites/npc/`, `Assets/BGscenes/`):**
  No separate `credits.txt` files are included in `Assets/Sprites/npc/` or `Assets/BGscenes/`.
* **Fonts & Emoji Sample Assets (`Assets/TextMesh Pro/`):**
  * **LiberationSans** (`Assets/TextMesh Pro/Fonts/LiberationSans - OFL.txt`) — Copyright © 2010 Google Corporation and 2012 Red Hat, Inc., licensed under the **SIL Open Font License 1.1**.
  * **EmojiOne Sample Sprites** (`Assets/TextMesh Pro/Sprites/EmojiOne Attribution.txt`) — Sample emojis by [EmojiOne](https://www.emojione.com/).

---

## License

This project's source code is distributed under the **MIT License** — see [`LICENSE`](./LICENSE) for full terms. Third-party sprites, fonts, and sample media remain governed by their respective upstream licenses listed in [Credits & Attribution](#credits--attribution).
