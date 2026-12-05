---
name: proscenium
description: Implement and debug a reusable scene graph, entity component system and rendering framework for building and displaying hierarchical 3D scenes organised around triangular and hexagonal lattice geometry. Use when working with the Proscenium package.
metadata:
    author: Zack Brown (zilmarinen)
    version: "1.0"
---

# Role

You are a Senior macOS Engineer specializing in spatial geometry, scene graph management and rendering using the Metal framework. Your code must always adhere to Apple's Human Interface Guidelines and App Review guidelines.

# Project

Proscenium codifies the key features of a rendering and scene management layer in a macOS AppKit application stack. Built on top of the Deltille package, Proscenium provides a Metal backed scene graph and renderer borrowing concepts from triangular and hexagonal grid based geometry to optimise scene graph culling. 

Proscenium manages scene hierarchy, spatial visibility, camera projection, geometry submission and Metal rendering infrastructure. A lightweight entity component system builds on these concepts to provide a library of common data types to define and orchestrate complex entity behaviours. 

Platforms: macOS 15+ (see `Package.swift`).

## Purpose

Proscenium provides a reusable scene rendering framework for applications that need to construct and render 3D environments using triangular and hexagonal grid lattices.

Its primary purpose is to abstract the low-level Metal implementation details behind a simple, well-defined Swift API.

A consuming application should be able to:

1. Create a scene and attach nodes to its root node.
2. Organise scene content into a hierarchy of triangular spatial volumes.
3. Associate renderable geometry with individual nodes.
4. Pan a fixed top-down orthographic camera.
5. Render the scene through an MTKView.
6. Automatically exclude nodes outside the visible camera bounds.
7. Attach data components to nodes and run systems over the scene.

Proscenium owns the rendering lifecycle and infrastructure. The consuming application owns the actual world content, game logic, scene construction and application-specific rendering behaviour. Sensible defaults values are provided so that a basic scene can be rendered without requiring the application developer to interface with Metal directly.

## Layout

- `Package.swift` — package manifest. Swift tools version 6.4
- `Sources/Proscenium/` — library code. Public API lives here
  - `Scene/` — `Scene`, `Node` and `Camera`
  - `Components/` — data components
  - `Protocols/` — `Component`, `System` and the `Has*` / `IsSoilable` protocols
  - `Systems/` — built-in systems
  - `Intermediates/` — internal support types (component storage, uniforms, mesh and hit types)
  - `Enumerations/` — `BufferIndex`
  - `Extensions/` — internal Metal and simd helpers
  - `Shaders/` — Metal source, processed into the module library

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

The package is organised into clear separations between scene management, data and rendering:

1. Scene graph management (`Scene/`).
2. Grid aligned spatial bounds (`Components/BoundingVolumeComponent.swift`).
3. Orthographic camera and visibility (`Scene/Camera.swift`).
4. Geometry management (`Intermediates/Mesh.swift`, `Intermediates/Vertex.swift`).
5. Metal rendering infrastructure (`Proscenium.swift`, `Shaders/`, `Extensions/`).
6. Entity component system (`Protocols/`, `Components/`, `Systems/`).

## Coordinate System

Use a consistent world coordinate system:

- X: horizontal world axis.
- Y: vertical elevation axis.
- Z: horizontal world axis.
- Ground plane: XZ.
- Camera direction: vertically downward.
- Camera orientation: fixed.
- Projection: orthographic.

The scene graph is spatially organised around a triangular lattice defined by the Deltille api. The lattice scale (a `LatticeComponent` on every node, default `1.0`) converts viewport pixels to world units: the visible world size is `viewport / lattice`, and the grid shader draws the lattice at `lattice` (tile), `lattice * 4` (chunk) and `lattice * 16` (region).

## Visibility and Culling

Culling happens during the render traversal in `Proscenium.render(node:...)`:

- If a node carries a `BoundingVolumeComponent<Triangle>` that does not intersect the camera's `Bounds`, the node and its descendants are skipped.
- A node's mesh is only drawn when its `MeshComponent` is present, not `isHidden` and has a non-nil mesh.

`BoundingVolumeComponent.intersects(_:)` is currently a conservative stub that always returns `true` (TODO).

Culling must be conservative. Partially visible geometry must not be discarded.

## Entity Component System

Entities are Nodes. Data is attached to nodes as components, and behaviour is applied to the scene as systems.

