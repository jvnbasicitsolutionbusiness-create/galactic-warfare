# GALACTIC WARFARE: DEFENSE FOR PLANET EARTH

A 2D lane-based tower defense strategy game built with **Phaser 3, JavaScript, Node.js, and Express.js**.

Defend your home from waves of invading alien forces by strategically deploying plant-based defenders across a five-lane battlefield. Generate and collect Plasma Energy (P.E.), construct your defensive formation, eliminate incoming enemies, and survive increasingly difficult campaign missions.

The game features original characters, alien enemies, procedural artwork, projectile-based combat, resource management, campaign progression, and checkpoint saving.

---

## Technologies

- **Frontend:** HTML5, CSS3, JavaScript (ES6)
- **Game Engine:** Phaser 3 v3.80.1 (CDN)
- **Server:** Node.js + Express.js
- **Security:** Helmet, CORS, dotenv
- **Account and Progression Storage:** Google Sheets through the Express/Apps Script API
- **Local Storage:** Account-scoped localStorage cache and guest-session checkpoint storage
- **Audio:** Original PCM WAV music and sound effects
- **Version Control:** GitHub
- **Frontend Hosting:** Vercel
- **Backend Hosting:** Render

## Installation

Install Node.js 20.19 or newer first. npm is included with Node.js.

Install the project's dependencies:

```bash
npm install
```

Create your environment configuration:

```bash
copy .env.example .env
```

Configure the required environment variables in `.env` according to the project's backend configuration.

**Important:**
- `npm install` installs the declared project dependencies, including Express.
- Node.js is a runtime, not an npm dependency.
- The project uses Google Sheets and Google Apps Script for account and progression storage, not MySQL.
- Do not install `node` or `mysql2` through npm.

## npm Commands

```bash
npm start
```

Starts the production server.

```bash
npm run dev
```

Starts the development server with Nodemon automatic restarting.

---

## Project Structure

```text
public/
  index.html              Main menu
  game.html               Main Phaser game interface

  css/
    main.css
    menu.css
    game.css

  js/
    config.js             Centralized configuration, unit,
                          enemy, and level definitions
    main.js               Phaser entry point
    menu.js               Main menu interactions

    game/
      scenes.js           BootScene and GameScene
      characters.js       Character class and factory
      enemies.js          Enemy class and factory
      combat.js           CombatManager
      waves.js            WaveManager
      projectiles.js      Projectile system
      collision.js        Grid and collision helpers
      resources.js        Plasma Energy system
      ui.js               HUD and gameplay interface
      player.js           Player state
      levels.js           Level management
      game.js             Scene registry

  assets/
    sprites/
    backgrounds/
    ui/
    audio/
      music/
      sfx/

server/
  server.js               Express server and API
  auth.js                 Authentication and progression API

Backend/
  apps-script-webhook.js  Google Sheets account and
                          progression storage
```

---

# GAMEPLAY OVERVIEW

## Core Gameplay

Galactic Warfare is a five-lane tower defense strategy game.

The player protects the home side of the battlefield, located on the left, against incoming alien enemies approaching from the right.

The battlefield consists of five horizontal lanes. Players deploy defensive units by selecting their corresponding cards and placing them in available lane cells.

Each defender has its own deployment cost, health, damage, and combat role.

The main objective is to eliminate incoming enemies and survive the scheduled waves without allowing enemies to reach the home side.

### Battlefield Structure

- Five horizontal defensive lanes.
- Player deployment area on the left.
- Enemy approach and spawn side on the right.
- Grid-based defender placement.
- Plasma Energy collection and resource management.
- Enemy movement, attacks, projectiles, and collision detection.

## Core Gameplay Loop

1. Start a campaign mission.
2. Review the reconnaissance information and mission briefing.
3. Deploy when ready.
4. Use the preparation countdown to establish your initial defenses.
5. Generate and collect Plasma Energy.
6. Deploy plant defenders in strategically selected lanes.
7. Eliminate incoming alien enemies.
8. Survive individual enemy approaches and flagged horde waves.
9. Complete the mission's required duration and objectives.
10. Receive the victory or defeat result.

---

# PROTOTYPE FEATURES

## 1. Main Menu

The main menu contains the following interfaces:

