# Weiss Schnee (MUGEN Character)

## Introduction

**Weiss Schnee** is a MUGEN fighting game character ported from *BlazBlue: Cross Tag Battle*. She is the second character from the RWBY team created for MUGEN by k6666orochi.

Weiss is the heiress of the Schnee Dust Company and a member of Team RWBY. She wields Myrtenaster, a multi-chambered rapier that channels different types of Dust (Ice, Fire, Lightning, etc.) for varied combat techniques. Her fighting style combines precise swordplay with glyph-based magic, allowing her to summon ice pillars, create glyph platforms for mobility, and perform acrobatic aerial attacks.

## Original Creator

- **Author:** k6666orochi
- **Version:** 2.6
- **Source Game:** BlazBlue: Cross Tag Battle
- **MUGEN Version:** 1.0

## Character Storyline

Weiss Schnee is from the animated series *RWBY* by Rooster Teeth. She is the heiress to the Schnee Dust Company, one of the most powerful corporations in Remnant. Despite her privileged upbringing, Weiss left her family to become a Huntress at Beacon Academy, where she joined Team RWBY alongside Ruby Rose, Blake Belladonna, and Yang Xiao Long.

Her Semblance allows her to create glyphs—geometric symbols that can be used for mobility (platforms, dashes), offense (ice shards, pillars), and defense (parries). In BlazBlue: Cross Tag Battle, Weiss fights alongside Ruby in a crossover that brings RWBY characters into the BlazBlue universe.

## Documentation Index

- [docs/log.md](docs/log.md) — Creator update history and version changelogs
- [docs/TRANSLATION.md](docs/TRANSLATION.md) — Spanish-to-English translations (original Leeme.txt content)

---

## System Architecture Analysis

### Fight Mode Overview

Weiss uses the **OHMSBY-style** gameplay framework (v2.0), a tag-team oriented system with:

- **Standard Mode:** Single character via `weiss_k6666orochi.def`
- **Tag Mode:** Uno Tag Team system via `Weiss_unotag.def` (includes `tag_system.cns`)

### File Structure

| File | Purpose |
|------|---------|
| `Weiss.cns` | Main state controller, physics, moves, statedefs |
| `Weiss_common.cns` | Shared states (stand, crouch, walk, jump, etc.) |
| `Helpers.cns` | Helper/projectile states (Ice Shard glyphs, Ice Pillar, Fire Cracker, etc.) |
| `-2-3.cns` | Global states (statedef -2, Ultra Burst, persistent logic) |
| `Weiss.cmd` | Command definitions and state entries |
| `Weiss.air` | Animation definitions |
| `Weiss.sff` | Sprite data |
| `Weiss.snd` / `Weiss-Jp.snd` | Sound (English/Japanese voice) |

### Core Stats

- **Life:** 1100
- **Power:** 2000
- **Attack/Defence:** 100
- **Air Juggle:** 999
- **Air Jumps:** 0 (air dash instead)

---

## Skills and Moves

### Supers (A+B)

| Move | Command | Power | State | Description |
|------|---------|-------|-------|-------------|
| **White Night** (Astral Heat) | D, D, A+B | 2000 | 3900 | Instant kill when opponent ≤25% life |
| **Snow Flurry** | D, DB, B, A+B | 1000 | 3050 | Ice storm super |
| **Glacial Torrent** | D, DF, F, A+B | 1000 | 3000 | Ice wave super |

### Special Moves

| Move | Command | State | Notes |
|------|---------|-------|-------|
| **Snow Globe** | F, D, DF, B | 1200 | Projectile parry |
| **Precision Parry** | D, D, C | 1503 | Requires 500 power |
| **Ice Pillar (A)** | D, D, A | 1500 | Ground pillar |
| **Ice Pillar (B)** | D, D, B | 1501 | Alternate pillar |
| **Ice Shard (A)** | D, DF, F, A | 1300 | Glyph projectile; hold C to change glyph |
| **Ice Shard (B)** | D, DF, F, B | 1309 | Same, hold B to change glyph |
| **EX Ice Shard** | D, DF, F, C | 1370 | 500 power, no existing glyph |
| **Glyph Dash Strike (A)** | D, DB, B, A | 1000 | Single dash |
| **Glyph Dash Strike (B)** | D, DB, B, B | 1003 | Dash with jump |
| **Glyph Dash Triple Strike** | D, DB, B, C | 1017 | 500 power, triple hit |
| **Snowfall (Air A)** | D, DB, B, A | 1301 | Air only |
| **Snowfall (Air B)** | D, DB, B, B | 1303 | Air only |
| **Snowstorm (Air C)** | D, DB, B, C | 1305 | Air only, 500 power |

