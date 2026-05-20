# 🌍 Open World – Multi-Biome Environment
> A 3D open world built in Unity featuring multiple biomes, dynamic weather, a full day/night cycle, NPCs, and interactive world systems.

---

## 📸 Screenshots

| Desert Biome – Golden Hour | Forest Biome – Atmospheric Fog |
|---|---|
| ![Desert Biome](screenshots/desert_biome.png) | ![Forest Biome](screenshots/forest_fog.png) |

| Night Cycle – Full Moon | Water & Lake System |
|---|---|
| ![Night Cycle](screenshots/night_cycle.png) | ![Water System](screenshots/water_lake.png) |

| Dense Forest – Daylight | Rain Biome – Blue Atmosphere | World Overview |
|---|---|---|
| ![Dense Forest](screenshots/dense_forest.png) | ![Rain Biome](screenshots/rain_biome.png) | ![World Overview](<img width="1600" height="750" alt="WhatsApp Image 2026-05-20 at 16 00 56" src="https://github.com/user-attachments/assets/c2b1a8d5-cfa9-4832-9638-186dc436263c" />) |

---

## 🎮 Overview

This project is a solo-built open world environment in Unity, created to explore and implement complex real-time systems including multi-biome terrain, dynamic environmental effects, NPC behaviour, and interactive world mechanics. Every system was designed, implemented, and iterated on independently.

The world features a handcrafted terrain with distinct biomes, a navigable road network, a mini town, lakes with water shaders, and a full day/night cycle — all running simultaneously within a single scene.

---

## ⚙️ Systems & Features

### 🗺️ Terrain & Biomes
- Handcrafted 3D terrain using Unity's Terrain tools with height sculpting, smoothing, and texture painting
- **4+ distinct biomes**: snow-capped mountains, desert/arid zones, dense forest, and open grassland
- Biome-specific vegetation, ground textures, rock formations, and environmental density
- Road network connecting biomes with a navigable path through the world
- Lake and water body placement with surrounding environment design

### 🌊 Water System
- Animated water surface with real-time reflections and wave simulation
- Shoreline foam and edge blending
- Visually distinct water behaviour across different lighting conditions (day, night, rain)

### ☀️ Day / Night Cycle
- Full dynamic day/night cycle with smooth directional light transitions
- Skybox changes across time of day: dawn, midday, dusk, and night
- Full moon system with moonlight casting and star-filled night sky
- Lighting affects all biomes, water surfaces, and fog in real time

### 🌧️ Weather & Particle Systems
- Rain particle system with realistic droplet density and directional fall
- Weather affects atmospheric fog density and colour tone
- Biome-specific atmospheric fog with volumetric depth
- Environmental haze and light scattering across different biomes

### 🔊 Environmental Audio
- Ambient soundscapes tied to biome zones (forest ambience, wind, water)
- Weather audio: rain sounds triggered and faded with the particle system
- Audio transitions between biome regions as the player moves through the world
- Sound effects for interactive elements including the summoning circle

### 🧙 Interactive Systems
- **Summoning circle teleportation**: trigger-based teleportation mechanic using a visual summoning circle
- Event-driven trigger zones managing teleportation, audio transitions, and biome-specific effects
- Game state management handling environmental transitions smoothly

### 🏘️ NPC & Town Systems
- Multiple NPCs placed throughout the world with basic behaviour
- Mini town built within the world featuring structures, roads, and layout design
- Scene composition managing performance with high object density

---

## 🛠️ Built With

| Technology | Usage |
|---|---|
| **Unity** | Game engine, terrain tools, scene management |
| **C#** | All gameplay and systems scripting |
| **Unity Terrain Tools** | Biome sculpting, texture painting, foliage placement |
| **Unity Particle System** | Rain, atmospheric effects, summoning circle VFX |
| **Unity Audio System** | Ambient audio, weather audio, trigger-based sound zones |
| **Unity Shader Graph / Materials** | Water surface, atmospheric fog, lighting materials |

---

## 📁 Repository Structure

```
open-world-unity/
│
├── Assets/                  # ⚠️ Not included — see note below
├── Packages/                # Package dependencies
├── ProjectSettings/         # Unity project settings
├── screenshots/             # Project screenshots
└── README.md
```

> ⚠️ **Note on Assets folder:** The `Assets/` folder (~4GB) is not included in this repository due to file size limits. It contains third-party assets, terrain textures, vegetation packs, and audio files. The `Packages/` and `ProjectSettings/` folders are included so the project structure and dependencies are fully documented.
>
> If you want to run the project locally, you will need to reimport the asset packages used. The full asset list is documented below.

---

## 📦 Dependencies & Packages

All package dependencies are tracked in `Packages/manifest.json`. Key packages used:

- Unity Terrain Tools
- Universal Render Pipeline (URP) or Built-in Render Pipeline
- Unity Particle System (built-in)
- Unity Audio (built-in)
- Post Processing Stack

> Check `Packages/manifest.json` for the complete and exact list of packages and versions.

---

## ⚠️ Known Issues

- **Project crash on load**: If the project crashes when opening, delete the `Library/` folder from the project root and reopen in Unity. Unity will rebuild it automatically. This is a common issue when the Library folder becomes outdated or mismatched with the Unity version.
- **Unity version**: This project was built in a specific Unity version. Opening in a different version may cause material or shader warnings. Check `ProjectSettings/ProjectVersion.txt` for the exact version used.
- **Missing assets**: Without the Assets folder, the project will show missing references. This is expected — see the Assets note above.

---

## 🎬 Demo

> Video demos recorded during development are available in the repository's `/screenshots` folder or linked below.
> *(Add your YouTube link here once uploaded)*

---

## 👤 Author

**Harsh Laskar**
- GitHub: [github.com/Harsh-Nova-190](https://github.com/Harsh-Nova-190)
- LinkedIn: [linkedin.com/in/harsh-laskar-250b92360](https://linkedin.com/in/harsh-laskar-250b92360)
- Email: official.harsh.190@gmail.com

---

## 📄 License

This project is for portfolio purposes. Third-party assets used in this project belong to their respective owners and are not redistributed in this repository.