- PLAY
- CHARACTERS
- PROFILE
- EXTRAS
- SETTINGS
- CREDITS

These provide the main navigation structure for the game.

## 2. Reconnaissance and Mission Briefing

Before deployment, players can review the mission reconnaissance and briefing.

The player must manually initiate deployment using the DEPLOY button when ready.

A preparation countdown provides an opportunity to establish initial defenses before the enemy assault progresses.

## 3. Five-Lane Battlefield

The main gameplay environment uses five horizontal lanes.

Players must strategically position defenders according to enemy movement and lane coverage.

Defender placement is performed by selecting a unit and clicking an available lane cell.

## 4. Plant Defender System

The game features original plant-based defensive characters.

Each character has individually configured statistics, including:

- Health (HP)
- Attack damage
- Deployment cost
- Combat role
- Attack behavior
- Special abilities, where implemented

### Initial Defender: Fire-Lancer

| Attribute | Value |
|---|---|
| Unit | Fire-Lancer |
| Deployment Cost | 100 P.E. |
| Health | 100 HP |
| Attack Damage | 20 |
| Attack Interval | 2.2 seconds |
| Combat Role | Ranged attacker |
| Projectile | Solar Seed |

Fire-Lancer attacks enemies in its lane by launching Solar Seed projectiles.

The projectile travels toward its target, registers a collision, and applies damage.

## 5. Plasma Energy System

Plasma Energy (P.E.) is the primary resource used to deploy defenders.

Players begin each mission with:

**50 P.E.**

Energy can be obtained through:

- Plasma Energy Generator production.
- Collectible field energy orbs.

### Plasma Energy Generator

| Attribute | Value |
|---|---|
| Deployment Cost | 50 P.E. |
| Production | 25 P.E. |
| Production Interval | 8–12 seconds |

The generator produces Plasma Energy over time.

Players must collect its generated energy to increase their available deployment resources.

### Field Energy Orbs

- Each field orb provides 25 P.E.
- A field orb appears every 12–15 seconds.
- Players must click an orb to collect its energy.

## 6. Enemy System

The enemy forces consist of original alien archetypes with individually configured characteristics.

Enemy attributes include:

- Health
- Movement speed
- Attack damage
- Attack behavior
- Equipment modifiers
- Reward and currency-drop behavior

### Grove Crawler

The Grove Crawler is an implemented enemy archetype.

Its behavior includes:

1. Moving toward the player's home side.
2. Attacking defensive blockers when encountered.
3. Receiving and dealing combat damage.
4. Dying when its health reaches zero.
5. Providing its configured kill reward.

### Enemy Movement

Common scouts use a baseline movement speed of:

**12 pixels per second (1.0×).**

Other alien archetypes retain their individually configured movement speeds.

Bicycle equipment doubles the equipped enemy's base movement speed.

## 7. Combat and Projectile System

The combat system manages interactions between defenders and invading aliens.

Its responsibilities include:

- Target detection.
- Attack intervals.
- Projectile creation.
- Projectile movement.
- Collision detection.
- Damage application.
- Health reduction.
- Enemy elimination.
- Combat rewards.

The Fire-Lancer's Solar Seed projectile is an example of the ranged combat implementation.

## 8. Wave Management

The WaveManager controls enemy approaches, flagged horde waves, wave progression, and associated countdowns.

Gameplay includes:

- Individual enemy approaches.
- Scheduled horde waves.
- Wave notifications and banners.
- Between-wave countdowns.
- Major wave progression.
- Mission completion evaluation.

The campaign uses difficulty-specific enemy arrival intervals and target mission durations.

## 9. Victory and Defeat

### Victory Screen

**LEVEL COMPLETE**

Available options:

- PLAY AGAIN
- MAIN MENU

Victory is awarded after the required mission conditions are fulfilled.

If all scheduled waves are eliminated before the target mission duration, victory waits until the target duration is reached.

### Defeat Screen

**GAME OVER**

Available options:

- RETRY
- MAIN MENU

The player loses when an enemy reaches the home side of the battlefield on the left.

---

# CAMPAIGN COMBAT BALANCE

Campaign balance is based on individually configured defender and enemy statistics.

Unit health, attack damage, combat role, and deployment costs are not automatically increased simply because a unit has a higher unlock level.