### Glyph-Dependent Air Moves (near glyph)

| Move | Command | Description |
|------|---------|-------------|
| **Twisting** | U+A | Air spin attack |
| **Piercing** | U+B | Air thrust |
| **Pirouette** | U+C | Air spinning slash |

### System Actions

| Action | Command | State |
|--------|---------|-------|
| **Ultra Burst** | Y+Z | 8050 |
| **Burst** (when hit) | Y+Z (auto) | 8000 |
| **Grab** | Z | 800 (ground), 820 (running), 840 (air) |
| **Roman Cancel** | X (500–1000 power) | 6060 / 6061 |
| **Taunt** | Start | 195 |
| **Dodge** | Y (neutral/back) | 160 |
| **Forward Dodge** | Y + F | 161 |
| **Air Dodge** | Y (air) | 162 |

### Normal Moves

| Input | State | Description |
|-------|-------|-------------|
| 5A–5AAAAA | 200–204 | Standing A combo |
| 5B, 5BB | 210, 211 | Standing B |
| 5C | 220 | Standing C |
| 2A | 400 | Crouching A |
| 2B | 410 | Crouching B |
| 2C | 420 | Crouching C |
| jA, jAA | 600, 601 | Jump A |
| jB, jBB | 610, 611 | Jump B |
| jC | 620 | Jump C |
| 66A, 66B | 203, 211 | Run attacks |

---

## Animation and Helper Architecture

### Helper IDs (Helpers.cns)

- **1350, 1351:** Ice Shard glyph projectiles (Fire Cracker–style)
- **1360:** Ice Shard impact/end state
- **1500, 1501:** Ice Pillar helpers
- **1599:** Ice Pillar variant
- **3959:** Ultra Burst visual helper
- **5070, 5071:** Enemy detection for Ice Shard
- **5120:** Precision Parry state
- **9000:** Tag/partner helper

### Key Statedef Ranges

- **0–170:** Common states (stand, crouch, walk, jump, win/lose)
- **100–105:** Run, back dash
- **160–162:** Dodge
- **195:** Taunt
- **200–220:** Ground normals
- **400–420:** Crouching normals
- **600–621:** Air normals
- **800–840:** Throws
- **1000–1401:** Specials (Glyph Dash, Ice Shard, Ice Pillar, etc.)
- **3000–3052:** Supers (Glacial Torrent, Snow Flurry)
- **3900:** White Night (Astral)
- **5050:** KO
- **6060–6061:** Roman Cancel
- **8050:** Ultra Burst
- **8000:** Burst

### Animation Counterparties

Animations are defined in `Weiss.air` with `[Begin Action N]` blocks. Each action maps to sprite groups in `Weiss.sff`. Key animation groups include:

- **0–12:** Idle, turn, crouch
- **20–21:** Walk
- **40–45:** Jump
- **100–105:** Run, dash
- **160–162:** Dodge
- **170–182:** Win/lose
- **195:** Taunt
- **200–204, 210–211, 220:** Ground normals
- **400–420:** Crouching normals
- **600–621:** Air normals
- **800–840:** Throws
- **1000+:** Specials and supers

---

## Creative Circle License

This character is an edit/adaptation by the original author (k6666orochi) from the source game *BlazBlue: Cross Tag Battle* and the *RWBY* franchise. It is released under the **Creative Circle** license as an edition from the original author for the MUGEN community.

**Credits:**
- OHMSBY (template/base chars)
- Ehm (BlazBlue: Cross Tag Battle sprites)
- DatKofGuy (sound rips)
- Kim SeokJin (palettes)
- holn (AI for Weiss)
- DeathScythe (snow effects for Astral Heat)
- Chris Parker (Persona 5–style explod)
- Mr. Giang (Blake Astral Heat background)
- ILoveMyself (portrait 9000,1)
- CozySquirtle (portrait 9000,0)