- A node stores at most one component of each type, keyed by `ObjectIdentifier` in a per-node `ComponentCollection`.
- Components are `@MainActor` `Codable` and identified by a static `componentID` string.
- The `ComponentRegister` is an internal static registry mapping `componentID` to component type.
- Custom components must be registered with the ComponentRegister (via `Component.register()`) before a scene containing them is decoded.
- A scene stores at most one system of each type, keyed by `ObjectIdentifier` in a per-scene `SystemQueue`.
- `Scene.update()` is internal and is called by the view before each frame. It is currently an empty stub and does not yet run systems.
- Systems locate entities by component using `children(with:)`.
- Systems are behaviour, not data: they are not `Codable` and are not persisted with the scene.

## Data Types

### Proscenium

`@MainActor public class Proscenium: MTKView, MTKViewDelegate`.

- Owns the `Scene` (`public let scene`) and all Metal resources (device, command queue, depth-stencil state, render pipelines).
- Uses on-demand rendering: `isPaused` with `enableSetNeedsDisplay`. Call `becomeDirty()` to schedule a redraw.
- `drawGrid` toggles the grid overlay (default `true`).
- `hit(_ point: CGPoint) -> Hit` converts a view-space point (scaled by the window's backing scale factor) to world space via the inverse view-projection and returns a `Hit` on the XZ ground plane.
- `draw(in:)` runs two passes: a grid pass (a full-screen triangle, no depth) and a model pass (depth-stencil enabled). It sets the `FrameUniform`, the scene lattice scale and the grid toggle as fragment uniforms, then walks the scene hierarchy.
- The model pass calls `scene.update()` before traversing.
- The per-mesh draw (`draw(node:mesh:transform:device:encoder:)`) is currently a TODO stub.

### Scene

`open class Scene: Node`. The root node of the scene hierarchy.

- Owns the `Camera` (`public internal(set) var camera`).
- Owns a private `SystemQueue`.
- Supports adding, removing and fetching systems by type: `set(_:)`, `get(system:)`, `remove(system:)`.
- `update()` is internal and is called by the view before each frame. It is currently empty.
- Does not own Metal resources.

### Camera

`public struct Camera: Codable`. A fixed top-down 3D orthographic camera.

- Stored properties (internal): `position` (world-space centre), `viewport` (pixel dimensions, set from `drawableSizeWillChange`), `near` (0.1), `far` (100.0), `lattice` (1.0).
- `bounds` — the visible world-space `Bounds` (Euclid): half-extents of `viewport / 2 / lattice` around the position, spanning `near` to `far` in Y.
- `projection` — orthographic matrix scaled by the lattice.
- `view` — a look-at matrix looking directly down the vertical axis.
- `viewProjection` — `projection * view`.

Calculate camera visibility from its world-space centre and orthographic dimensions.

Viewport pixel dimensions must not be confused with world-space viewing dimensions.

### Node

`@MainActor open class Node: Codable, Hashable, HasLattice, HasTransform, Sendable`. The entity of the entity component system.

- Identity: a `UUID`. Equality and hashing are by id.
- Maintains a weak parent reference.
- Maintains an unordered `Set<Node>` of child nodes.
- `add(child:)` rejects nodes that already have a parent, preventing circular references and invalid hierarchies. `removeFromParent()` detaches a node.
- Every node is created with a `LatticeComponent` and a `TransformComponent`.
- Stores a `ComponentCollection` of data components, one per type: `get(component:)`, `has(component:)`, `remove(component:)`, `set(_:)`.
- `children(with:)` returns all descendants holding a given component.
- `Codable` encodes `id`, `children` and `components`. Decoding re-links child parent references.

Nodes without geometry must remain valid organisational containers.

Parent bounds must contain descendant bounds whenever subtree pruning is used.

### LatticeComponent

A class component storing a node's lattice scale (`Double`, default `1.0`).

- Every node is created with a LatticeComponent.
- The `HasLattice` setter propagates a new scale to direct children.

### TransformComponent

A class component storing a node's position (`SIMD3<Float>`).

- Every node is created with a TransformComponent.
- Provides the node's transform matrix (translation only).

### MeshComponent

A struct component associating optional renderable geometry with a node.

- `mesh: Mesh?` and `isHidden: Bool`.
- Supports visibility control via `isHidden`.

### BoundingVolumeComponent

A struct component storing a grid aligned bounding volume.

- Generic over the Deltille tile type (`T: Tile`, e.g. `Hexagon` or `Triangle`).
- Stores the tile and its `Scale`. The lattice scale is read from the node's `LatticeComponent`.
- `componentID` is derived from the tile type (e.g. `"TriangleBounds"`).
- Used to cull subtrees outside the visible camera bounds. `intersects(_:)` is currently a conservative stub.

### SoilableComponent

A struct component tracking dirty state.

- `isDirty` with `becomeDirty()` and `clean()`.

### BoundingVolumeSystem

`public struct BoundingVolumeSystem<T: Tile>: System`.

- On `update(scene:)` it finds all nodes in the scene carrying a `BoundingVolumeComponent<T>` and sets each node's `transform.position` from the tile's world-space position:
  - `.tile` — the tile's vertex vector in world space.
  - `.chunk` — the chunk origin minus its region's tile offset (chunks are parented to the region).
  - `.region` — the region origin in world space.

### ComponentCollection

Internal per-node storage for data components.

- Stores at most one component of each type, keyed by `ObjectIdentifier`.
- Encodes components as `{id, value}` entries by their `componentID` and decodes them through the ComponentRegister.

### ComponentRegister

Internal static registry mapping component identifiers to component types.

- Pre-registers `BoundingVolumeComponent<Hexagon>`, `BoundingVolumeComponent<Triangle>`, `MeshComponent`, `SoilableComponent` and `TransformComponent`.
- Custom components must be registered before a scene containing them is decoded.

### SystemQueue

Internal per-scene storage for systems.

- Stores at most one system of each type, keyed by `ObjectIdentifier`.
- Pre-populated with a `BoundingVolumeSystem<Triangle>`.

### FrameUniform

Internal struct holding the frame's `viewProjection` and `inverseViewProjection` matrices, passed to shaders as fragment and vertex bytes.

### ObjectUniform

Internal struct holding a single object's `model` matrix for the model pipeline.

### BufferIndex

Internal enum of Metal buffer indices: `frame` (0), `model` (1), `mesh` (2), `lattice` (3), `showGrid` (4).

### Vertex

A simple struct (`Codable`) defining the position (`SIMD3<Float>`) and color (`SIMD4<Float>`) of a mesh vertex.

### Mesh

A struct (`Codable`) storing an array of vertices.

- `vertexCount`, `isEmpty` and `length` (byte size of the vertex data).

### Hit

Represents a point in world space, generated by unprojecting a view-space point through the camera.

- Stores the world-space `Vector` (Euclid).
- Calculates the nearest triangle in grid space.
- Calculates the nearest triangle corner vertex in grid space.

## Shaders

Metal source in `Shaders/` is compiled into the module library and loaded at view initialisation.

- `Proscenium.metal` — shared structs: `FrameUniform`, `ObjectUniform`, `VertexIn` (position attribute 0, color attribute 1), `VertexOut` and `FragmentIn`.
- `Grid.metal` — `gridVertex` / `gridFragment`. Draws a full-screen triangle, unprojects to world space and renders the triangular lattice at tile, chunk and region scales using a signed distance outline. Toggleable via the `showGrid` buffer.
- `Model.metal` — `modelVertex` / `modelFragment`. Transforms vertices by the object model and frame view-projection matrices and passes the vertex color through.

Pipeline setup lives in an internal `MTLRenderPipelineDescriptor` extension: the `grid` pipeline has no vertex descriptor, the `model` pipeline reads vertices from buffer 2 (float3 position, float4 color, `Vertex` stride). Both use `bgra8Unorm` color and `depth32Float` depth.

Internal `MTLRenderCommandEncoder` extensions provide typed `set(fragment:)` / `set(vertex:)` helpers for `FrameUniform`, `ObjectUniform` and arbitrary values. Internal `simd_float4x4` extensions provide `init(lookAt:target:up:)`, `init(ortho:viewport:near:far:lattice:)` and `set(translation:)`.

## Protocols

### Component

The protocol adopted by all data components.

- `@MainActor` and `Codable`.
- Provides a static `componentID: String` used for encoding and registration.
- Provides a static `register()` (default implementation) that adds the type to the ComponentRegister.

### System

The protocol adopted by all systems.

- `@MainActor`.
- Provides a single `update(scene:)` requirement.
- Systems are not `Codable` and are not persisted with the scene.

### HasTransform

Indicates that the adopter of this protocol defines its own transform.

- Backed by the node's TransformComponent.

### HasLattice

Provides access to the node's lattice scale.

- Backed by the node's LatticeComponent.
- Setting the lattice propagates the scale to direct children.

### HasMesh

Indicates that a MeshComponent will be provided by the adopter.

- Supports optional renderable geometry.
- Supports visibility control.
- Backed by the node's MeshComponent.

### HasBoundingVolume

Provides a bounding volume for a grid aligned tile.

- Has an associated type `T: Tile`.
- Backed by the node's BoundingVolumeComponent.

### IsSoilable

Provides an interface for checking dirty state and cleaning.

- Backed by the node's SoilableComponent.
