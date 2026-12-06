---
name: deltille
description: Implement and debug grid coordinate operations, hierarchy mappings, and geometric traversal. Use when modifying the triangular and hexagonal grid lattices in the Deltille package.
metadata:
    author: Zack Brown (zilmarinen)
    version: "1.1"
---

# Role

You are a Senior iOS Engineer specializing in mathematical geometry. Your code must always adhere to Apple's Human Interface Guidelines and App Review guidelines.

# Project

Deltille is a Swift library for working with hexagonal and triangular grid systems. It provides robust data structures and utilities to make grid-based development simple, accurate, and efficient.

Deltille is the foundational layer upon which geometric data structures can be built. Key concepts such as translation, rotation and scaling are baked into the framework and thoroughly unit tested. Hierarchical rules define the spatial relationships between parent and child tile types as well as their geometric representation in world space. Transposing between hierarchies as well as different tile types is defined with mathematically correct rules to enforce deterministic behaviour.

Platforms: iOS 17+, macOS 15+ (see `Package.swift`).

## Purpose

Deltille provides a mathematically rigorous grid coordinate system for non-rectangular lattices. Designed using an implementation-agnostic approach, Deltille can be used within SpriteKit, SceneKit or other general purpose 2D/3D rendering frameworks to define hierarchical data types, geometric structures and more. 

You might use Deltille to generate 2D/3D procedural geometry constrained to a grid. For example, you could create a collection of neighbouring tiles similar to a Pentomino that define the footprint for a shape or mesh by winding the unique outer vertices of each tile. Similarly, a single tile can be subdivided into smaller tiles (see `Stencil` and `Sieve`) to create tesselating patterns.

Another use case would be to define a hierarchical structure for grouping smaller tiles into a larger collection of chunks and regions to facilitate optimized grid chunk loading and caching at runtime. Given a 2D vector in world space, the appropriate tile, chunk or region can be found by converting to grid space for any given lattice size.

Additionally, it is possible to query and profile spatial data structures by traversing a collection of tiles to determine the Manhattan distance for path finding algorithms.

## Layout

- `Package.swift` — package manifest. Swift tools version 6.4
- `Sources/Deltille/` — library code. Public API lives here
- `Tests/DeltilleTests/` — tests, mirroring the `Sources` structure

## Commands

Run all commands from the repository root (the folder containing `Package.swift`).

- Build: `swift build`
- Test everything: `swift test --enable-code-coverage`
- Lint: `swiftformat . --lint`
- Format: `swiftformat .`

Never edit or delete anything in `.build/`, `.git`, `.gitignore` or `.swiftformat`.

## Definition of done

`swift build` succeeds with no new warnings, `swift test` passes, lint is clean, DocC comments are in sync for any public API touched, and the summary explains the change.

## Workflow for a change

1. Read the relevant files before editing.
2. Make the smallest change that solves the task.
3. Run `swift build`, then the relevant `swift test --filter ...`.
4. Fix any errors or warnings you introduced, then run the full `swift test`.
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

## Tests

- Use Swift Testing (`import Testing`, `@Test`, `#expect`, `#require`), not XCTest.
- Every bug fix gets a test that fails before the fix.
- Every new public API gets at least one test.
- Tests must not touch the network or real file locations; use in-memory fakes.
- If the same test still fails after two different fix attempts, stop. Summarise what you tried and what you think the cause is, and ask for guidance.
- Never retry a fix you have already tried.
- To investigate a failing test, run only that test.
- Tests must run in under 30 seconds (add timeout to test commands)
- New tests should cover edge cases and boundary conditions
- Tests should be independent and order-independent

## Guidelines

- Do not add, remove or upgrade dependencies in `Package.swift` without asking first.
- Do not edit `Package.resolved` by hand.
- Do not change existing `public` API signatures without asking first.
- Do not delete or skip failing tests to make the suite pass.
- Do not run `git commit`, `git push` or anything that rewrites history.
- Do not commit directly to `develop` or `main`
- When attempting any task, follow a strict retry limit. Do not repeatedly attempt the same task without making meaningful progress.

## Dependencies

