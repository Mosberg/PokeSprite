# PokéSprite

## A Pokémon-Native Graphics Studio for Decomp Projects

PokéSprite is a specialized fork of [LibreSprite](https://github.com/LibreSprite/LibreSprite) designed for Pokémon ROM hacking, decompilation, fangames, and asset production.

It is not merely a generic pixel editor with Pokémon presets. It is a complete graphics IDE that understands Pokémon asset structures, hardware constraints, palette rules, compression formats, build systems, and decomp project layouts.

## Vision

PokéSprite aims to become the definitive visual production environment for Pokémon graphics work.

Instead of treating a Pokémon as a collection of unrelated PNG and palette files, PokéSprite treats it as a connected asset workspace. Artists, hackers, and developers can open, edit, validate, convert, and export Pokémon assets while remaining aware of the target game and hardware.

The project should make Pokémon asset creation as streamlined as modern software development:

- Open a species, not a loose set of files.
- Edit sprites, palettes, icons, overworlds, and animations in one workspace.
- Validate assets against real GB, GBC, and GBA constraints.
- Export directly into supported decomp project formats.
- Build affected assets without leaving the editor.

## Target Projects

PokéSprite should support projects using common Pokémon decompilation and ROM-hacking conventions, including:

- `pokered`
- `pokeyellow`
- `pokegold`
- `pokecrystal`
- `pokegold-spaceworld`
- `pokeruby`
- `pokesapphire`
- `pokefirered`
- `pokeleafgreen`
- `pokeemerald`
- `pokeemerald-expansion`
- `pokeemerald-expansion-ex`
- RH Hideout projects
- PRET projects
- Modern decomp forks and custom engine projects

Project support should be driven by configurable project profiles rather than hard-coded assumptions. This allows community forks, custom engines, and modified asset layouts to work without changing the editor core.

## Core Design Principles

### Pokémon-Native Workflow

PokéSprite should understand Pokémon assets as first-class objects.

A user should be able to select:

```text
File → Open Pokémon Species → Pikachu
```

And receive a complete species workspace containing relevant assets such as:

```text
graphics/pokemon/pikachu/
├── front.png
├── back.png
├── icon.png
├── footprint.png
├── normal.pal
├── shiny.pal
├── overworld.png
├── overworld_normal.pal
└── overworld_shiny.pal
```

The exact files, naming conventions, dimensions, palettes, and export paths should be determined by the active project profile.

### Zero Conversion Guesswork

PokéSprite should natively understand common Pokémon graphics formats.

Supported formats should include:

```text
.1bpp
.2bpp
.4bpp
.8bpp
.gbapal
.pal
.lz
.smol
.bin
.pic
.attrmap
.tilemap
```

The editor should import, preview, edit, validate, and export these formats without requiring users to leave the application or rely on external conversion tools.

### Hardware-Aware Editing

Every asset should be validated against the constraints of its target platform.

PokéSprite should support hardware profiles for:

| Platform         | Primary validation focus                                           |
| ---------------- | ------------------------------------------------------------------ |
| Game Boy         | 2bpp graphics, limited palettes, tile constraints, GB compression  |
| Game Boy Color   | 2bpp graphics, expanded palette handling, GBC-specific constraints |
| Game Boy Advance | 4bpp and 8bpp graphics, RGB555 palettes, tile and VRAM constraints |

Validation should occur while editing, not only at export time.

## Major Systems

### Project Browser

The default sidebar should replace a generic file explorer with a Pokémon-aware project browser.

It should present assets by logical domain:

```text
Species
Trainers
Items
Tilesets
Maps
Animations
UI
Fonts
Portraits
Battle Backgrounds
```

Each domain should expose project-relevant assets. For example, the Species browser should show species, forms, variants, palettes, sprites, icons, footprints, and overworld sprites as related objects.

### Species Workspace

Opening a species should load all related assets into a unified workspace.

Tabs may include:

```text
Front Sprite
Back Sprite
Animated Front
Icon
Footprint
Overworld
Normal Palette
Shiny Palette
Forms
```

The workspace should support:

- Simultaneous editing of related assets.
- Palette-linked editing across sprites.
- Form switching, including Mega, regional, Gigantamax, and custom forms.
- Automatic propagation of shared palette changes where appropriate.
- Per-form asset overrides.
- Visual comparison between normal and shiny assets.

### Universal Asset Definitions

PokéSprite should use a data-driven asset definition system rather than embedding rules directly in application code.

Example asset definition:

```json
{
  "id": "pokemon_front_sprite",
  "name": "Front Sprite",
  "generation": 3,
  "target": "gba",
  "width": 64,
  "height": 64,
  "bpp": 4,
  "paletteSize": 16,
  "transparency": "index0",
  "compression": "lz77",
  "exportPath": "graphics/pokemon/{species}/front.4bpp",
  "paletteExportPath": "graphics/pokemon/{species}/normal.gbapal"
}
```

This approach enables:

- New project profiles without editor changes.
- Community-maintained asset definitions.
- Accurate validation for custom engines.
- Support for future Pokémon generations and fan-made systems.
- Clear separation between editor logic and game-specific rules.

### Hardware Validation Layer

A central subsystem, provisionally named `PokemonHardwareManager`, should enforce target-platform rules.

It should validate:

```text
Image dimensions
Palette count
Bit depth
Tile boundaries
Tile count
Transparency rules
RGB555 compliance
Metatile limits
Compression requirements
Animation frame consistency
```

Validation should produce actionable errors and warnings.

Example:

```text
Warning: Charizard Front Sprite
Tile (6, 3) uses 21 colors.

Target: Game Boy Advance
Allowed visible colors: 15

Suggested actions:
- Merge similar colors
- Reduce palette usage
- Reindex palette
- Open Palette Studio
```

### Live Asset Validator

The validator should run continuously during editing and before export.

It should detect:

```text
Palette overflow
Invalid transparency
Incorrect dimensions
Corrupt metatile layouts
Invalid shiny palettes
Tile count overflow
Invalid icon palettes
Broken animation sheets
Mixed RGB555 colors
Missing required assets
Inconsistent form assets
```

Each issue should include:

- The affected asset.
- The exact location or object.
- The hardware or project rule violated.
- A recommended fix.
- An optional automatic repair action.

## Production Tools

### Sprite Conversion Engine

PokéSprite should include conversion tools for moving assets between generations and hardware targets.

Supported conversion paths:

```text
Gen 1 → Gen 2
Gen 1 → Gen 3
Gen 2 → Gen 3
Gen 3 → Gen 2
Gen 3 → Gen 1
```

Conversion should handle:

- Canvas resizing.
- Palette expansion or reduction.
- Color quantization.
- Tile rebuilding.
- Transparency repair.
- Index preservation.
- Format conversion.
- Compression conversion.

Conversions should be previewable and reversible where possible. The original source asset should never be overwritten unless the user explicitly confirms it.

### Pokémon Animation Editor

PokéSprite should replace the generic LibreSprite timeline with a Pokémon-oriented animation system.

It should support:

```text
Battle animations
Icon animations
Overworld animations
Trainer throw animations
Tileset animations
Particle animations
```

Preview modes should include:

```text
Game Boy
Game Boy Color
Game Boy Advance
```

The animation editor should support frame timing, palette animation, onion skinning, tile-based animation, and hardware-accurate previewing.

### Palette Studio

PokéSprite needs a dedicated palette editor rather than treating palettes as secondary color pickers.

Features should include:

#### RGB555 Lock

Automatically snap colors to valid GBA RGB555 values.

Example values:

```text
248
240
232
224
216
208
200
```

#### Shiny Palette Generator

Generate shiny palettes while preserving palette indices and sprite compatibility.

Preset styles:

```text
Classic
Gen 2
Modern
Custom
```

The generator should preserve transparency, shared palette entries, and index relationships.

#### Palette Diff Viewer

Show side-by-side comparisons between:

```text
Normal palette
Shiny palette
Original and modified palettes
Imported and exported palettes
```

Differences should be visualized per index, with warnings for changes that may affect linked sprites.

### Tileset Studio

PokéSprite should include a dedicated tileset environment for map and environment graphics.

It should support:

```text
Primary tilesets
Secondary tilesets
Metatiles
Attributes
Collision data
Terrain data
Layers
Animated tiles
```

The Tileset Studio should integrate with Porytiles-oriented workflows where applicable, while remaining compatible with project-specific tileset structures.

### Map Graphics Studio

PokéSprite should provide tools for map-related graphics.

Supported asset types:

```text
Region maps
Town maps
Minimaps
World maps
Dungeon maps
```

The editor should import and export Porymap-compatible assets where the active project profile supports it.

## Project Integration

### Asset Registration Wizard

Instead of manually editing C headers and source files, users should register assets through a guided workflow.

For example:

```text
Register New Species
```

PokéSprite should generate project-appropriate entries such as:

```text
INCBIN declarations
Species metadata
Palette entries
Icon entries
Form entries
Graphics constants
```

Generated code should follow the active project’s conventions. Users should always be able to preview the diff before applying changes.

### Build Integration

PokéSprite should detect supported decomp projects and provide direct build actions.

Possible actions:

```text
Build Asset
Build Species
Build Graphics
Build Project
```

The editor should run the appropriate project build command, such as:

```bash
make -j
```

It should parse compiler and asset errors, link them to affected files, and provide jump-to-source functionality where possible.

### Compression Studio

PokéSprite should include a compression inspection and conversion tool.

Supported compression formats:

```text
LZ77
SMOL
FastSMOL
GB compression
GBC compression
```

Supported bit depths:

```text
1bpp
2bpp
4bpp
8bpp
```

The Compression Studio should show:

```text
Source asset
Compressed output
Decompressed preview
Compression ratio
Byte size
```

## Optional AI Assistance

AI features should be optional, offline-friendly where possible, and never silently modify user assets.

Potential features:

### Sprite Cleanup

Automatically detect and repair:

```text
Stray pixels
Palette issues
Transparency errors
RGB555 violations
Index inconsistencies
```

### Generation Conversion Assistant

Assist with converting assets between generation styles while preserving proportions, silhouettes, and palette structure.

### Palette Suggestions

Generate palette options for:

```text
Normal palettes
Shiny palettes
Regional variants
Retro GBC palettes
Custom themes
```

All AI-generated results should be treated as suggestions. The user must review and approve changes before they are applied.

## Plugin SDK

PokéSprite should be extensible through a plugin system.

Plugins should be able to add:

```text
Importers
Exporters
Validators
Generators
Editors
Viewers
Converters
Project profiles
```

Potential plugin languages:

```text
Lua
JavaScript
Python
C++
```

The SDK should expose stable APIs for:

- Asset access.
- Palette manipulation.
- Canvas editing.
- Validation rules.
- Project profiles.
- Export pipelines.
- UI panels.
- Build hooks.

## Performance Targets

PokéSprite should remain responsive while handling large, real-world decomp projects.

Target capabilities:

```text
8K sprite sheets
10,000+ tiles
1,000+ species
Entire pokeemerald-expansion graphics folders
Large tilesets and map asset collections
```

Performance work should prioritize:

- Lazy asset loading.
- Cached previews.
- Efficient palette indexing.
- Background validation.
- Incremental builds.
- Project-level asset indexing.

## Recommended Architecture

```text
PokéSprite
│
├── Core
│   ├── Editor
│   ├── Renderer
│   ├── FileSystem
│   ├── UndoSystem
│   ├── Settings
│   └── UI
│
├── Pokémon Domain
│   ├── Species
│   ├── Trainers
│   ├── Items
│   ├── Tilesets
│   ├── Maps
│   ├── Animations
│   └── UI Assets
│
├── Project Profiles
│   ├── pokered
│   ├── pokecrystal
│   ├── pokeemerald
│   ├── pokeemerald-expansion
│   └── Custom
│
├── Hardware Validation
│   ├── GBValidator
│   ├── GBCValidator
│   └── GBAValidator
│
├── Import / Export
│   ├── 1BPP
│   ├── 2BPP
│   ├── 4BPP
│   ├── 8BPP
│   ├── LZ
│   ├── SMOL
│   ├── GBAPAL
│   └── PNG
│
├── Conversion
│   ├── Gen1
│   ├── Gen2
│   └── Gen3
│
├── Tools
│   ├── PaletteStudio
│   ├── SpriteStudio
│   ├── AnimationStudio
│   ├── TilesetStudio
│   ├── MapGraphicsStudio
│   ├── CompressionStudio
│   └── RegistrationWizard
│
├── Build Integration
│   ├── ProjectDetector
│   ├── BuildRunner
│   └── ErrorParser
│
└── Plugins
    ├── PluginAPI
    ├── PluginLoader
    └── ExamplePlugins
```

## Development Phases

### Phase 1: Foundation

- Fork LibreSprite.
- Preserve GPLv2 licensing and upstream attribution.
- Create project-profile architecture.
- Implement basic PNG, palette, and indexed-color editing.
- Add GB, GBC, and GBA validation rules.
- Build a minimal Species Workspace.

### Phase 2: Decomp Integration

- Add native support for core graphics formats.
- Implement project detection.
- Add asset import and export.
- Create the Asset Registration Wizard.
- Add build integration and error parsing.

### Phase 3: Advanced Production

- Build Palette Studio.
- Build Tileset Studio.
- Build Animation Studio.
- Add compression tools.
- Add generation conversion workflows.
- Add plugin SDK.

### Phase 4: Ecosystem

- Publish project-profile templates.
- Support community asset definitions.
- Add plugin marketplace or repository.
- Expand support for custom engines and fan projects.
- Optimize for very large projects.

## Mission Statement

**PokéSprite should be a pixel editor that understands Pokémon assets.**

**More importantly, it should be a Pokémon graphics IDE: a complete environment for editing, validating, converting, organizing, and building Pokémon decomp graphics.**

PokéSprite should make Pokémon asset creation fast, safe, and accessible while respecting the technical constraints of the games and the conventions of the communities that build them.

## Key improvements

- **Consistent naming:** Uses **PokéSprite** throughout instead of switching between “PokéSprite” and “PokéSprite.”
- **Clearer product positioning:** Describes it as a Pokémon graphics IDE rather than only a specialized pixel editor.
- **More realistic architecture:** Adds project profiles, undo support, build integration, plugin APIs, and a Pokémon domain layer.
- **Data-driven design:** Moves asset rules into JSON-like definitions, which is essential for supporting many decomp forks without hard-coding every layout.
- **Actionable validation:** Turns warnings into specific, fixable issues with suggested actions.
- **Safer conversion workflow:** Makes conversions previewable and prevents silent overwrites.
- **Practical roadmap:** Separates an achievable MVP from advanced features such as AI assistance and plugins.
- **Licensing awareness:** Explicitly preserves LibreSprite’s GPLv2 obligations and attribution. [github](https://github.com/LibreSprite/LibreSprite)
