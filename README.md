# AvenColony‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-1d4ed8?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-7c3aed?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-9333ea?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

*Your comprehensive tool for designing, visualising, and optimising colonies on the world of Aven.*

---

## Overview

AvenColony‑Planner is an open‑source, cross‑platform application that assists players, modders, and community map creators in planning and fine‑tuning settlements within the richly detailed universe of **Aven**. The project began as a personal experiment to streamline the often‑tedious process of balancing resource distribution, terrain utilisation, and population growth. Over time, the codebase has evolved into a full‑featured suite that supports custom terrain imports, real‑time simulation, and export to a variety of formats that can be directly imported into the game engine or shared with fellow creators.

The core philosophy behind AvenColony‑Planner is **clarity** and **flexibility**. Every component—from the data model to the graphical user interface—has been deliberately designed to be both intuitive for newcomers and extensible for advanced users who wish to script bespoke behaviours or integrate the planner into larger pipelines. The repository follows modern software engineering practices, including unit testing, continuous integration, and comprehensive documentation, to ensure reliability and maintainability.

Whether you are a casual player looking to experiment with different colony layouts, a professional level designer aiming for precise resource budgeting, or a developer seeking a robust foundation for a custom modding toolchain, AvenColony‑Planner provides the features and stability required to bring your vision to life.

---

## Key Features

- **Interactive Map Editor**
 - Drag‑and‑drop placement of structures, roads, and terrain modifiers.
 - Real‑time snapping to a configurable grid or free‑form placement.
 - Layered view system (terrain, utilities, population, resources) with toggles for each layer.

- **Advanced Simulation Engine**
 - Step‑wise and continuous simulation of population dynamics, resource consumption, and production.
 - Support for custom growth curves, migration patterns, and seasonal effects.
 - Visual feedback through heatmaps, graphs, and animated icons.

- **Extensible Data Model**
 - JSON‑based schema for defining building types, resource nodes, and environmental parameters.
 - Plugin architecture allowing Python or Lua scripts to introduce new behaviours or calculation methods.

- **Import / Export Capabilities**
 - Import heightmaps, biome maps, and existing colony saves (JSON, CSV, and proprietary formats).
 - Export to game‑compatible JSON, SVG for documentation, and PNG for quick sharing.

- **Optimization Suite**
 - Built‑in genetic algorithm and linear programming tools to suggest optimal building placements based on user‑defined objectives (e.g., minimise power consumption while maximising housing).
 - Batch processing mode for evaluating multiple scenarios automatically.

- **Collaboration & Versioning**
 - Integrated Git support for tracking changes to colony files directly from the UI.
 - Conflict‑resolution helpers that visualise differences between two colony states.

- **Cross‑Platform Compatibility**
 - Native binaries for Windows, macOS, and Linux.
 - Portable Docker image for CI pipelines or headless server usage.

- **Comprehensive Documentation & Testing**
 - Over 200 unit tests covering core algorithms, UI components, and file parsers.
 - Auto‑generated API reference via Sphinx, with examples for each public class.

---

## Configuration

AvenColony‑Planner stores its configuration in a single `config.yaml` file located in the user’s data directory (`%APPDATA%/AvenColonyPlanner` on Windows, `~/.config/AvenColonyPlanner` on Linux/macOS). The file is automatically generated on first launch and can be edited manually or through the **Settings** dialog inside the application.

### Important configuration sections

| Section | Description | Example values |
|---------|-------------|----------------|
| `ui.theme` | Determines the colour scheme of the interface. Options: `light`, `dark`, `system`. | `dark` |
| `grid.size` | Size of the snapping grid in world units. Set to `0` for free‑form placement. | `5` |
| `simulation.timestep` | Length of a single simulation tick in seconds of game time. | `0.5` |
| `paths.import` | Default directories used when opening files. Supports environment variables. | `"$HOME/aven/maps"` |
| `paths.export` | Destination folder for exported assets. | `"$HOME/aven/exports"` |
| `optimizer.max_generations` | Upper bound for the genetic algorithm when searching for optimal layouts. | `200` |
| `plugins.enabled` | List of plugin identifiers that should be loaded at startup. | `["resource_balancer", "weather_extender"]` |

