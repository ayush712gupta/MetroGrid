# METRO GRID — Living Open-World WebGL Sandbox

![METRO GRID Cover](https://i.postimg.cc/4468S5Yk/cover.jpg)

**METRO GRID** is a browser-based, GTA-inspired 3D open-world sandbox prototype built with **Babylon.js**, **Cannon.js**, **Yuka.js**, and **Howler.js**. Explore a 4×4 city grid across four districts, interact with any citizen, recruit a crew, drive or carjack six vehicle classes, take taxi fares and street jobs, and evade witness-triggered police pursuits.

---

## Quick Start

1. **Open via Cover Page:** Launch [`index.html`](index.html) in Chrome, Edge, or Firefox and click **PLAY METRO GRID**.
2. **Or Launch Game Directly:** Open [`MetroGrid.html`](MetroGrid.html) directly in a browser (internet connection required on load to fetch the CDN game libraries).
3. Optional local server:
   ```powershell
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080/`.

---

## Project Files

| File | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | Game cover & launch page with cover art, district overview, and quick controls |
| [`cover.svg`](cover.svg) | Split-panel vector key-art cover banner |
| [`MetroGrid.html`](MetroGrid.html) | Complete playable 3D WebGL game prototype |
| [`README.md`](README.md) | Project documentation, mechanics, and controls reference |

---

## Districts & City Services

The city spans a 4×4 block grid (`±175m` play bounds) divided into four quadrants:

| District | Quadrant | Landmarks & Services |
| :--- | :--- | :--- |
| **Westside Safehouse** | Southwest | Enterable Safehouse doorway — **Rest & Save** (Free: full HP, +6h clock, clears `1★`), **Armor Stash** (`$50` for +50 Armor) |
| **Downtown Plaza** | Northwest | Glass skyscrapers, central walkable park with fountain, trees, and pedestrian hangout area |
| **Neon Strip** | Northeast | **24/7 Gear Mart** (Medkit `$40`, Kevlar Vest `$80`, Pistol + 24 Ammo `$120`, Ammo Pack `$45`) & **Moda Disguise** (`$60` new outfit + clears Wanted heat) |
| **Auto & Docks** | Southeast | **Turbo Respray Garage** (`$75` repair + respray car + clears Wanted heat), stunt jump ramp, shipping containers, and explosive red barrels |

---

## Gameplay Systems

### 1. Universal Citizen Interaction (`[E]`)
Walk near any adult resident (civilians, shopkeepers, mechanics, street crew, or officers) and press **`E`** to open the interaction menu (use mouse or keys **`1`–`6`**):
- **`1` Talk / Chat:** Builds disposition and shares city tips.
- **`2` Gift Cash (`$25`):** Raises disposition toward `Friendly`.
- **`3` Recruit to Crew / Dismiss:** Recruit up to **3 crew allies** (`Friendly` status or `$75` hire fee). Crew members follow you using Yuka steering, ride in your vehicle, and fight enemies alongside you.
- **`4` Buy Street Tip (`$50`):** Marks a randomized stash/courier drop on your radar for a `$210–$240` payout.
- **`5` Intimidate / Extort:** Timid/Friendly citizens surrender and drop cash (`$35–$100`); Bold/Crew NPCs fight back. Alerts nearby witnesses.
- **`6` Strike / Brawl:** Starts a melee fight.

### 2. Witness & Wanted System (`1★`–`5★`)
- Crimes (fighting, shooting, carjacking, barrel blasts) alert nearby witnesses within sight range.
- A witness pulls out a phone and triggers a **3.4-second 911 alert bar** (`WITNESS CALLING POLICE!`). Stop them or get away before the call completes to prevent heat.
- Wanted stars escalate response from foot officers to patrolling **Police Cruisers** with flashing red/blue lightbars and spatial sirens.
- Break line of sight for **14 seconds** to evade—or lose heat immediately via **Moda Disguise** (`$60`) or **Turbo Respray Garage** (`$75`).

### 3. Vehicles & Jobs
Six vehicle types spawn parked or in live Yuka-driven traffic:
- **Compact Sedan** (`maxSpeed: 28`)
- **V8 Muscle** (`maxSpeed: 36`, twin racing stripes, Shift nitro boost)
- **Neon Apex** (`maxSpeed: 43`, high-speed supercar, Shift nitro boost)
- **Heavy Pickup** (`maxSpeed: 25`, high mass)
- **Metro Cab** (`maxSpeed: 29` — press **`T`** inside to pick up Taxi Fares worth `$95–$110`)
- **Police Cruiser** (`maxSpeed: 37` — press **`Q`** to toggle flashing lightbars)

---

## Controls

| Input | On Foot | In Vehicle |
| :--- | :--- | :--- |
| **`W` `A` `S` `D` / Arrows** | Move relative to camera | Throttle, reverse, steer |
| **`Shift`** | Sprint | Nitro boost (V8 Muscle & Neon Apex) |
| **`Space`** | — | Handbrake drift + tire skid audio |
| **Mouse / Right-Drag** | Orbit camera (click canvas for pointer lock) | Orbit camera |
| **`E`** | Open NPC Interaction or Shop/Zone menu (`1`–`6` hotkeys) | Use Turbo Respray Garage pad |
| **`F`** | Enter or Carjack nearest vehicle | Exit vehicle |
| **`1` / `2`** | Equip Fists / Pistol | — |
| **Left Click** | Punch / Shoot Pistol | — |
| **`T`** | — | Start Taxi Fare job (in Metro Cab) |
| **`Q` / `R` / `H`** | — | Police Siren (`Q`) / Cycle Radio (`R`) / Horn (`H`) |
| **`V`** | Toggle 3rd-Person / 1st-Person view | Toggle 3rd-Person / 1st-Person view |
| **`K`** | Cycle Day → Sunset → Midnight → Rain | Cycle Day → Sunset → Midnight → Rain |

---

## Tech Architecture

- **Rendering & World (`Babylon.js` + `babylonjs.materials`):** Merged static city block geometry, procedural `DynamicTexture` roads/buildings/neon signs, `GlowLayer` emissives, `DirectionalLight` PCF shadows, `SkyMaterial` 24-hour atmosphere, and `ParticleSystem` weather.
- **Physics (`Cannon.js`):** Rigid-body street cones, crates, and detonating red barrels reacting to vehicle impacts and explosions.
- **AI Steering (`Yuka.js`):** `EntityManager` driving looping city road traffic and sidewalk wandering/fleeing/pursuing behaviors.
- **Audio (`Howler.js`):** Synthesized WAV sound effects encoded to `Blob` URLs on startup, 3D spatialized sound positioning, RPM-modulated engine/skid loops, and two procedural synth radio stations (*Neon Synthwave FM* and *Metro Bass FM*).
- **Persistence:** Saves cash and pistol ammo automatically to `localStorage` under `metro_grid_save`.
