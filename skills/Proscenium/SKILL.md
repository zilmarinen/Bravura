---
name: proscenium
description: Implement and debug a reusable scene graph management and rendering framework for building and displaying hierarchical 3D scenes organised around triangular and hexagonal lattice geometry. Use when working with the Proscenium package.
metadata:
    author: Zack Brown (zilmarinen)
    version: "1.0"
---

# Role

You are a Senior macOS Engineer specializing in spatial geometry, scene graph management and rendering using the Metal framework. Your code must always adhere to Apple's Human Interface Guidelines and App Review guidelines.

# Project

Proscenium codifies the key features of a rendering and scene management layer in a macOS AppKit application stack. Built on top of the Deltille package, Proscenium provides a Metal backed scene graph and renderer borrowing concepts from triangular and hexagonal grid based geometry to optimise scene graph culling.

Proscenium manages scene hierarchy, spatial visibility, camera projection, geometry submission and Metal rendering infrastructure.

Platforms: macOS 15+ (see `Package.swift`).

## Purpose

Proscenium provides a lightweight, reusable scene rendering framework for applications that need to construct and render 3D environments using triangular and hexagonal grid lattices.

Its primary purpose is to abstract the low-level Metal implementation details behind a simple, well-defined Swift API.

A consuming application should be able to:

1. Create a scene and attach nodes to its root node.
2. Organise scene content into a hierarchy of triangular spatial volumes.
3. Associate renderable geometry with individual nodes.
4. Pan a fixed top-down orthographic camera.
5. Render the scene through an MTKView.
6. Automatically exclude nodes outside the visible camera bounds.

Proscenium owns the rendering lifecycle and infrastructure. The consuming application owns the actual world content, game logic, scene construction and application-specific rendering behaviour. Sensible defaults values are provided so that a basic scene can be rendered without requiring the application developer to interface with Metal directly.

## Layout

- `Package.swift` — package manifest. Swift tools version 6.4
- `Sources/Proscenium/` — library code. Public API lives here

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
3. Run `swift build`.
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

- [Deltille](https://github.com/zilmarinen/Deltille) - a Swift library for working with hexagonal and triangular grid systems
- [Euclid](https://github.com/nicklockwood/Euclid) — a Swift library for 3D geometry and mesh generation

# Documentation

The package consists of five primary components to maintain a clear separation between scene management and rendering:

1. Scene graph management.
2. Grid aligned spatial bounds.
3. Orthographic camera and visibility.
4. Geometry management.
5. Metal rendering infrastructure.

## Coordinate System

Use a consistent world coordinate system:

- X: horizontal world axis.
- Y: vertical elevation axis.
- Z: horizontal world axis.
- Ground plane: XZ.
- Camera direction: vertically downward.
- Camera orientation: fixed.
- Projection: orthographic.

The scene graph is spatially organised around a triangular lattice defined by the Deltille api. 

## Visibility and Culling

Use axis-aligned grid lattice intersection exclusively.

For every node:

- Check its visibility flag `isHidden`.
- Compare its spatial volume against the camera rectangle if applicable.
- Skip the node and descendants when outside the visible region.

Culling must be conservative. Partially visible geometry must not be discarded.

Keep visibility collection independent of Metal command encoding.

## Data Types

### Proscenium

A metal backed MTKView subclass implementing the MTKViewDelegate methods.

- Provides a method to return a Hit test from a given vector.

### Scene

- Is the root Node of the scene hierarchy.
- Provides the entry point for scene traversal.
- Does not own Metal resources.

### Camera

- A fixed top-down 3D orthographic camera.
- Look directly down the vertical axis.
- Have no rotation or perspective.
- Calculate its orthographic projection matrix.
- Track viewport dimensions.
- Calculate its visible world-space bounds.

Calculate camera visibility from its world-space centre and orthographic dimensions.

Viewport pixel dimensions must not be confused with world-space viewing dimensions.

### Node

- Represents a non-spatial volume.
- Maintains a weak parent reference.
- Maintains an unordered set of child nodes.
- Supports adding and removing children.
- Prevents circular references and invalid hierarchies.

### TileNode

- Represents a grid aligned spatial volume.

Nodes without geometry must remain valid organisational containers.

Parent bounds must contain descendant bounds whenever subtree pruning is used.

### Vertex

A simple struct defining the position and color of a mesh vertex.

### Mesh

Stores an array of vertices and provides utility methods for creating mesh buffers.

### Hit

Represents a point in world space, usually generated by performing a raycast with the scene from the view.

- Calculates the nearest triangle in grid space.
- Calculates the nearest triangle corner vertex in grid space.

## Protocols

### HasBoundingVolume

Provides a bounding volume for a grid aligned tile.

### HasMesh

Indicates that a Mesh will be provided by the adopter.

- Supports optional renderable geometry.
- Supports visibility control.

### HasTransform

Indicates that the adopter of this protocol defines its own transform matrix.

### Soilable

Provides an interface for checking dirty state and cleaning.