#### Sample `config.yaml`

```yaml
ui:
 theme: dark
 language: en-US

grid:
 size: 5
 show: true

simulation:
 timestep: 0.5
 max_steps: 10000
 enable_seasons: true

paths:
 import: "$HOME/aven/maps"
 export: "$HOME/aven/exports"

optimizer:
 algorithm: genetic
 max_generations: 200
 population_size: 50
 mutation_rate: 0.12

plugins:
 enabled:
    - resource_balancer
    - weather_extender
```

After editing the file, restart the application for changes to take effect. The **Settings** dialog also provides a “Reset to defaults” button that restores the original configuration without manual file manipulation.

---

## Usage

Below is a step‑by‑step guide that walks you through a typical workflow: creating a new colony, simulating its growth, and exporting the final layout.

### 1. Installation

1. **Download** the appropriate binary for your operating system from the Releases page.
2. **Extract** the archive to a location of your choice.
3. (Optional) Add the `bin` directory to your system `PATH` to launch the program from a terminal with `avenplanner`.

### 2. Launching the Application

```bash
# From a terminal (Linux/macOS)
./AvenColonyPlanner

# On Windows double‑click the executable or run:
AvenColonyPlanner.exe
```

The main window consists of three primary panes:

- **Map Canvas** – visual representation of the colony.
- **Toolbox** – selection of structures, terrain tools, and utilities.
- **Properties Panel** – context‑sensitive details for the selected object.

### 3. Creating a New Colony

1. Click **File → New** or press <kbd>Ctrl+N**.
2. In the dialog, specify the world dimensions (e.g., width = 500, height = 400) and the base terrain type (grassland, desert, tundra, etc.).
3. Press **Create**. A blank grid appears in the Map Canvas.

### 4. Placing Structures

1. Open the **Toolbox** and expand the “Buildings” category.
2. Drag a **Housing Unit** onto the canvas. The object snaps to the nearest grid intersection (if the grid is enabled).
3. Use the **Properties Panel** to adjust the unit’s capacity, energy consumption, and visual variant.
4. Repeat for other building types: **Power Plant**, **Water Purifier**, **Farm**, **Warehouse**, etc.

> **Tip:** Use the **Layer** selector at the top of the canvas to toggle visibility of resource overlays. This helps you spot bottlenecks early.

### 5. Configuring Resources

1. Click the **Resources** tab in the left sidebar.
2. Add or edit resource nodes (e.g., **Iron Ore**, **Fresh Water**, **Solar Flux**).
3. Assign each node a production rate and a depletion curve if applicable.

### 6. Running the Simulation

1. Open the **Simulation** panel (bottom‑right).
2. Set the desired **Time Step** (default `0.5` seconds) and the total number of steps or run indefinitely.
3. Click **Start**.
4. Observe the real‑time graphs: population growth, resource stockpiles, and energy balance.

You can pause, step forward one tick, or reset the simulation at any time using the control buttons.

### 7. Optimising the Layout

If you wish to let the built‑in optimiser propose a more efficient arrangement:

1. Open **Tools → Optimiser**.
2. Choose an objective from the dropdown (e.g., “Minimise Power Consumption”).
3. Set constraints such as “Housing capacity ≥ 1500” or “Maximum distance to water ≤ 30”.
4. Click **Run**. The optimiser will iterate, displaying intermediate solutions in the canvas.
5. When satisfied, press **Accept** to apply the best solution.

### 8. Exporting the Colony

1. Go to **File → Export → Game JSON**.
2. Choose a destination folder (default is the path set in `config.yaml`).
3. Optionally, export a **PNG snapshot** for documentation or a **SVG** for vector‑based editing.

The exported JSON can be imported directly into the Aven engine or shared with collaborators.

### 9. Saving and Version Control

- **Save** the project using **File → Save** (`.acp` extension).
- To enable Git tracking, click **File → Enable Git**. The tool will initialise a repository in the project folder and commit the current state.
- Use the **History** view to browse past commits, compare differences, and revert if needed.

---
