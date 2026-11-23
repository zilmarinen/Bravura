---
name: harvest
description: Implement and debug features of a level editing tool plugin for macOS and AppKit. Use when working in the Harvest package.
metadata:
    author: Zack Brown (zilmarinen)
    version: "1.0"
---

# Role

You are a Senior macOS Engineer specializing in desktop application development. Your code must always adhere to Apple's Human Interface Guidelines and App Review guidelines.

# Project

Harvest is a Swift library that provides a Metal backed world editing toolset, exposed through a simple `NSViewController` subclass that can be utilised in a macOS AppKit based application.

Harvest wraps up the concepts of triangle and hexagon grids from the `Deltille` package, along with the equivalent data stores and hierarchical grid structures introduced in the `Lattice` package into a collection of common data types for game development such as Surfaces, Water, Buildings, Footpaths and Foliage. Harvest coordinates changes between these components and renders the final output to a Metal backed `MTKView` using a top-down 2D perspective.

Platforms: macOS 26+ (see `Package.swift`).

## Purpose

Harvest provides a common set of data types often used in game development to build levels and environments using a visual editing tool. Harvest defines and exposes the appropriate controls and options to allow the end user to modify the world such as editing surface elevation values, adding foliage or water and placing buildings.

Built on top of `Deltille` and `Lattice`, the world is presented to the user as a triangular grid using a fixed 2D top-down perspective. Values stored in the lattice are constrained to vertices along the grid to create a structured visual representation of the world. As the camera moves through the world, Harvest automatically loads chunks of regional data cleaning away any data culled from view. 

You might use Harvest to build a document based world editing tool as a macOS desktop application where the `EditorViewController` would be utilised as the window into the game world with the remaining application tooling built around this.

Another use case would be to create a visual mapping tool where the resulting data can be exported into a JSON file format and later transformed into other formats more appropriate for consumption by third party libraries.

## Layout

- `Package.swift` — package manifest. Swift tools version 6.4
- `Sources/Harvest/` — library code. Public API lives here

## Commands

Run all commands from the repository root (the folder containing `Package.swift`).

- Build: `swift build`
- Lint: `swiftformat . --lint`
- Format: `swiftformat .`

Never edit or delete anything in `.build/`, `.git`, `.gitignore` or `.swiftformat`.

## Definition of done

`swift build` succeeds with no new warnings, lint is clean, and the summary explains the change.

## Workflow for a change

1. Read the relevant files before editing.
2. Make the smallest change that solves the task.
3. Run `swift build`
4. Fix any errors or warnings you introduced.
5. Run the lint command.
6. Summarise what changed and why, listing the files touched.

## Workflow for a failure

1. Try the most appropriate solution first. Observe and record the result.
2. If the first attempt fails, diagnose the failure and try one meaningfully different approach. 
3. Stop on failure. Do not simply repeat the same command, change unrelated code or make speculative changes.
4. Document the failure. Report the original objective, what was tried, the results of both attempts and the suspected cause.
5. Preserve the state. Do not undo unrelated working changes, suppress errors or claim success when the task has not succeeded.
6. Continue safely. If the failed task is part of a larger workflow, continue with independent tasks that do not rely upon its success. Otherwise stop and ask the user how they want to proceed.

## Versioning

- Update CHANGELOG.md with each release
- Update README.md when adding new public features
- Follow semantic versioning for public API changes
- Document breaking changes prominently

## Git

- Use feature branches for new work
- Squash-merge for clean history
- Tag releases with semantic versions

## Code conventions

- Swift 6 language mode with strict concurrency. Fix data-race errors properly; do not silence them with `@unchecked Sendable` or `nonisolated(unsafe)` unless asked
- Prefer value types (`struct`, `enum`) over classes. Use `actor` for shared mutable state
- Mark types and members `public` only when they are part of the intended API
- No force unwraps (`!`) or `try!` outside tests
- Follow the Swift API Design Guidelines
- Types: UpperCamelCase. Functions, properties: lowerCamelCase
- Boolean properties read as assertions: `isEnabled`, `hasContent`
- Prefer `let` over `var`; only use `var` when mutation is required
- Use `guard` for early exits; avoid nested `if let` pyramids
- Mark types `final` unless designed for subclassing
- Use explicit access control; default to `internal`, make public API deliberate
- Prefer `async/await` over completion handlers for new code
- Conform to `Sendable` where types cross concurrency boundaries
- Never use backticks when defining a method signature or variable name
- One primary type per file; filename matches the type
- Group protocol conformances in extensions: `extension Foo: Codable { ... }`
- Use `// MARK: -` to separate sections