### Defender Balance

| Defender | Deployment Cost | Health | Damage |
|---|---:|---:|---:|
| Plasma Energy Generator | 50 P.E. | Unit-specific | Production |
| Fire-Lancer | 100 P.E. | 100 HP | 20 |

The Level 1 Bomb Man reward has a deployment cost of 120 P.E.

The Bomb Man's other combat statistics remain unit-specific.

### Enemy Balance

Enemy health is normalized by class after enemy definitions load.

This normalization must be considered when configuring brute and boss health values.

Important configured examples:

| Enemy | Health |
|---|---:|
| Beacon Brute | 1,200 HP |
| Level 50 Rift Matriarch | 50,000 HP |

These values must remain consistent with the enemy normalization process.

### Enemy Movement Balance

- Common scout baseline: 12 px/s.
- Other alien archetypes retain their configured movement speeds.
- Bicycle equipment doubles the equipped enemy's base speed.

---

# MISSION PACING AND DIFFICULTY

Campaign missions use the midpoint of each requested time range as their target completion time.

Enemy approaches and flagged horde waves have separate difficulty-based arrival intervals.

The campaign timeline follows the target runtime, while its progression markers illuminate as major waves are cleared.

Completing all waves early does not immediately end the mission. Victory waits for the target runtime.

| Difficulty | Individual Approach Interval | Flagged Horde Intervals | Target Duration |
|---|---|---|---|
| Easy | 10–15 seconds | 20–30 seconds | 10 minutes |
| Moderate | 12–20 seconds | 15–20 seconds; final 20–30 seconds | 16 minutes |
| Medium | 14–23 seconds | 8–10, 12–15, then 20–30 seconds | 22 min 30 sec |
| Hard | 18–29 seconds | 5–10, 12–15, 15–20, then 20–30 seconds | 35 minutes |
| Expert | 26–39 seconds | 5–10, 8–12, 12–15, 15–20, then 20–30 seconds | 52 min 30 sec |
| Impossible | 34–36 seconds | 34–36 seconds | 30-minute assault + 5-minute boss phase |

### Target Completion Ranges

| Difficulty | Target | Requested Range |
|---|---:|---:|
| Easy | 10 minutes | 9–11 minutes |
| Moderate | 16 minutes | 14–18 minutes |
| Medium | 22 min 30 sec | 20–25 minutes |
| Hard | 35 minutes | 30–40 minutes |
| Expert | 52 min 30 sec | 45–60 minutes |
| Impossible | 35 minutes | 30-minute assault + 5-minute boss phase |

**Impossible difficulty:** The assault lasts 30 minutes, followed by a separate five-minute boss phase.

---

# CURRENCY DROP SYSTEM

Enemies can drop currency items after being eliminated.

Each enemy can drop a maximum of one currency item.

There is a 70% chance that an eliminated enemy drops nothing.

### Currency Drop Rates

| Drop Type | Probability |
|---|---:|
| No currency | 70% |
| Silver | 15% |
| Gold | 8% |
| Emerald | 4% |
| Diamond | 2% |
| Wealth Bag | 1% |
| **Total** | **100%** |

The currency system uses individually configured drop probabilities.

The five currency categories collectively represent a 30% chance of receiving a currency item.

---

# SAVE SYSTEM AND PROGRESSION

The game supports checkpoint saving for registered accounts and guest sessions.

### Save & Quit

Save & Quit checkpoints the active mission, including:

- Selected campaign level.
- Deployed defensive units.
- Current resources.
- Wave progression state.
- Elapsed mission runtime.

Registered accounts use account-associated progression storage.

Guest sessions use local checkpoint storage.

Guest checkpoints are cleared when the guest logs out.

### Restart Level

Restart Level clears the active checkpoint and restarts the selected level from its initial state.

This ensures that restarting a mission does not simply resume its previous saved battlefield.

### Account and Progression Storage

The project uses Google Sheets through Google Apps Script and the Express API for account and progression operations.

An account-scoped localStorage cache supports local data access and checkpoint handling.

---

# USER ACCOUNT AND BACKEND ARCHITECTURE

The game separates its frontend, backend, and account-storage responsibilities.

### Frontend

- HTML5
- CSS3
- JavaScript
- Phaser 3

