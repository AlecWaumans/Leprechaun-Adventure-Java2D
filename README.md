# Leprechaun Adventure (Lutin-Game)

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Language](https://img.shields.io/badge/language-Java-blue)
![Build System](https://img.shields.io/badge/build-Maven-orange)
![UI](https://img.shields.io/badge/UI-Swing-informational)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Overview

**Leprechaun Adventure** is a 2D top‑down game built in **Java** using **Swing**/**Java2D**.  
It follows a clean, modular structure with components for rendering, input, collision, tiles, entities, items, monsters, UI, and audio.  
The project was developed as a **learning exercise** to understand how assets and resources are organized to build a complete game.

**Short description :**  
*Leprechaun Adventure is a Java/Maven 2D top‑down game using Swing/Java2D. It features an entity‑component style architecture (player, monsters, objects), tile maps, collision detection, UI, and sound. The project was built for learning, adapted from a YouTube tutorial with custom changes and assets.*

---

## Project Structure

```
src/main/java/
├─ Main/                # Game bootstrap, panel, loop, input, sound, UI
│  ├─ Main.java         # Entry point (JFrame + GamePanel)
│  ├─ GamePanel.java    # Game loop, update/draw, scaling
│  ├─ KeyHandler.java   # Keyboard input
│  ├─ CollisionChecker.java
│  ├─ AssetSetter.java  # Spawns objects/NPCs
│  ├─ UI.java           # HUD, dialogues, menus
│  └─ Sound.java        # Audio (SFX, music)
├─ Entity/              # Base entity & player
│  ├─ Entity.java
│  └─ Player.java
├─ Object/              # Collectibles & interactables (keys, doors, chests, etc.)
├─ monster/             # Enemy implementations
├─ tile/                # Tile/TileManager, map loading
├─ tile_interactive/    # Breakable/cuttable tiles, etc.
├─ environment/         # Weather/light, world effects
├─ ai/                  # Simple AI helpers (if present)
└─ data/                # Save/config structures

resources/
├─ tiles/, objects/, player/, monster/  # PNG sprite sheets & icons
├─ sound/*.wav                           # Audio
└─ maps/*.txt                            # Tilemap definitions

pom.xml
```
---
## Visuals
![Menu](Img/Menu.jpeg)
![MenuOption](Img/Menu3.jpeg)
![Game Demo](Img/demo.gif)

---

## Getting Started

### Requirements
- **Java 17+** (project targets Java 18 in `pom.xml`, adjust if needed)
- **Apache Maven**

### Build
```bash
# Clone
git clone https://github.com/yourusername/Lutin-Game.git
cd Lutin-Game

# Build (skip tests if none configured)
mvn -q -DskipTests package
```

### Run
Choose one of the following depending on your setup:

```bash
# 1) Run with Maven exec (recommended during dev)
mvn -q exec:java -Dexec.mainClass="Main.Main"

# 2) Run compiled classes directly
java -cp target/classes Main.Main

# 3) If you package a runnable jar (configure shade or javafx:jar)
java -jar target/Lutin-Game.jar
```
> Note: The provided `pom.xml` includes a JavaFX plugin template.  
> This game uses **Swing/Java2D**; you may remove or adapt the JavaFX plugin, or configure a shaded jar.

---

## Gameplay & Controls

- **Movement**: Arrow keys / WASD  
- **Interact / Pickup**: Enter / E (depending on implementation)  
- **Pause / Menu**: ESC / P  
- **Objectives**: Collect items, unlock doors, avoid monsters, reach goals.

---

## Features

- Tile‑based world with scalable resolution
- Entity system (player, monsters, objects)
- Collision detection (tiles & entities)
- UI: HUD, dialogues, menus
- Audio: SFX/Music via Java Sound
- Config/data files for maps and world state

---

## Testing

If you add tests:
```bash
mvn test
```

---

## Assets

- Sprites in `resources/*` (PNG, TTF, OTF)  
- Maps in `resources/maps/*.txt`  
- Sounds in `resources/sound/*.wav`

> Ensure you have permission to use each asset. Replace tutorial assets with your own or with properly licensed alternatives when publishing.

---

## Learning Source & Attribution

This project was built primarily as a **learning exercise** and is **inspired by** the following tutorial playlist:  
https://www.youtube.com/watch?v=om59cwR7psI&list=PL3aknd4iLtbTG6y45mv0foXMCo8H5V6yu

I implemented the project by following the videos closely and made **custom changes** (assets, characters, minor logic).  
If you reuse this repository, please keep proper **attribution** to the tutorial author and verify any **license constraints** for code and assets from the original source.

> **Important:** The MIT license here covers **my contributions**. Code or assets originating from the tutorial or third parties may have different licenses. Review the tutorial’s license and replace assets as needed for distribution.

---

## Author

**Alec Waumans**  
Industrial Computer Science student

---

## License

Released under the **MIT License**. See the [LICENSE](LICENSE) file.  
Please read the note in **Attribution** regarding third‑party code/assets.

---

## Contributing

1. Fork the repo  
2. Create a feature branch (`feat/...`)  
3. Commit with conventional messages  
4. Open a PR with description & screenshots

---

## Roadmap (suggested)

- Replace all tutorial assets with original or CC‑licensed ones
- Add unit tests (collision, AI, item interactions)
- Add save/load system
- Export as runnable fat‑jar
- Add controller support
