<div align="center">

# POLARIS

**A 2D sci-fi geometric action shooter built on specular ricochet ballistics, Sandevistan time dilation, and real-time telemetry.**

Built in Unity 6 around exact ricochet geometry, Sandevistan-style time dilation, and a live math telemetry HUD — created for **RESPAWN @ Pravrutti 2026**.

[![Unity 6](https://img.shields.io/badge/Unity-6000.3.26f1-000000?style=for-the-badge&logo=unity&logoColor=white)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-URP%202D-239120?style=for-the-badge&logo=csharp&logoColor=white)](./Assets/Scripts/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](./LICENSE)

</div>

---

## About the Game

Taking control of an armed rebel operative across six hostile spaceport sectors (`Level 1`–`Level 6`), you battle patrolling hunters (`EnemyAI`) using mathematically exact wall ricochets, a predictive multi-bounce laser sight, and a Sandevistan-style time-dilation rig. Clearing each sector unlocks the warp gate to the next, culminating in a final showdown against **The Dark Warlord** (`BossController`)—who taunts *"Your geometry cannot save her, Rebel!"*—to free the captured **Princess** (`PrincessController`) and liberate the sector.

---

## Key Features

- **Escalating Ricochet Ballistics** — Shots reflect cleanly off `BounceWall` surfaces using specular vector reflection ($`\vec{v}_{\text{out}} = \text{Reflect}(\hat{v}_{\text{in}}, \hat{n}) \cdot \|\vec{v}\|`$). Every bounce amps up your shot's damage (`1 → 2 → 3`), speed, scale, and color—rewarding trick shots over direct fire.

- **Predictive Multi-Bounce Laser Sight** — Real-time raycast preview showing up to 2 wall reflections (`3` segments) so you can line up lethal angles before pulling the trigger.

- **Sandevistan Time Dilation** — Drop the world to `0.25×` speed with pitched-down audio and cyan motion afterimages while your movement, fire rate, and player bullets stay compensated at full speed ($\frac{1}{\text{Time.timeScale}}$).
- **Live Math Telemetry HUD** — Toggleable cybernetic overlay displaying real-time aim angle (`THETA` in degrees & radians), active time scale + compensation factor (`TIME`), velocity magnitude (`|V|`), and sector lock warnings.
- **Multi-Phase Boss & AI Companion** — Face **The Dark Warlord**, who shifts below 50% HP from 3-way ricochet fans into an enraged phase with 5-way spreads and 8-way radial novas. Free the **Princess** mid-fight and she switches from captive to an active combat ally providing cover fire.

---

## Controls

| Action | Keyboard / Mouse | Gamepad |
| :--- | :--- | :--- |
| **Move** | `W A S D` / `Arrow Keys` | `Left Stick` |
| **Aim** | `Mouse` | `Right Stick` |
| **Fire** | `Left Click` (tap or hold) | `X` / `Square` |
| **Time Dilation** | `Left Shift` | — |
| **Toggle Laser Sight** | `V` | — |
| **Toggle Math Telemetry** | `Tab` | — |
| **Rescue / Interact** | Walk close *(or `E`)* | `Y` / `Triangle` |
| **Skip Intro** | `Any Key` / `Left Click` | — |

---

## Campaign Flow

| Stage | Scene | Highlights |
| :---: | :--- | :--- |
| `0` | `Intro` | Skippable intro cinematic transitioning into Sector 1 |
| `1` | `Level1` | Spaceport complex entry — initializes persistent `Core`, ricochet walls, and first encounter |
| `2–3` | `Level2` – `Level3` | Tightened combat sectors with hunter patrols and enemy-gated exits |
| `4–5` | `Level4` – `Level5` | Post-flash deep spaceport sectors with denser patrol squads and bounce corridors |
| `6` | `Level6` | Final arena — **The Dark Warlord** multi-phase boss fight & **Princess** rescue |

---

## Getting Started

### Requirements
- **Unity Editor** `6000.3.26f1` (Unity 6)
- **Git LFS** (required for sprites, video, and binary assets)

### Run Locally
```bash
git lfs install
git clone [https://github.com/jainitinmayurm/POLARIS.git](https://github.com/jainitinmayurm/POLARIS.git)
cd POLARIS
git lfs pull
```
1. Open the cloned folder in **Unity Hub** using Unity **`6000.3.26f1`**.
2. Open `Assets/Scenes/Intro.unity` (or `Assets/Scenes/Level1.unity` to jump straight into gameplay) and press **Play**.

---

## Under the Hood

<details>
<summary><strong>Project Architecture & Tech Stack</strong></summary>

<br>

**Tech Stack:** Unity `6000.3.26f1` · C# · URP 2D (`17.3.0`) · Unity Input System (`1.20.0`) · Physics 2D · TextMesh Pro · Git LFS

- **Persistent Core:** `GameManager` keeps `Core` (`Player`, `Main Camera`, `UICanvas`, `EventSystem`) alive across scenes via `DontDestroyOnLoad`, removes duplicate scene cameras, updates camera bounds, and repositions the player at each scene's `SpawnPoint`.
- **Two-Layer Hitbox Separation:** Characters split world collision (`CharacterFeet` layer) from bullet detection (`CharacterBody` trigger hitbox + `DamageReceiver`) so bullets (`Bullet` layer) ricochet cleanly off walls without snagging on character movement colliders.

```text
POLARIS/
├── Assets/
│   ├── PerfectMathBounce.physicsMaterial2D   # Zero-friction, bounciness = 1.0
│   ├── BGscenes/                             # Sector backgrounds
│   ├── Prefabs/                              # Enemy, Boss, Princess & Bullet prefabs
│   ├── Scenes/                               # Intro + Level1–Level6
│   ├── Scripts/                              # 13 runtime scripts + 7 Editor builders
│   ├── Settings/                             # URP 2D & InputSystem_Actions
│   ├── Sprites/                              # Hero, Villain, Princess & NPC sheets
│   └── Videos/                               # Intro cinematic
├── Packages/manifest.json
└── ProjectSettings/
```

</details>

<details>
<summary><strong>Runtime Scripts (13)</strong></summary>

<br>

| Script | Role |
| :--- | :--- |
| [`GameManager.cs`](./Assets/Scripts/GameManager.cs) | Persistent singleton handling scene transitions, `SpawnPoint` placement, health bars, and death/victory screens |
| [`PlayerController.cs`](./Assets/Scripts/PlayerController.cs) | 8-way movement, `Atan2` aiming, shooting, iFrames, and unscaled time-dilation compensation |
| [`RicochetBullet.cs`](./Assets/Scripts/RicochetBullet.cs) | Specular wall reflection, bounce escalation (damage/speed/scale/color), and slow-mo velocity scaling |
| [`GeometricLaserSight.cs`](./Assets/Scripts/GeometricLaserSight.cs) | Non-allocating multi-bounce raycast preview rendered with `LineRenderer` |
| [`TimeDilation.cs`](./Assets/Scripts/TimeDilation.cs) | Sandevistan slow-mo (`0.25×` timescale, audio pitch drop, vignette pulse, cyan afterimages) |
| [`MathTelemetryHUD.cs`](./Assets/Scripts/MathTelemetryHUD.cs) | Real-time HUD for aim angle, timescale ratio, player speed, and sector warnings |
| [`EnemyAI.cs`](./Assets/Scripts/EnemyAI.cs) | Hunter detection, chase, aiming, and projectile combat |
| [`BossController.cs`](./Assets/Scripts/BossController.cs) | Two-phase boss AI (strafing, 3-way/5-way fans, 8-way radial novas, enrage state) |
| [`PrincessController.cs`](./Assets/Scripts/PrincessController.cs) | 3-state rescue & combat ally FSM (`Captured → CombatAlly → VictorySequence`) |
| [`DamageReceiver.cs`](./Assets/Scripts/DamageReceiver.cs) | Trigger-based hitbox bridge reading scaled `RicochetBullet` damage |
| [`CameraFollow.cs`](./Assets/Scripts/CameraFollow.cs) | Unscaled `SmoothDamp` camera tracking with level bounds clamping and screen shake |
| [`IntroVideoPlayer.cs`](./Assets/Scripts/IntroVideoPlayer.cs) | Intro video playback with skip input and fade-to-black scene load |
| [`LevelTransition.cs`](./Assets/Scripts/LevelTransition.cs) | Enemy-gated exit trigger that unlocks once all hostiles in a sector are defeated |

</details>

<details>
<summary><strong>Custom Unity Editor Tools (7 — under <code>Respawn/</code> menu)</strong></summary>

<br>

| Tool | Menu Command | Purpose |
| :--- | :--- | :--- |
| [`HeroShootSetupBuilder.cs`](./Assets/Scripts/Editor/HeroShootSetupBuilder.cs) | `Respawn/Setup Player Shoot BlendTree` | Builds hero Animator parameters and 4-way shoot BlendTree |
| [`TimeDilationSetupBuilder.cs`](./Assets/Scripts/Editor/TimeDilationSetupBuilder.cs) | `Respawn/Setup Time Dilation & Verify EventSystem` | Configures Input System UI module, camera follow, vignette, and dilation rig |
| [`UICanvasBuilder.cs`](./Assets/Scripts/Editor/UICanvasBuilder.cs) | `Respawn/Build Complete UI Canvas` | Generates HUD bars, telemetry display, and death/win panels |
| [`VillanSetupBuilder.cs`](./Assets/Scripts/Editor/VillanSetupBuilder.cs) | `Respawn/Setup Complete Villan (Animator & Components)` | Wires boss Animator, hitboxes, dialogue canvas, and projectiles |
| [`PrincessSetupBuilder.cs`](./Assets/Scripts/Editor/PrincessSetupBuilder.cs) | `Respawn/Setup Complete Princess (Animator & Components)` | Wires Princess Animator, rescue triggers, and boss victory link |
| [`BugsFixerSetupBuilder.cs`](./Assets/Scripts/Editor/BugsFixerSetupBuilder.cs) | `Respawn/Apply All 4 Bug Fixes & Save Scene` | Re-parents `EventSystem`, enables camera clamping, and re-binds UI buttons |
| [`SceneDebugger.cs`](./Assets/Scripts/Editor/SceneDebugger.cs) | `Respawn/Debug Scene & Background` | Logs scene bounds, hierarchy checks, and entity counts |

</details>

<details>
<summary><strong>Credits & Asset Licenses</strong></summary>

<br>

- **Character Sprites (Hero & Boss):** Modular [Liberated Pixel Cup (LPC)](https://opengameart.org/) assets under OGA-BY 3.0 / CC-BY-SA 3.0 / CC-BY / GPL 3.0. Full per-layer artist attribution is preserved in [`Assets/Sprites/Hero/credits/credits.txt`](./Assets/Sprites/Hero/credits/credits.txt) and [`Assets/Sprites/Villan/credits.txt`](./Assets/Sprites/Villan/credits.txt).
- **Fonts & Icons:** LiberationSans (SIL Open Font License 1.1 — [`LiberationSans - OFL.txt`](./Assets/TextMesh%20Pro/Fonts/LiberationSans%20-%20OFL.txt)) and EmojiOne sample sprites via TextMesh Pro.

</details>

---

## License

Source code is licensed under the **MIT License** — see [`LICENSE`](./LICENSE) for details. Third-party sprites and fonts remain under their respective upstream licenses.
