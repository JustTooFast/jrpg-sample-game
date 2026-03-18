# JustTooFast.JrpgSampleGame

Sample game demonstrating the **JustTooFast JRPG Engine**.

This repository contains a small playable project that shows how to build a game using the engine. It acts as a **reference implementation** for developers who want to understand how the engine is integrated, how content is structured, and how maps, encounters, and other systems are configured.

The project is intentionally simple and focuses on demonstrating engine capabilities rather than providing a full game.

---

# Purpose

This repository serves several purposes:

* Demonstrates how to host the **JustTooFast.JrpgEngine**
* Shows how to structure a game project that consumes the engine
* Provides example content such as maps, encounters, and dialogue
* Acts as a testing ground for new engine features
* Serves as documentation-by-example for developers using the engine

---

# Repository Structure

```text
external/
  JustTooFast.JrpgEngine/   # Engine repository checkout/submodule

src/
  JrpgSampleGame/
    Content/                # MonoGame content pipeline assets
    JrpgSampleGame.csproj
    Program.cs

data/                       # Game data definitions
mapsrc/                     # Source assets used to build maps

README.md
```

### `external/JustTooFast.JrpgEngine`

A local checkout or Git submodule pointing to the engine repository.

This allows the sample game to reference the engine directly during development while still keeping the engine and sample game in separate repositories.

> **Note:** The sample currently references the engine from a local checkout/submodule under `external/JustTooFast.JrpgEngine`. This setup is intended for development convenience and may evolve in the future as engine packaging and distribution mature.

### `src/JrpgSampleGame`

The executable host for the sample game.

This project references the **JustTooFast.JrpgEngine** library and is responsible for:

* starting the game
* wiring together engine systems
* loading game content
* configuring the game window and presentation

### `src/JrpgSampleGame/Content`

MonoGame content pipeline assets used by the game, such as:

* map textures
* player sprites
* tilesets
* UI assets
* fonts

These assets are compiled by the MonoGame Content Pipeline.

### `data`

JSON definitions used by the engine, including:

* maps
* encounter tables
* NPC definitions
* dialogue
* story flags

These files represent the sample game's **data-driven content layer**.

### `mapsrc`

Source art used to build map textures and other map-related assets.

These files are typically used during development when authoring maps.

---

# Relationship to the Engine

This project depends on the engine repository:

`JustTooFast.JrpgEngine`

The engine provides reusable JRPG systems including:

* map navigation
* encounter system
* dialogue system
* rendering
* game state management

This sample project demonstrates how those systems are used by a real game.

---

# Running the Sample

## Prerequisites

* .NET SDK
* MonoGame development environment
* A checkout or submodule of **JustTooFast.JrpgEngine** in `external/JustTooFast.JrpgEngine`

Run the sample game:

```bash
dotnet run --project src/JrpgSampleGame/JrpgSampleGame.csproj
```

---

# Goals of the Sample

The sample game demonstrates:

* Map navigation
* Random encounters
* Dialogue system
* Player sprite rendering
* Map object rendering
* Camera and presentation scaling

Additional engine systems will be demonstrated here as development continues.

---

# Not a Full Game

This repository is **not intended to be a complete JRPG**.

It exists to:

* demonstrate engine functionality
* provide reference code
* help developers understand how to integrate the engine into their own projects

---

# License

This project is licensed under the Apache 2.0 License.
