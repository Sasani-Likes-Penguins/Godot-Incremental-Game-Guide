# Reference 11: Graphics with Affinity Designer 2 and Affinity Photo 2

Covers: Creating game-quality icons, UI elements, logos, and backgrounds without
generative AI, using only Affinity Designer 2 (vector) and Affinity Photo 2 (raster).
Designed for developers with little artistic skill.

---

## 11.1 The Tools

**Affinity Designer 2** (one-time purchase) -- vector graphics ⁽[⁴⁶](citations.md#46)⁾ ⁽[⁵¹](citations.md#51)⁾

- Best for: icons, logos, UI frames, buttons, progress bars, borders
- Key advantage: shapes scale infinitely with zero quality loss

**Affinity Photo 2** (one-time purchase) -- raster and photo editing ⁽[⁴⁸](citations.md#48)⁾

- Best for: backgrounds, textures, photo manipulation, atmospheric effects
- Key advantage: rich texture tools, adjustment layers, blending modes

The core insight for non-artists: drawing skill is not required to make effective game art.
What is required is composition skill: combining shapes, colors, and textures that already
exist. Every technique in this section uses only geometric shapes and reference images. ⁽[⁴⁹](citations.md#49)⁾

---

## 11.2 Affinity Designer 2 Interface

Affinity Designer 2 has three **Personas** (workspaces): ⁽[⁵¹](citations.md#51)⁾

| Persona | Use |
|---------|-----|
| Designer Persona (default) | Vector drawing: shapes, icons, logos |
| Pixel Persona | Painting and sketching with pixel brushes |
| Export Persona | Exporting slices and batch export |

Key panels (all under View then Studio):

- **Layers:** the layer stack, similar to Photoshop
- **Color:** fill and stroke color picker
- **Swatches:** saved color palettes
- **Stroke:** line width and style
- **Transform:** precise positioning and sizing

Naming every layer is strongly recommended. "Curve", "Layer", "Layer 2" becomes
unmanageable quickly in any project with more than a dozen elements.

---

## 11.3 Setting Up an Icon Document

Game icons work best at 64x64 pixels (or 32x32 for small icons): ⁽[⁴⁶](citations.md#46)⁾

1. File then New
2. Set: Width 64 px, Height 64 px, Resolution 72 DPI, Transparent background enabled
3. Enable pixel snapping: View then Snapping then Snap to Pixels
4. Enable pixel preview: View then View Mode then Pixel Preview

Pixel snapping is critical. Vector shapes that sit between pixel boundaries look blurry
when exported as PNG. Snapping forces every node to land on a whole pixel. ⁽[⁴⁹](citations.md#49)⁾

---

## 11.4 Icon Design: Shape Assembly

The shape assembly method lets developers create recognizable icons without drawing skill.
Every icon is built by combining and modifying basic geometric shapes. ⁽[⁴⁹](citations.md#49)⁾

### Example: Axe Icon for Woodcutting

```
Step 1: Create the blade
  - Rectangle Tool [M]: draw a 30x20 px rectangle
  - Node Tool [A]: drag the top-left corner node inward to create a trapezoid shape
  - This gives the axe blade

Step 2: Create the handle
  - Rectangle Tool: draw a 6x40 px rectangle
  - Rotate 20 degrees (Transform panel)
  - Position so the handle meets the blade bottom

Step 3: Add depth with Boolean operations
  - Draw a small triangle over the blade top edge
  - Select blade and triangle
  - Layer menu then Boolean then Subtract
  - This cuts a notch, giving the axe a cutting-edge appearance

Step 4: Apply color
  - Blade: steel gradient (dark gray to light gray to dark gray)
    Fill Tool [G]: drag to create linear gradient across blade
    Set left stop to #555, middle to #CCC, right to #444
  - Handle: warm brown (#8B4513 or similar)

Step 5: Add a 1px dark stroke
  - Select all shapes, set stroke color to #333, width 1px
  - This outline style makes icons legible at small sizes

Step 6: Group and export
  - Select all: Ctrl+A
  - Group: Ctrl+G
  - Name the group "woodcutting_icon"
```

### Boolean Operations Reference ⁽[⁴⁹](citations.md#49)⁾

| Operation | Result |
|-----------|--------|
| Add | Merges two shapes into one |
| Subtract | Cuts the top shape out of the bottom shape |
| Intersect | Keeps only the overlapping area |
| Divide | Splits both shapes where they overlap |
| XOR | Keeps non-overlapping areas only |

Subtract is the most useful for icon work. Subtract a circle from a square to get
a square with a round hole (suitable for a ring icon). Add two rectangles at 45 degrees
to get a cross shape.

---

## 11.5 Skill Icon Color Palette

Using consistent colors across all icons makes the skill set feel cohesive.
Define these as **Global Colors** in Affinity's Swatches panel: ⁽[⁴⁹](citations.md#49)⁾

| Skill | Background Color | Primary Shape |
|-------|----------------|---------------|
| Woodcutting | Forest green (#2D6A4F) | Axe or tree |
| Mining | Stone gray (#5C6370) | Pickaxe or gem |
| Fishing | Ocean blue (#1565C0) | Fish silhouette |
| Cooking | Warm orange (#E65100) | Flame or pot |
| Smithing | Charcoal (#37474F) | Hammer and anvil |
| Firemaking | Bright orange-red (#BF360C) | Flame |
| Crafting | Purple (#6A1B9A) | Needle and thread |
| Combat | Deep red (#B71C1C) | Sword or shield |

### Using Symbols for Consistent Icon Backgrounds ⁽[⁴⁷](citations.md#47)⁾

1. Create a 64x64 rounded rectangle (corner radius 8px) as the background shape
2. Layer then New Symbol
3. Name it "icon_background"
4. Drag the symbol to create identical backgrounds for every icon
5. Change each instance color without affecting others by unsyncing color while keeping the shape

---

## 11.6 UI Frame Design

UI frames for skill panels, inventory grids, and combat windows:

### Method: Layered Rectangles

```
Step 1: Outer frame
  - Rectangle: 200x120 px, corner radius 8px
  - Fill: dark navy #0D1117
  - Stroke: 1px, color #30363D

Step 2: Inner highlight (top edge only)
  - Rectangle: 196x2 px (nearly full width, 2px tall)
  - Position: at the very top inside the outer frame
  - Fill: white (#FFFFFF) at 20% opacity
  - This creates a raised glass-like appearance

Step 3: Header bar
  - Rectangle: 200x24 px at the top of the frame
  - Fill: slightly lighter than background (#161B22)
  - Top corners rounded (8px); bottom corners left square

Step 4: Export as PNG
  - Export Persona, slice the group, format PNG, transparent background
```

### Progress Bar Components

Create XP bars as two separate PNGs:

1. **Background (empty bar):** Long rectangle, dark color, rounded ends
2. **Fill (active bar):** Same dimensions, bright color (green for XP, blue for action timer)

Alternatively, Godot's built-in `StyleBoxFlat` (see Reference 08) handles progress bars
without needing any external images.

---

## 11.7 Logo Design for Non-Artists

### Method: Geometric Badge Logo ⁽[⁴⁷](citations.md#47)⁾

```
Step 1: Create a shield or hexagon shape
  - Use the built-in Shield or Polygon shape tool
  - 80x90 px, fill with the primary game color

Step 2: Add a subtle gradient
  - Fill: Linear Gradient, top slightly lighter, bottom slightly darker
  - This gives the shape dimension

Step 3: Add a letter or symbol
  - Text Tool [T]: type the first letter of the game name
  - Font: a bold geometric font (free options: Oswald, Bebas Neue from fontsquirrel.com)
  - Color: white, size 48px
  - Center in the shield

Step 4: Add the full game name below
  - Text Tool: type the full name
  - Font: same family, size 18px
  - Letter spacing of 2-3 units for a polished feel

Step 5: Add outer shadow
  - Select the entire logo group
  - Layer then Layer Effects then Outer Shadow
  - Color: same hue but darker; blur: 8px; offset: 0

Step 6: Export at multiple sizes
  - 512x512 px: for store pages and social media
  - 256x256 px: in-game use
  - 128x128 px: app icon
  - Use Export Persona with slices at different scales
```

---

## 11.8 Background Art with Affinity Photo 2

Backgrounds are the most accessible art to create convincingly. Free stock photos
(Pexels, Unsplash, Pixabay) can be transformed with adjustment layers: ⁽[⁴⁸](citations.md#48)⁾ ⁽[⁵⁰](citations.md#50)⁾

```
Step 1: Find a base image
  - Example: a forest photo for a woodcutting background
  - Download from pexels.com (free, no attribution required for most images)

Step 2: Open in Affinity Photo 2

Step 3: Reduce saturation partially
  - Layer then New Adjustment Layer then HSL
  - Drag Saturation left to -40 (keeps some color but removes the photographic look)

Step 4: Color grade to match the game palette
  - Layer then New Adjustment Layer then Curves
  - Drag the blue channel up slightly for a cold or fantasy feel
  - Alternatively drag red up and blue down for a warmer adventure RPG feel

Step 5: Add a vignette (dark edges direct attention to center)
  - New Layer (empty), fill with black (#000000)
  - Set blend mode to Multiply
  - Add a Layer Mask (Layers panel, mask icon)
  - Select the mask, then Filters then Blurs then Gaussian Blur (radius: 120px)
  - This creates a soft dark edge effect

Step 6: Add an atmospheric overlay
  - File then Place: import a free fog or particles PNG
  - Set layer blend mode to Screen
  - Adjust opacity to 20-40% for subtlety

Step 7: Export
  - File then Export then PNG
  - 1920x1080 px for full-screen backgrounds
  - 400x300 px for skill panel backgrounds
```

### Creating Tileable Textures ⁽[⁵²](citations.md#52)⁾

1. Open any texture photo in Affinity Photo 2
2. Filters then Distort then Offset: set to half the image width and half the height
3. The image now shows the seam in the center
4. Use the Clone Stamp tool to paint over and remove the visible seam
5. Repeat Offset and cloning until the seam is invisible from all angles
6. Export as PNG: the texture now tiles seamlessly

---

## 11.9 Exporting Assets for Godot

Godot prefers **PNG format** for all UI assets. ⁽[⁵³](citations.md#53)⁾

### Using the Export Persona in Affinity Designer 2

1. Switch to Export Persona (top-left icon)
2. Each named group or layer in the design becomes a slice
3. Click an icon group in the Layers panel to auto-create a slice
4. In the Export Options panel: Format PNG, Size 1x, Background transparent
5. Click Export Slices and choose the Godot project's `assets/icons/` folder

### Naming Convention

```
skill_woodcutting.png
skill_mining.png
item_logs.png
item_oak_logs.png
ui_panel_background.png
ui_button_normal.png
ui_xp_bar_fill.png
logo_main.png
bg_forest.png
```

### Importing in Godot

1. Drag PNG files into the FileSystem panel in Godot
2. Godot auto-imports them as `Texture2D` resources
3. For UI icons: select the file, go to the Import tab, set Filter to Nearest (prevents blur)
4. For background art: Filter Linear is fine (smooth scaling is appropriate)

### SVG Caveat

Godot's SVG support uses NanoSVG, which has significant limitations. ⁽[⁵⁴](citations.md#54)⁾
PNG export from Affinity Designer is always recommended for icons and UI elements.
SVG may be used for simple decorative shapes but complex paths often render incorrectly
in Godot's NanoSVG parser.

---

## 11.10 Free Art Resources

These resources accelerate icon creation without requiring original drawing:

| Resource | Contents | License |
|----------|---------|---------|
| game-icons.net | 4,000+ SVG game icons | CC BY 3.0 (attribution required) |
| kenney.nl | Complete icon and UI packs | CC0 (completely free) |
| opengameart.org | Various game art | Varies per asset (check each) |
| pexels.com | Stock photos for backgrounds | Free, no attribution needed |
| unsplash.com | High-quality stock photos | Free |
| fontsquirrel.com | Commercial-use fonts | Free commercial use |

Recommended workflow: download game-icons.net SVGs, open in Affinity Designer, apply
the game's color palette using Global Colors, and export at 64x64 px. A professional
icon set that matches the game's visual style can be produced in under an hour with
zero original drawing required.

---

## Sources

[46] design.tutsplus.com/tutorials/how-to-create-an-icon-in-affinity-designer -- icon workflow
[47] skillshare.com/en/blog/affinity-designer-beginners-guide -- tools overview, Export Persona
[48] design.tutsplus.com/tutorials/affinity-photo-for-beginners -- Affinity Photo beginner guide
[49] pixelbuddha.net/journal/tutorials/icon-set-in-affinity-designer -- icon set creation workflow
[50] frankentoonstudio.com/design-school/using-textures-in-affinity-designer -- texture techniques
[51] design.tutsplus.com/tutorials/affinity-designer-2-get-to-know-the-interface -- personas, interface
[52] duitdesign.com/how-to-use-affinity-designer-to-produce-smooth-textures -- seamless textures
[53] docs.godotengine.org importing_images -- supported formats, import settings
[54] github.com/godotengine/godot/issues/16180 -- SVG limitations in Godot

---

*Back to [GitHub Workflow](10-github-workflow.md) | Back to [Complete Guide](../complete-guide.md)*
