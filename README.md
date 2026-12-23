# Save The Dog

*A 2D RPG built on a custom C# engine, made to rescue a dog trapped in a locked house.*

![C#](https://img.shields.io/badge/language-C%23-239120)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4)
![OpenGL](https://img.shields.io/badge/graphics-OpenGL-5586A4)
![License](https://img.shields.io/badge/license-MIT-green)

![Gameplay screenshot 1](https://github.com/user-attachments/assets/3ca15114-4776-4965-9e70-227dc49bca45)
![Gameplay screenshot 2](https://github.com/user-attachments/assets/1d859a1e-897c-45dd-b0cd-d039d64d35f1)
![Gameplay screenshot 3](https://github.com/user-attachments/assets/f628726d-5e69-4bc4-9aeb-bb63ada8cd49)
![Gameplay screenshot 4](https://github.com/user-attachments/assets/fda2ce8d-6b6b-4b84-bfaf-ced92d93d475)

## 🔎 overview/

**Save The Dog** is a 2D RPG where you explore a small town, talk to NPCs, interact with the environment, and eventually free a dog locked inside a house.

- **Why:** It was built in about 30 days as the final exam project for the first year of the "Video Game Programming" course at AIV (Accademia Italiana Videogiochi).
- **Engineering focus:** The brief wasn't just "make a game" — it was to prove I could pull together a working game from a set of low-level building blocks (a barebones 2D rendering/audio library) rather than a full-featured engine.
- **What I learned:**
  - How to glue together several unrelated systems — pathfinding, a state machine, custom physics, a Tiled map importer, UI — into one coherent game loop.
  - What it takes to go from "a bunch of working prototypes" to a finished, playable, start-to-finish experience under a hard deadline.
- **Status:** complete — this was a scoped exam project, not an ongoing one.

## 🕹️ functional/

### Quick start

1. Clone the repo.
2. Open `LastProject.sln` in Visual Studio.
3. Restore the NuGet packages (Aiv.Fast2D, Aiv.Audio, OpenTK, NVorbis and their dependencies).
4. Build and run — Windows only, since it targets .NET Framework 4.8.

*(No standalone playable build is currently published.)*

### Usage

- Left mouse click: move (point-and-click movement, driven by pathfinding)
- Enter: interact

### Tech stack

- C#, targeting .NET Framework 4.8
- [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D) — the minimal 2D rendering framework used in AIV's coursework, sitting on top of OpenGL via OpenTK
- [Aiv.Audio](https://www.nuget.org/packages/Aiv.Audio) — audio playback, backed by NVorbis for Ogg decoding
- OpenTK / OpenGL for the rendering backend
- [Tiled](https://www.mapeditor.org/) for building the game's maps, with a hand-written parser reading Tiled's exported XML directly (no third-party Tiled library)

## ⚙️ technical/

### Architecture

Since Aiv.Fast2D only provides low-level rendering/window primitives, most of the "engine" layer had to be written from scratch:

- A `GameObject` / `Component` base pair, with a set of small interfaces (`IDrawable`, `IUpdatable`, `IInteractable`, `IMapScene`) defining what each manager is allowed to care about.
- A handful of single-responsibility managers — `DrawMgr`, `GfxMgr`, `UpdateMgr`, `InteractMgr`, `PhysicsMgr`, `CameraMgr` — each owning one cross-cutting concern (rendering, per-frame updates, interaction dispatch, physics stepping, camera).
- A static `Game` class holding global state that has to survive scene transitions (current scene, player position/speed/energy, collected items like the key, boots, and pickaxe), since scenes themselves are created and torn down independently.
- Scenes are split into `PlayScenes` (`MainScene`, `PlayerHouseScene`, `PrincessHouseScene`, `DogHouseScene`, `UndergroundScene`) and menu scenes (`TitleScene`, `WinScene`, `GameOverScene`), all deriving from a shared `Scene`/`MapScene` base.

### Key algorithms & data structures

- **Tiled map parsing**: a small custom reader (`TmxMap` / `TmxLayer` / `TmxTileset`) that parses Tiled's exported XML directly into the game's own map representation.
- **Pathfinding**: A* implemented by hand. `Map` builds a `Node` graph from the tile grid with 4-directional neighbor adjacency; a `PriorityQueue` (dictionary-backed, linear-scan dequeue — simple, and plenty fast at this map size) drives the search; `Agent` then walks the resulting path, interpolating the actor's position frame by frame instead of snapping node to node, so movement stays smooth.
- **FSM**: a lightweight `StateMachine`/`State` pair with `PlayState` and `DialogueState`, used to cleanly separate "free-roam gameplay" from "in a conversation" so input and update logic don't have to branch everywhere.
- **Physics**: a minimal custom 2D layer (`RigidBody`, plus a `Collider` hierarchy — box, circle, compound, built via `ColliderFactory` — and `Collision`) purpose-built for RPG-style movement collision, not a general-purpose physics simulation.

### Design decisions

**An in-house engine layer first**

- **Choice:** The biggest call was investing time upfront in a small in-house "engine layer" (GameObject/Component + managers) instead of writing gameplay code directly against Aiv.Fast2D.
- **Cost:** With a 30-day deadline as a first-year student, that felt risky — it's time not spent on content.
- **Outcome:** It paid off, though: it meant pathfinding, the FSM, physics, and the Tiled importer could all be built and tested as independent, decoupled pieces and only wired together near the end, instead of becoming a tangle of scene-specific hacks.

### What didn't work

I first tried to darken the puzzle scene with a proper vignette, written as a raw GLSL fragment shader post-processing effect (radial falloff from screen center). It never rendered correctly. Rather than keep fighting the shader under deadline pressure, I fell back to a much simpler trick — reducing opacity to fake the same "dark room" mood — and kept the original shader code in the project as `DarkFX`, explicitly commented as non-functional.

## License & credits

Released under the [MIT License](LICENSE).