### Backend

- Node.js
- Express.js
- Helmet
- CORS
- dotenv

### Account and Progression Storage

- Google Apps Script
- Google Sheets
- Account-scoped localStorage cache

The backend handles API requests and communicates with the Google Apps Script integration for account and progression operations.

---

# AUDIO SYSTEM

The game uses original background music and individual sound effects.

All audio is stored in PCM WAV format.

### Audio Directories

```text
public/
  assets/
    audio/
      music/
      sfx/
```

### Audio Features

- Loading-screen background music.
- Authentication background music.
- Main-menu background music.
- Individual battle-environment music.
- Individual interaction sound effects.
- Sound muting and re-enabling.
- Automatic track selection based on the visited page or battle environment.

### Audio Generation

Original audio files can be regenerated using:

```bash
node tools/generate-original-music.js
```

The project uses original recordings generated for the game, without third-party recordings or samples.

### Browser Audio Restrictions

Some browsers block audible autoplay until the player interacts with the page.

When this happens, players can use the loading-screen sound control or interact with the page to allow playback to retry.

---

# ART AND VISUAL DESIGN

The game uses original, procedurally generated artwork.

The Phaser Graphics system provides procedural character and environment artwork for the current prototype.

The project is organized to support additional original sprite sheets and visual assets.

### Asset Integration

Sprite sheets can be integrated by updating the asset definitions in:

```javascript
GW.ASSETS
```

The corresponding assets can then be loaded through:

```javascript
BootScene.preload()
```

This allows the game to expand its visual content without requiring a complete restructuring of its gameplay architecture.

---

# DEVELOPMENT ROADMAP

The original development phases are reorganized below to distinguish existing functionality from future improvements.

### Phase 1 — Core Gameplay Prototype

- Five-lane battlefield.
- Plant defender deployment.
- Enemy movement and attacks.
- Projectile combat.
- Plasma Energy collection and production.
- Enemy wave management.
- Victory and defeat screens.
- Initial campaign combat balancing.
- Procedural character artwork.
- Modular JavaScript architecture.

### Phase 2 — Expanded Game Content

- Additional plant defenders.
- Additional alien enemies.
- More campaign levels.
- Original character artwork.
- Additional combat mechanics.
- Expanded difficulty and enemy balancing.

### Phase 3 — Account and Authentication Improvements

- User account management.
- Gmail OTP authentication.
- Improved player profiles.
- Authentication and session improvements.

### Phase 4 — Cloud Progression Improvements

- Expanded account-based cloud saving.
- Improved checkpoint synchronization.
- Account data consistency.
- Reliable progression recovery.

### Phase 5 — Complete Game Interface and Player Features

- Achievements.
- Expanded settings.
- Additional profile features.
- Improved user interface.
- Additional player customization.
- Complete menu and gameplay polish.

### Phase 6 — Deployment and Mobile Integration

- Production deployment improvements.
- Cross-device compatibility.
- Responsive gameplay interface.
- MIT App Inventor WebViewer integration.
- Mobile gameplay testing and optimization.

---

# ORIGINALITY AND COPYRIGHT

All game content is original.

Galactic Warfare: Defense for Planet Earth is an independently developed tower defense project.

No character artwork, sprites, backgrounds, music, or other commercial game assets from Plants vs. Zombies or other commercial games are used.

The current prototype uses procedurally drawn Phaser Graphics as character placeholders.

Future artwork and sprite sheets will be developed as original assets for the game.

---

# PROJECT NOTES

- This project is built around a five-lane tower defense gameplay system.
- The player must manage Plasma Energy carefully to establish and maintain defenses.
- Each defensive unit has its own combat statistics and deployment cost.
- Alien enemy classes have individually configured movement and combat characteristics.
- Mission difficulty determines the pacing of individual enemy approaches and flagged horde waves.
- Campaign victory is evaluated using both wave progression and target mission duration.
- Save & Quit and Restart Level have different checkpoint behaviors.
- The project uses a modular JavaScript architecture to separate gameplay responsibilities.
- The current prototype is Part 1 of a larger development process.

**GALACTIC WARFARE: DEFENSE FOR PLANET EARTH**

*Defend your home. Deploy your forces. Survive the invasion.*
