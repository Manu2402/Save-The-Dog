# Save The Dog

*A 2D RPG built on a custom C# engine layer, where you rescue a dog trapped in a locked house.*

![C#](https://img.shields.io/badge/language-C%23-239120)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4)
![OpenGL](https://img.shields.io/badge/graphics-OpenGL-5586A4)
![License](https://img.shields.io/badge/license-MIT-green)

![Gameplay screenshot 1](https://github.com/user-attachments/assets/3ca15114-4776-4965-9e70-227dc49bca45)
![Gameplay screenshot 2](https://github.com/user-attachments/assets/1d859a1e-897c-45dd-b0cd-d039d64d35f1)
![Gameplay screenshot 3](https://github.com/user-attachments/assets/f628726d-5e69-4bc4-9aeb-bb63ada8cd49)
![Gameplay screenshot 4](https://github.com/user-attachments/assets/fda2ce8d-6b6b-4b84-bfaf-ced92d93d475)

## 🔎 overview/

**Save The Dog** is a 2D RPG where you explore a small town, talk to NPCs, interact with the environment and eventually free a dog locked inside a house.

- **Why:** I built it in about 30 days as the final exam project for the first year of the "Video Game Programming" course at AIV (Accademia Italiana Videogiochi).
- **Engineering focus:** Beyond making a game, the brief asked me to show that I could assemble a working one from low-level building blocks (a barebones 2D rendering and audio library), without a full-featured engine.
- **What I learned:**
  - How to bring several unrelated systems (pathfinding, a state machine, custom physics, a Tiled map importer, UI) together into one coherent game loop.
  - What it takes to go from "a bunch of working prototypes" to a finished game, playable from start to finish, under a hard deadline.
- **Status:** Complete. It was a scoped exam project and isn't under ongoing development.

## 🕹️ functional/

### Quick start

1. Clone the repo.
2. Open `LastProject.sln` in Visual Studio.
3. Restore the NuGet packages (Aiv.Fast2D, Aiv.Audio, OpenTK, NVorbis and their dependencies).
4. Build and run. It's Windows only, since it targets .NET Framework 4.8.

No standalone playable build is currently published.

### Usage

- **Left mouse click:** move (point-and-click movement, driven by pathfinding)
- **Enter:** interact

### Tech stack

- C#, targeting .NET Framework 4.8
- [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D), the minimal 2D rendering framework used in AIV's coursework, which sits on top of OpenGL via OpenTK
- [Aiv.Audio](https://www.nuget.org/packages/Aiv.Audio) for audio playback, backed by NVorbis for Ogg decoding
- OpenTK / OpenGL as the rendering backend
- [Tiled](https://www.mapeditor.org/) for building the game's maps, with a hand-written parser that reads Tiled's exported XML directly (no third-party Tiled library)

## ⚙️ technical/

### Architecture

Aiv.Fast2D only provides low-level rendering and window primitives, so I had to write most of the "engine" layer from scratch:

- A `GameObject` / `Component` base pair, with a set of small interfaces (`IDrawable`, `IUpdatable`, `IInteractable`, `IMapScene`) that define what each manager is allowed to care about.
- A handful of single-responsibility managers (`DrawMgr`, `GfxMgr`, `UpdateMgr`, `InteractMgr`, `PhysicsMgr`, `CameraMgr`). Each one owns a cross-cutting concern such as rendering, per-frame updates, interaction dispatch, physics stepping or the camera.
- A static `Game` class for the global state that has to survive scene transitions: current scene, player position, speed and energy, and collected items like the key, boots and pickaxe. Scenes themselves are created and torn down independently.
- Scenes split into `PlayScenes` (`MainScene`, `PlayerHouseScene`, `PrincessHouseScene`, `DogHouseScene`, `UndergroundScene`) and menu scenes (`TitleScene`, `WinScene`, `GameOverScene`), all deriving from a shared `Scene`/`MapScene` base.

### Key algorithms & data structures

- **Tiled map parsing:** A small custom reader (`TmxMap` / `TmxLayer` / `TmxTileset`) parses Tiled's exported XML directly into the game's own map representation.
- **Pathfinding:** A* implemented by hand. `Map` builds a `Node` graph from the tile grid with 4-directional adjacency, and a `PriorityQueue` drives the search. The queue is dictionary-backed with a linear-scan dequeue, which is simple and fast enough at this map size. `Agent` then walks the resulting path, interpolating the actor's position frame by frame so that movement stays smooth and never snaps from node to node.
- **FSM:** A lightweight `StateMachine`/`State` pair with `PlayState` and `DialogueState`. It separates free-roam gameplay from conversations, so input and update logic don't have to branch everywhere.
- **Physics:** A minimal custom 2D layer made of `RigidBody`, `Collision` and a `Collider` hierarchy (box, circle, compound, built via `ColliderFactory`). It's purpose-built for RPG-style movement collision and isn't a general-purpose physics simulation.

### Design decisions

**An in-house engine layer first**

- **Options:** Write gameplay code directly against Aiv.Fast2D, or first invest time in a small in-house "engine layer" (GameObject/Component + managers).
- **Choice:** I built the engine layer first. It was the biggest call of the project.
- **Cost:** It meant time not spent on content, which felt risky with a 30-day deadline as a first-year student.
- **Outcome:** It paid off. I could build and test pathfinding, the FSM, physics and the Tiled importer as independent, decoupled pieces and wire them together only near the end, without ending up in a tangle of scene-specific hacks.

### What didn't work

I first tried to darken the puzzle scene with a proper vignette, written as a raw GLSL fragment shader for post-processing (radial falloff from the screen center). It never rendered correctly. With the deadline approaching, I stopped fighting the shader and fell back to a much simpler trick: reducing opacity to fake the same "dark room" mood. The original shader code is still in the project as `DarkFX`, with a comment marking it as non-functional.

## License & credits

Released under the [MIT License](LICENSE).
