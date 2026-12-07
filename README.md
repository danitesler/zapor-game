# ZAPOR — Zaporizhzhia: Punch Or Run

![ZAPOR cover art](assets/ui/splash.png)

**ZAPOR** reads from the full name: **ZA**porizhzhia: **P**unch **O**r **R**un. You are in Zaporizhzhia, trouble finds you, and you have two options.

A stylized GTA: Chinatown Wars-style (tilted chase camera) open-world action-driving game recreating **Greater Zaporizhzhia, Ukraine** as a **1:1 GTA Island** (`44.1 × 39.6 km`) surrounded by endless water, starting on **вулиця Залізнична (Zaliznychna St)**.

Built in **Godot 4.8 (Forward+ / Vulkan / Metal)** with real OpenStreetMap 1:1 roads and buildings, real SRTM 30m elevation, dynamic chunk streaming, procedural SFX, and original fictional radio stations.

## Download

Download the latest release from the [Releases page](https://github.com/danitesler/zapor-game/releases/latest).

### Windows
- Run `ZAPOR-Setup-<version>.exe` — installs per user (`%LOCALAPPDATA%\Programs\ZAPOR`), no admin rights required.
- The installer is unsigned, so Windows SmartScreen will show a warning. Click **More info**, then **Run anyway**.
- Installed copies check for new releases automatically on launch and verify both SHA-256 and RSA signature before updating.

## 1:1 Greater Zaporizhzhia GTA Island

- **Exact Island Coverage:** Central Zaporizhzhia (**Zhovtnevyi / Oleksandrivskyi**, Voznesenivskyi, Zavodskyi, Shevchenkivskyi, Komunarskyi / Kosmos), **Khortytsia Island**, **Right Bank / Baburka**, **Zaporizhzhia International Airport (2,500m Runway 02/20)**, **Vilniansk**, **Balabyne**, **Kushuhum**, and **Malokaterynivka** — dropping into endless animated ocean outside the island coastline.
- **Real Data Scale:** **1,004** `1000 × 1000 m` streaming chunks, **6,230** clipped OSM roads (including 216 elevated bridge segments over the Dnipro), **46,909** extruded 1:1 building footprints, **903** railway tracks (Zaporizhzhia-2 railyard), **184** tramways, **119** aeroways, **1,732** parks, **33** named landmarks, and real **SRTM 30m** elevation.
- **Start Location:** **вулиця Залізнична** beside **СТО «Дані»** (functional drive-in Pay'n'Spray that repairs, repaints & clears Wanted Stars for `₴250`) and Dani's **ЗАЗ-968М «Запорожець»**.
- **Live Systems:** Tatra T3 **Tram #3** riding the real 819-point OSM tram line, road-following ambient traffic (ZAZ-968M, Tavria, Lanos Taxi, Bogdan #61 Marshrutka, VAZ-2109), dynamic 5-star **Patrol Police 102**, GTA water splash & road respawn, and 3 fictional radio stations (**Булава**, **Під'їзд FM**, **Екстра Денс**).

## Core Crew & Missions

- **Playable Trio (`1` / `2` / `3` or `C`):**
  - **ДАНІ (Dani)** — Wheelman & owner of СТО «Дані».
  - **АЛЕКО (Aleko)** — Old City fixer & heavyweight brawler.
  - **СВЯТ (Svyat)** — ZNU / Mashynka pirate FM operator.
- **Local Contacts:** **Оксана (Oksana)** at Magara Theater, **Богдан (Bogdan)** at Ploshcha Voli / Airport, and **Баба Галя (Baba Halya)** serving hot **Борщ і Насіння** (full HP + armor).
- **5 Island-Wide Story Missions + 10 Golden Cossack Bulavas + Street Food Pickups.**

## Controls

| Action | Keyboard / Mouse | Gamepad |
|---|---|---|
| Move / Drive | `WASD` or Arrow Keys | Left Stick |
| Turn View (on foot: character too) / Recentre | Right Mouse Drag / `V` | Right Stick / Click Right Stick |
| Sprint (on foot) | `Shift` | — |
| Enter / Exit Car / Talk | `F` or `E` | `Y` |
| Handbrake Drift / Attack | `Space` or Left Click | `A` |
| Switch Weapon (Fists / Cossack Bulava / Bazaar Firecrackers) | `Q` | — |
| Switch Playable Hero (Dani / Aleko / Svyat) | `1` / `2` / `3` or `C` | `LB` |
| Cycle radio (`104.8` / `95.9` / `107.7` / Off) | `R` | `RB` |
| Horn | `H` | — |
| Cycle Time of Day (Sunset / Night / Morning) | `N` | — |
| Street Camera (low view behind you) on / off | `T` | — |
| Full Interactive Island Map (`[Tab]` Full Island / Old City zoom, click GPS) | `M` | `Back` |
| Pause, Quests, Settings & Credits | `Esc` | `Start` |

## Credits & Data Attribution

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, licensed under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- Terrain elevation from AWS Terrain Tiles (SRTM / GMTED2010 courtesy of USGS, EU-DEM via Copernicus, ETOPO1 via NOAA).
- Built with [Godot Engine](https://godotengine.org) (MIT).
- Radio broadcasts generated with ElevenLabs (elevenlabs.io).

Full credits and third-party notices are in [CREDITS.md](CREDITS.md) and inside the game (**Pause → Settings → Подяки та ліцензії**).

## License

ZAPOR is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE) — free for personal and non-commercial use with attribution. ZAPOR may introduce paid features or go commercial in the future.
