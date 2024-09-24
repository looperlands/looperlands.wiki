Welcome to the Looperlands Map-Making Guide on **Lights and Shadows**. This comprehensive documentation is designed to help map-makers understand and utilize the lighting and shadow system within the Tiled Map Editor to create immersive and atmospheric environments.

## Table of Contents

- [Introduction](#introduction)
- [Understanding Lights and Shadows](#understanding-lights-and-shadows)
- [Methods for Adding Lights](#methods-for-adding-lights)
  - [Method 1: Adding Lights via Tile Custom Properties](#method-1-adding-lights-via-tile-custom-properties)
  - [Method 2: Drawing Light Sources on the 'lights' Object Layer](#method-2-drawing-light-sources-on-the-lights-object-layer)
    - [2a. Circular Light Sources](#2a-circular-light-sources)
    - [2b. Rectangular Light Sources (Global Light)](#2b-rectangular-light-sources-global-light)
- [Adding Shadows](#adding-shadows)
- [Light Properties](#light-properties)
  - [Properties for Tile-Based Lights](#properties-for-tile-based-lights)
  - [Properties for Object Layer Lights](#properties-for-object-layer-lights)
- [Examples and Best Practices](#examples-and-best-practices)
  - [Creating Ambient Lighting](#creating-ambient-lighting)
  - [Designing Light Sources (Torches, Lamps)](#designing-light-sources-torches-lamps)
  - [Implementing Global Lighting](#implementing-global-lighting)
- [Advanced Tips](#advanced-tips)
  - [Combining Light Methods](#combining-light-methods)
  - [Animating Lights](#animating-lights)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
  - [Debugging Tips](#debugging-tips)
- [Conclusion](#conclusion)
- [Additional Resources](#additional-resources)

---

## Introduction

The **Lights and Shadows System** in Looperlands allows map-makers to create dynamic and realistic lighting effects, enhancing the visual atmosphere of the game. By strategically placing lights and shadows, you can simulate various environments, from dimly lit dungeons to brightly illuminated outdoor scenes.

This guide will walk you through the methods of adding lights and shadows to your map, configuring their properties, and understanding how they affect the gameplay experience.

---

## Understanding Lights and Shadows

- **Lights**: Sources of illumination that affect how tiles and objects are rendered in terms of brightness and color.
- **Shadows**: Areas where light is obstructed, creating contrast and depth in the environment.

By manipulating lights and shadows, you can:

- **Guide player movement**: Highlight important areas or paths.
- **Set the mood**: Create a sense of mystery, danger, or tranquility.
- **Enhance realism**: Simulate natural lighting conditions like torches, lamps, or sunlight.

---

## Methods for Adding Lights

Map-makers have two primary methods to add lights to their maps, which can be combined for complex lighting setups.

### Method 1: Adding Lights via Tile Custom Properties

- **Purpose**: Attach light sources directly to specific tiles in your tileset.
- **Usage**:
  - Ideal for tiles that represent light-emitting objects (e.g., torches, lanterns).
  - Automatically adds a light source wherever the tile is placed on the map.

**Steps**:

1. **Open your tileset** in Tiled Map Editor.
2. **Select the tile** that represents a light source.
3. **Add custom properties** to the tile (explained in [Light Properties](#properties-for-tile-based-lights)).
4. **Place the tile** on your map wherever you want the light source to appear.

### Method 2: Drawing Light Sources on the 'lights' Object Layer

- **Purpose**: Manually place light sources anywhere on the map, independent of tiles.
- **Usage**:
  - Offers more control over light placement and properties.
  - Suitable for dynamic environments or special effects.

#### 2a. Circular Light Sources

- **Use**: Simulate point light sources that radiate light in all directions.
- **Steps**:
  1. **Create a circle object** on the `lights` object layer where you want the light source.
  2. **Configure properties** for the light (see [Light Properties](#properties-for-object-layer-lights)).

#### 2b. Rectangular Light Sources (Global Light)

- **Use**: Apply lighting effects over a large area or entire scene.
- **Purpose**:
  - Create ambient lighting conditions.
  - Useful for scenes that combine indoor and outdoor areas.
- **Steps**:
  1. **Draw a rectangle** on the `lights` object layer covering the desired area.
  2. **Configure global light properties** (some properties do not apply).

---

## Adding Shadows

- **Purpose**: Define areas where light is obstructed, creating realistic shadow effects.
- **Usage**:
  - Shadows are added by drawing polygons on the `shadows` object layer.
  - Shadows do not have custom properties.

**Steps**:

1. **Select the `shadows` object layer** in Tiled.
2. **Use the Polygon Tool** to draw the shape of the shadow.
3. **Place the shadow polygons** where you want light to be blocked.

---

## Light Properties

### Properties for Tile-Based Lights

When adding lights via tile custom properties, the following properties are available:

- **`light`**:
  - **Type**: Number (0 - 1)
  - **Purpose**: Intensity of the light source.
  - **Default**: `1`

- **`radius`**:
  - **Type**: Number
  - **Purpose**: The reach of the light in tiles (fades out from the center).
  - **Example**: `5`

- **`innerRadius`**:
  - **Type**: Number
  - **Purpose**: Radius of full intensity before fading starts.
  - **Default**: `0`

- **`color`**:
  - **Type**: String (`"R,G,B"`)
  - **Purpose**: Color of the light.
  - **Example**: `"190,140,255"`

- **`shadow`**:
  - **Type**: Number (0 - 1)
  - **Purpose**: Strength of the shadows cast by this light.
  - **Default**: Shadows are not cast if not set.

- **`spread`**:
  - **Type**: Number (0 - 360)
  - **Purpose**: Width of the light beam in degrees.
  - **Usage**: Creates directional lights (e.g., spotlights).

- **`innerSpread`**:
  - **Type**: Number
  - **Purpose**: Inner angle where the light is at full intensity.
  - **Default**: `0`

- **`angle`**:
  - **Type**: Number (Degrees)
  - **Purpose**: Direction the light is facing.
  - **Usage**: Only relevant when `spread` is defined.
  - **Reference**: `0` degrees points downwards.

- **`animation`**:
  - **Type**: String
  - **Purpose**: Animation effect applied to the light.
  - **Options**: `"fire"` for a flickering effect.

### Properties for Object Layer Lights

Properties for lights drawn on the `lights` object layer (circles and rectangles):

- **All properties from Tile-Based Lights** apply, except:

  - **For Rectangular Lights (Global Lights)**:

    - **Properties that do not apply**:
      - `radius`
      - `innerRadius`
      - `shadow`
      - `spread`
      - `innerSpread`
      - `animation`

**Note**: Global lights affect the entire area of the rectangle and are typically used for ambient lighting.

---

## Examples and Best Practices

### Creating Ambient Lighting

- **Scenario**: Simulating moonlight in an outdoor scene at night.
- **Method**: Use a rectangular light on the `lights` object layer.

**Steps**:

1. **Draw a rectangle** covering the entire outdoor area.
2. **Set properties**:
   - `light`: `0.3` (dim light)
   - `color`: `"100,100,255"` (cool blue tone)
   - `dn_cycle`: `false` (if you want to override the day/night cycle)

### Designing Light Sources (Torches, Lamps)

- **Scenario**: Adding torches along a dungeon wall.
- **Method**: Add lights via tile custom properties.

**Steps**:

1. **Select the torch tile** in your tileset.
2. **Add properties**:
   - `light`: `1`
   - `radius`: `6`
   - `innerRadius`: `2`
   - `color`: `"255,140,0"` (warm orange tone)
   - `shadow`: `0.5`
   - `animation`: `"fire"`
3. **Place the torch tiles** along the walls in your map.

### Implementing Global Lighting

- **Scenario**: Creating a dark cave with a specific ambient light level.
- **Method**: Use a rectangular light to set the overall lighting.

**Steps**:

1. **Draw a rectangle** covering the entire cave area on the `lights` object layer.
2. **Set properties**:
   - `light`: `0.2` (very dim)
   - `color`: `"50,50,50"` (dark grey)
3. **Add individual light sources** (e.g., glowing crystals) using circle lights or tile-based lights to highlight areas.

---

## Advanced Tips

### Combining Light Methods

- **Purpose**: Achieve complex lighting effects by using both tile-based lights and object layer lights.
- **Example**:
  - Use tile-based lights for static light sources like torches.
  - Add circle lights on the `lights` layer for dynamic or temporary light sources (e.g., magic spells).

### Animating Lights

- **Animating Light Intensity**:
  - Use the `animation` property with the value `"fire"` to create a flickering effect.
- **Custom Animations**:
  - Currently, only `"fire"` is supported, but check for updates for additional animation options.

---

## Troubleshooting

### Common Issues

1. **Lights Not Appearing**:

   - **Problem**: Light sources are not visible in-game.
   - **Solution**:
     - Ensure properties are correctly set (no typos).
     - Verify that the `lights` layer is correctly named and positioned.
     - Confirm that the light intensity (`light`) is above `0`.

2. **Shadows Not Casting**:

   - **Problem**: Shadows are not appearing where expected.
   - **Solution**:
     - Check that the `shadow` property is set on the light source.
     - Ensure that shadow polygons are correctly drawn on the `shadows` layer.

3. **Light Properties Not Applied**:

   - **Problem**: Custom properties seem to have no effect.
   - **Solution**:
     - Verify property names and values.
     - For tile-based lights, make sure you are editing the tile's properties, not the tile layer.

### Debugging Tips

- **Test in Small Sections**:
  - Focus on a small area to test lighting effects before applying them to the entire map.
- **Use Distinct Colors**:
  - Assign unique colors to different light sources to easily identify them during testing.
- **Check Layer Order**:
  - Ensure the `lights` and `shadows` layers are correctly ordered relative to other layers.

---

## Conclusion

By mastering the Lights and Shadows System in Looperlands, you can create visually compelling and immersive environments that enhance gameplay. Remember to:

- **Choose the appropriate method** for adding lights based on your needs.
- **Configure light properties** carefully to achieve the desired effects.
- **Utilize shadows** to add depth and realism.
- **Experiment and iterate** to find the best lighting setup for your map.

With these tools and techniques, you can bring your maps to life and provide players with memorable experiences.

---

*Happy map-making!*

---

**Note**: This documentation is intended for use with the Looperlands game and is specific to its lighting and shadow system implementation.