- [Euclid](https://github.com/nicklockwood/Euclid) — a Swift library for 3D geometry and mesh generation
- [Swift Collections](https://github.com/apple/swift-collections/tree/main) — an open-source package of data structure implementations

# DocC

The public API is documented with [DocC](https://www.swift.org/documentation/docc/). Any change that adds or modifies public API must keep the documentation complete and accurate in the same change.

## Doc comments

- Every public type, property, method and initializer gets a `///` doc comment: a one-line summary, `- Parameters:` and `- Returns:` where applicable, and a ` ```swift ` usage example where it adds value
- Document the actual behaviour of the code, not the README or this skill, when they differ
- Internal and private symbols are not documented
- When a public signature changes, update its doc comment; when a public symbol is removed, remove its doc comment and any links to it

## Catalog

- The catalog lives at `Sources/Deltille/Documentation.docc/` and is discovered automatically. Do not add the DocC plugin or any other dependency to `Package.swift` without asking first
- `Deltille.md` is the root page with curated Topics: Tile Types, Protocols, Scale, Concepts. New public types are added to the matching Topics section in the same change
- Concept articles live alongside the root page: `CoordinateSystem.md`, `ScaleHierarchy.md`, `Rotating.md`, `Footprints.md`. A new concept that deserves its own page gets a new article linked from the Concepts section

## Link rules

- Symbol links use double backticks: properties without parentheses (``Coordinate/equalToZero``), methods with parentheses (``Tile/size(for:)``); unlabeled init parameters are `_` (``Hexagon/init(_:_:)``)
- Overload disambiguation by parameter type only works for concrete types declared in Deltille. `Self`, associated types (`T`), `any` types and types from other modules (e.g. Euclid's `Vector`) do not resolve; if an overload cannot be disambiguated, use inline code instead
- Extension members on types from other modules (`Vector`, `Double`, `Collection`) have no page in Deltille's documentation and cannot be symbol-linked; reference them with inline code
- Article filenames must not collide with symbol names (`Rotation.md` collides with the `Rotation` protocol; the rotation article is `Rotating.md`)
- Link articles from task groups with `[Title](<doc:Filename>)` references, not double backticks

## Validation

A change that touches public API or the catalog is not done until the documentation converts with zero warnings and zero errors. Broken links, ambiguous links and article/symbol collisions all surface as warnings:

```bash
# 1. Generate symbol graphs (includes dependency modules)
swift build --target Deltille \
    -Xswiftc -emit-symbol-graph \
    -Xswiftc -emit-symbol-graph-dir -Xswiftc <symbols-dir>

# 2. Keep only Deltille's graphs; multiple root modules produce warnings
mkdir <main-symbols-dir>
cp <symbols-dir>/Deltille*.symbols.json <main-symbols-dir>/

# 3. Convert
xcrun docc convert Sources/Deltille/Documentation.docc \
    --additional-symbol-graph-dir <main-symbols-dir> \
    --fallback-display-name Deltille \
    --fallback-bundle-identifier com.zilmarinen.deltille \
    --output-path <output-dir>
```

Doc comments are embedded in the symbol graph: regenerate the symbol graph after editing any doc comment, before converting.

# Documentation

Deltille defines a system of flat-topped hexagons and pointy-topped triangles using the invariant x + y + z == 0. 

Both hexagonal and triangular grids assert that the origin [0, 0, 0] defines the center of a flat-topped hexagon and a pointy-topped triangle.

## Architecture

The library is organized around protocols. Concrete tile types conform to `Tile` and expose their associated types as nested types (e.g. `Hexagon.Vertex`, `Triangle.Rotation`).

### Protocol Hierarchy

- `Coordinate` — base of all grid-space types: integer `x`, `y`, `z`; `sum`, `equalToZero`, `equalToOne`, `equalToNegativeOne`; `+`, `-`, `*` operators; `distance(_:)`; static `zero`, `one`, `unitX`, `unitY`, `unitZ`
- `Rotatable` — `rotate(_:)` with an associated rotation type
- `Tile: Coordinate, Rotatable` — the core protocol. Associated types: `C: Corner`, `D: Tile` (dual tile type), `E: Edge`, `SI: Sieve`, `ST: Stencil`, `V: Vertex`
- `Vertex: Coordinate` — a lattice vertex. Associated `T: Tile`. Exposes `tiles` (adjacent tiles) and `vertices` (adjacent vertices)
- `Corner` — `CaseIterable` enum of a tile's corners, with adjacency to neighbouring corners and edges
- `Edge` — `CaseIterable` enum of a tile's edges, with adjacency to neighbouring corners and edges
- `Rotation` — rotation as `turns` with `wrap(_:)`, `radians`, and static `identity`, `clockwise`, `counterClockwise`
- `Footprint` — an origin tile plus a list of tiles: `footprint`, `perimeter(_:)`, `vertices(_:)`, `intersects(_:)`, `unique(_:_:)`
- `Sieve` — the tile and vertex set for a scale: `origin`, `scale`, `tiles`, `vertices`
- `Stencil` — a subdivided geometric representation: `center`, `perimeter`, `division(_:)`, `vertex(_:)`
- `Scale` — enum: `.tile`, `.chunk`, `.region` (`.default` is `.tile`)

### Concrete Types

- `Hexagon: Tile` — flat-topped hexagon (sum == 0). Nested `Corner`, `Edge`, `Footprint`, `Rotation`, `Sieve`, `Stencil`, `Vertex` types. `D = Triangle`
- `Triangle: Tile` — per-tile orientation: `isPointy` (sum == 0) or flat (sum == -1). Same nested types. `D = Hexagon`

### Key Tile API

- `init(_ vector:_ lattice:)` — world-space to grid-space conversion
- `adjacent` — ordered set of neighbouring tiles, one per edge
- `neighbour(_ edge:)` — the tile across the given edge
- `vertex(_ corner:_ scale:)` / `vertices(_ scale:)` — lattice vertex for a corner, or all corners
- `corner(_ vertex:_ scale:)` — the corner a lattice vertex belongs to, if any
- `closest(vertex:_ scale:_ lattice:)` — the nearest vertex to a world-space vector
- `contains(_ vector:_ scale:_ lattice:)` — whether a world-space vector lies within the tile at a given scale
- `disc(_ radius:)` — all tiles within a hexagonal distance radius
- `distance(_ other:)` — distance between tiles (Manhattan / 2 for `Hexagon`)
- `child(_ size:)` / `parent(_ size:)` — scale hierarchy mapping (see Scale Transposition)
- `transpose(_ from:_ to:)` — map a tile between scales
- `sieve(_ scale:)` — the tile and vertex set for a scale
- `stencil(_ scale:)` — the subdivided geometric representation
- `size(for:)` — the size parameter for a scale
- `circumcircle(_:)` / `incircle(_:)` — world-space radii
- `intersects(_ bounds:_ scale:_ lattice:)` and `Tile.intersecting(_ bounds:_ scale:_ lattice:)` — bounds queries using Euclid's `Bounds`
- `Collection where Element: Tile` — `bounds(_:_:)`, `transpose(_:_:)`, `unique(_:_:)`

### Extensions

`Sources/Deltille/Extensions/` holds shared helpers: `Double.sqrt3d2` / `Double.sqrt3d3` constants, `Int.floorDivision`, and the `Vector` initializers from `Hexagon.Vertex` / `Triangle.Vertex` (the vector conversion formulas).

## Grid Coordinates

- Use integer cube-like coordinates x, y, z where x + y + z = 0
- For triangular lattices, use barycentric coordinates with different invariants:
  - Triangle centres: x + y + z == 0
  - Triangle corners: x + y + z == 1
- For hexagonal lattices, use barycentric coordinates with different invariants:
  - Hexagon centres: x + y + z == 0
  - Hexagon corners: x + y + z == 1 (alternating between 1 and -1 for adjacent corners)

## Coordinate System Conventions

### Hexagonal Lattice (Flat-topped)
- Origin is centre of a flat-topped hexagon
- Axial directions: x points down-right, y points up-right, z points up
- Cube coordinate constraint: x + y + z = 0
- 60° clockwise rotation: (x, y, z) → (-z, -x, -y)
- 60° counter-clockwise rotation: (x, y, z) → (-y, -z, -x)

### Triangular Lattice
- Origin is centre of a pointy triangle
- There is a single `Triangle` type; orientation is a per-tile property, not a separate lattice:
  - Pointy (pointy-up): x + y + z == 0, `isPointy` is true
  - Flat (pointy-down): x + y + z == -1, `isPointy` is false
- Adjacent triangles always have opposite orientation
- 120° clockwise rotation: (x, y, z) → (y, z, x)
- 120° counter-clockwise rotation: (x, y, z) → (z, x, y)

## Vector Conversions

### Hexagon Vertex to Vector
```
x_world = (x - 0.5*y - 0.5*z) * lattice
y_world = 0.0
z_world = (√3/2 * y - √3/2 * z) * lattice
```

### Triangle Vertex to Vector
```
x_world = (√3/2 * y - √3/2 * z) * lattice
y_world = 0.0
z_world = (x - 0.5*y - 0.5*z) * lattice
```

Note: Hexagon and Triangle swap x/z axes to align with their respective orientations.

The lattice property is used to scale the grid in world space to allow for fine/coarse grid resolutions. The default value for this is `lattice = 1.0`.

## Scale Hierarchy

### Hexagon Scale
- `.tile` - Single hexagon
- `.chunk` - 7 hexagons arranged in a ring around centre
- `.region` - 7 chunks of 7 hexagons arranged in a larger ring

### Triangle Scale
- `.tile` - Single triangle
- `.chunk` - 16 triangles arranged in a triangular pattern
- `.region` - 16 chunks of 16 triangles arranged in a larger pattern

## Rotation Implementation

### Hexagon Rotation
```swift
func rotate(_ rotation: Rotation) -> Self {
    var rotated = self
    for _ in 0..<rotation.turns {
        rotated = .init(-rotated.z, -rotated.x, -rotated.y)
    }
    return rotated
}
```
- 6 possible turns (60° increments)
- Rotation wraps to [0, 5] range
- Clockwise 1 turn = 60° clockwise
- Counter-clockwise 1 turn = 300° clockwise (5 turns)

### Triangle Rotation
```swift
func rotate(_ rotation: Rotation) -> Self {
    var rotated = self
    for _ in 0..<rotation.turns {
        rotated = .init(rotated.y, rotated.z, rotated.x)
    }
    return rotated
}
```
- 3 possible turns (120° increments)
- Rotation wraps to [0, 2] range
- Clockwise 1 turn = 120° clockwise
- Counter-clockwise 1 turn = 240° clockwise (2 turns)

## Footprint Implementation

### Hexagon Footprint Rotation

Footprints rotate tiles around the footprint origin (not world origin):
1. Convert each tile to offset from origin
2. Apply rotation to offset
3. Convert back to absolute position

```swift
public func rotate(_ rotation: Rotation) -> Self {
    let tiles = tiles.map {
        let relative = $0 - origin
        return relative.rotate(rotation)
    }
    return .init(origin, tiles)
}
```

### Triangle Footprint Rotation

Footprints rotate tiles around the footprint origin (not world origin) with a special handling for triangles with a pointy orientation:
1. Convert each tile to offset from origin
2. Apply rotation to offset
3. Convert back to absolute position

```swift
public func rotate(_ rotation: Rotation) -> Self {
    let tiles = tiles.map {
        let relative = origin.isPointy ? ($0 - origin) : (origin - $0)
        return relative.rotate(rotation)
    }
    return .init(origin, tiles)
}
```

## Neighbour Offsets

### Hexagon Neighbours (6 edges)
- `e0`: (+1, 0, -1)
- `e1`: (0, +1, -1)
- `e2`: (-1, +1, 0)
- `e3`: (-1, 0, +1)
- `e4`: (0, -1, +1)
- `e5`: (+1, -1, 0)

### Triangle Neighbours (3 edges)
- `e0`: (+1, 0, 0) or (-1, 0, 0) depending on orientation
- `e1`: (0, +1, 0) or (0, -1, 0) depending on orientation
- `e2`: (0, 0, +1) or (0, 0, -1) depending on orientation

## Scale Transposition

### Hexagon Scale Transposition
- `.tile` → `.chunk`: parent(2)
- `.tile` → `.region`: parent(2).parent().rotate(.counterClockwise)
- `.chunk` → `.tile`: child(2)
- `.chunk` → `.region`: parent().rotate(.counterClockwise)
- `.region` → `.tile`: child(2).child().rotate(.clockwise)
- `.region` → `.chunk`: child().rotate(.clockwise)

### Triangle Scale Transposition
- `.tile` → `.chunk`: parent()
- `.tile` → `.region`: parent().parent()
- `.chunk` → `.tile`: child()
- `.chunk` → `.region`: parent()
- `.region` → `.tile`: child().child()
- `.region` → `.chunk`: child()

## Validation Rules

### Coordinate Invariants
- Hexagon: Always verify x + y + z == 0
- Hexagon corners: Verify x + y + z == 1 or x + y + z == -1
- Triangle: Always verify x + y + z == 0 for centres
- Triangle corners: Verify x + y + z == 1

### Rotation Tests
- Test origin remains unchanged after rotation
- Test clockwise + counter-clockwise = identity
- Test multiple rotations wrap correctly
- Test negative turn counts are handled

### Scale Tests
- Test parent(child(tile)) == tile
- Test child(parent(tile)) == tile (when divisible)
- Test scale transposition preserves relative positions

# References

- [Amit Patel's Hexagon Grids](https://www.redblobgames.com/grids/hexagons/)
- [Boris the Brave's Ortho-Tiling](https://www.boristhebrave.com/2023/05/31/ortho-tiling/)
- [Oskar Stalberg's Procedural Generation](https://t.co/qakKgmxfai)
- [Pentomino](https://en.wikipedia.org/wiki/Pentomino)
- [Triangular Tiling](https://en.wikipedia.org/wiki/Triangular_tiling)
- [Hexagonal Tiling](https://en.wikipedia.org/wiki/Hexagonal_tiling)