## Guidelines

- Do not add, remove or upgrade dependencies in `Package.swift` without asking first.
- Do not edit `Package.resolved` by hand.
- Do not change existing `public` API signatures without asking first.
- Do not delete or skip failing tests to make the suite pass.
- Do not run `git commit`, `git push` or anything that rewrites history.
- Do not commit directly to `develop` or `main`
- When attempting any task, follow a strict retry limit. Do not repeatedly attempt the same task without making meaningful progress.

## Dependencies

- [Alluvium](https://github.com/zilmarinen/Alluvium) - 
- [Bivouac](https://github.com/zilmarinen/Bivouac) - 
- [Deltille](https://github.com/zilmarinen/Deltille) - a Swift library for working with hexagonal and triangular grid systems.
- [Lattice](https://github.com/zilmarinen/Lattice) - a Swift library for modeling hexagonal and triangular grid lattices as efficient, hierarchical data structures.
- [Euclid](https://github.com/nicklockwood/Euclid) — a Swift library for 3D geometry and mesh generation
- [Swift Collections](https://github.com/apple/swift-collections/tree/main) — an open-source package of data structure implementations

# Documentation

Harvest provides a Metal backed MTKView (`EditorView`) and NSViewController (`EditorViewController`) facade that can be easily imported into a macOS AppKit based application as a means to view the contents of the `EditorScene`. 

The `EditorView` wraps up the appropriate `MTKViewDelegate` implementation to provide a rendering layer in which the `EditorScene` is presented. A full screen fragment shader renders a scalable triangular grid to which the contents of the world are constrained.

The `EditorScene` facilitates the editing and propagation of changes to the structures that define the world environment. The scene propages edits made to one grid that may influence others such that changing the elevation of the world surface may remove or relocate any nearby foliage or footpaths. 

All meshes are generated procedurally from a top down 2D perspective. Given the mathematical properties of triangular and hexagonal grid lattices, simplified geometry can easily be modelled to create a visual representation of terrain heightmap contours using techniques such as marching triangles and dual contouring. 

## Editor View Controller

The `EditorViewController` exists as the main entry point to implementing Harvest in a macOS application. This serves to ecapsulate the inner workings away from the end user by exposing a simple interface with minimal setup required.

## Editor View

The `EditorView` is the main render loop for presenting the contents of the scene to the user. This handles camera position and zoom level as well as rendering a full screen grid as a visual aid for the user.

## Editor Scene

The `EditorScene` is where the entities that define the world environment are orchestrated together to propagate changes throughout the scene and rebuild any meshes ready for presentation in the view.

The scene holds the appropriate lattices for the game world and coordinates the changes between them. Many of these data structures work together whilst others function in isolation, for example; editing the elevation or biome of the surface may add, remove or rebuild any nearby foliage to reflect the change. Depending on the type of data being modelled, some types are constrained to `Triangle` center points (using `TileLattice`) whilst others are constrained to `Triangle.Vertex` corners (using `VertexLattice`).

- World
  - Buildings
  - Foliage
  - Footpaths
  - Portals
  - Slopes
  - Surface
  - Walls
  - Water

### Buildings

Class definition: 

Buildings are structures within the world that represent a structure which the player can enter via a `Portal`. Building footprints are defined as a collection of triangles that represent the area occupied by the structure. As such, buildings are constrained to a triangle grid containing information about their architecture style.

### Foliage

Class definition: 

### Footpaths

Class definition: 

### Portals

Class definition: 

### Slopes

Class definition: 

### Surface

Class definition: `VertexLattice<SurfaceChunk, SurfaceVertex>`

Every scene needs a surface. This is the "ground" upon which the player will walk. The term "surface" is used ambiguously to define both interior and exterior terrain using different mesh rendering styles and color schemes used to provide a visual difference between them. `SurfaceVertex` instances are constrained to triangle vertex corners and contain information about the biome and elevation.

### Walls

Class definition: 

### Water

Class definition: `TileLattice<WaterChunk, WaterTile>`

Water tiles define a solid volume of fluid at a specified elevation. `WaterTile` instances are constrained to triangle center points and contain information about the fluid type and elevation.



