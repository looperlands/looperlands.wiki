Welcome to the Looperlands Map-Making Guide on **Camera Control and Scene Management**. This comprehensive documentation is designed to help map-makers understand and utilize the scene system within the Tiled Map Editor to control camera behavior, enhance player experience, and optimize map design.

## Table of Contents

- [Introduction](#introduction)
- [Understanding Scenes](#understanding-scenes)
  - [What is a Scene?](#what-is-a-scene)
  - [Camera Behavior within a Scene](#camera-behavior-within-a-scene)
- [Setting Up Scenes in Tiled](#setting-up-scenes-in-tiled)
  - [Creating the Scenes Object Layer](#creating-the-scenes-object-layer)
  - [Defining Scene Areas](#defining-scene-areas)
- [Configuring Scene Properties](#configuring-scene-properties)
  - [Name](#name)
  - [Message](#message)
  - [Background Color (`bg`)](#background-color-bg)
  - [Day/Night Cycle (`dn_cycle`)](#daynight-cycle-dn_cycle)
  - [Darkness Level (`darkness`)](#darkness-level-darkness)
- [Scene Behavior and Rendering](#scene-behavior-and-rendering)
  - [Camera Constraints](#camera-constraints)
  - [Optimizing Map Performance](#optimizing-map-performance)
- [Examples and Best Practices](#examples-and-best-practices)
  - [Creating an Indoor Scene](#creating-an-indoor-scene)
  - [Designing Outdoor Areas](#designing-outdoor-areas)
  - [Using Background Colors Effectively](#using-background-colors-effectively)
- [Advanced Tips](#advanced-tips)
  - [Managing Multiple Scenes](#managing-multiple-scenes)
  - [Transitions Between Scenes](#transitions-between-scenes)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
  - [Debugging Tips](#debugging-tips)
- [Conclusion](#conclusion)
- [Additional Resources](#additional-resources)

---

## Introduction

In Looperlands, **scenes** are used to control the camera's movement and define what areas of the map are visible to the player at any given time. By properly configuring scenes in the Tiled Map Editor, you can create immersive environments, such as confined indoor spaces, expansive outdoor areas, and more.

This guide will walk you through the process of setting up scenes, configuring their properties, and understanding how they affect camera behavior and rendering in the game.

---

## Understanding Scenes

### What is a Scene?

A **scene** in Looperlands is a designated area on the map that defines the boundaries within which the camera can move. Scenes are created as objects on a specific layer in the Tiled Map Editor and come with customizable properties that influence both the visual and gameplay experience.

### Camera Behavior within a Scene

When a player enters a scene:

- The **camera attempts to keep the player centered** within the scene boundaries.
- If the player moves towards the edge of the scene, the camera **stops moving upon reaching the edge**. The player can continue moving, but the camera won't follow beyond the scene's limits.
- **Everything outside the scene** is **not rendered**, which helps optimize performance and allows map-makers to design scenes without worrying about adjacent areas being visible.

---

## Setting Up Scenes in Tiled

To utilize scenes in your map, you'll need to set them up correctly in the Tiled Map Editor.

### Creating the Scenes Object Layer

1. **Open your map** in the Tiled Map Editor.
2. **Add a new Object Layer**:
   - Click on the **Layers Panel**.
   - Click the **"Add layer" icon** and select **"Object Layer"**.
   - **Name the layer** `scenes` (case-sensitive).

   ![Add Object Layer](images/add_object_layer.png)

3. **Ensure the `scenes` layer is properly positioned**:
   - The `scenes` layer should be **above** the tile layers in the layer stack to ensure it is recognized correctly.

### Defining Scene Areas

1. **Select the `scenes` layer** in the Layers Panel.
2. **Draw Scene Objects**:
   - Use the **Rectangle Tool** (or other shape tools) to draw areas representing your scenes.
   - Each scene should be a **separate object** on the `scenes` layer.

   ![Draw Scene Objects](images/draw_scene_objects.png)

3. **Set Properties for Each Scene**:
   - Click on a scene object to select it.
   - In the **Properties Panel**, you'll set various custom properties (explained in the next section).

---

## Configuring Scene Properties

Each scene can have several custom properties that influence its behavior and appearance. To add a property, click the **"+" icon** in the Properties Panel and enter the property name and value.

### Name

- **Property**: `Name`
- **Type**: String
- **Purpose**: A label for the scene, displayed in the status bar when the player enters the scene.
- **Usage**:
  - Helps identify the scene within Tiled.
  - Provides a short, descriptive name displayed to players.

**Example**:

- `Name`: `"Ancient Library"`

### Message

- **Property**: `Message`
- **Type**: String
- **Purpose**: A longer message displayed in the status bar when the player enters the scene.
- **Usage**:
  - Can provide additional information or flavor text to the player.
  - Used when `Name` is a short label but you want to display a more detailed message.

**Example**:

- `Message`: `"You have entered the mysterious Ancient Library. Dusty tomes line the walls."`

### Background Color (`bg`)

- **Property**: `bg`
- **Type**: String (RGB format)
- **Purpose**: Defines the background color displayed when the scene is smaller than the camera's view.
- **Usage**:
  - Ensures there are no empty spaces around small scenes.
  - The color should be in RGB format: `"rgb(R, G, B)"` where R, G, B are integers between 0 and 255.

**Example**:

- `bg`: `"rgb(12, 33, 55)"`

### Day/Night Cycle (`dn_cycle`)

- **Property**: `dn_cycle`
- **Type**: Boolean (`true` or `false`)
- **Purpose**: Determines whether the scene uses the global day/night lighting cycle.
- **Usage**:
  - Set to `true` if you want the scene to reflect the game's day/night changes.
  - Set to `false` for scenes where lighting should remain constant (e.g., indoor areas).

**Example**:

- `dn_cycle`: `false`

### Darkness Level (`darkness`)

- **Property**: `darkness`
- **Type**: Number (between `0` and `1`)
- **Purpose**: Defines the darkness level of the scene when `dn_cycle` is `false`.
- **Usage**:
  - `0` represents completely dark.
  - `1` represents fully lit.
  - If not defined, the default value is `1`.

**Example**:

- `darkness`: `0.5`

---

## Scene Behavior and Rendering

### Camera Constraints

- **Inside the Scene**:
  - The camera will **follow the player**, keeping them centered as much as possible.
- **At the Scene Edge**:
  - When the camera reaches the edge of the scene, it **stops moving**.
  - The player can continue moving towards the edge, but the camera remains stationary.
- **Benefits**:
  - Creates a sense of confinement in indoor scenes.
  - Allows for controlled reveal of the environment.

### Optimizing Map Performance

- **Non-Rendered Areas**:
  - Areas outside the current scene are **not rendered**.
  - This reduces the processing load and improves performance.
- **Design Implications**:
  - You can place scenes adjacent to each other without worrying about visual overlap.
  - Scenes can be designed as standalone areas, saving space in the map file.

---

## Examples and Best Practices

### Creating an Indoor Scene

**Scenario**: Designing a small house interior.

1. **Draw the Scene**:
   - Create a rectangle encompassing the interior of the house.

2. **Set Scene Properties**:
   - `Name`: `"Cozy Cottage"`
   - `Message`: `"You step into a warm, cozy cottage."`
   - `bg`: `"rgb(34, 17, 0)"` (a dark brown to simulate walls)
   - `dn_cycle`: `false` (lighting remains constant)
   - `darkness`: `0.8` (slightly dim to simulate indoor lighting)

3. **Camera Behavior**:
   - The camera will not move beyond the cottage walls.
   - The player feels enclosed within the cottage.

### Designing Outdoor Areas

**Scenario**: Creating an open field.

1. **Draw the Scene**:
   - Define a large rectangle covering the entire field area.

2. **Set Scene Properties**:
   - `Name`: `"Sunlit Meadow"`
   - `dn_cycle`: `true` (to reflect day/night changes)

3. **Camera Behavior**:
   - The camera follows the player throughout the field.
   - At the edges, the camera stops, keeping the player within the field of view.

### Using Background Colors Effectively

- **Purpose**:
  - To fill any empty space when the scene is smaller than the camera's viewport.
- **Recommendations**:
  - Match the `bg` color to the dominant color of the scene's surroundings.
  - For indoor scenes, use darker shades to simulate walls or boundaries.
  - For outdoor scenes with `dn_cycle` set to `false`, use a sky color.

---

## Advanced Tips

### Managing Multiple Scenes

- **Overlapping Scenes**:
  - Avoid overlapping scene objects unless intentional.
  - Overlapping scenes can cause unexpected camera behavior.

- **Naming Conventions**:
  - Use consistent naming to keep track of scenes.
  - Prefix indoor scenes with `Indoor_` and outdoor scenes with `Outdoor_`.

- **Organizing Scenes**:
  - Consider grouping related scenes together in the map layout.
  - Use Tiled's grouping features to keep the `scenes` layer organized.

### Transitions Between Scenes

- **Smooth Transitions**:
  - Design scenes so that players naturally move from one to another.
  - Ensure there are no gaps between adjacent scenes if continuity is desired.

- **Changing Scene Properties**:
  - Use different `dn_cycle` and `darkness` settings to create contrast between scenes.
  - For example, moving from a bright outdoor scene to a dark cave.

---

## Troubleshooting

### Common Issues

1. **Camera Not Constrained**:
   - **Problem**: The camera moves beyond the scene boundaries.
   - **Solution**:
     - Ensure the `scenes` layer is correctly named and positioned above tile layers.
     - Verify that the scene objects are properly drawn and encompass the desired area.

2. **Scene Properties Not Applied**:
   - **Problem**: Custom properties like `bg` or `dn_cycle` are not taking effect.
   - **Solution**:
     - Check for typos in property names (they are case-sensitive).
     - Make sure property values are in the correct format.

3. **Areas Outside Scene Are Visible**:
   - **Problem**: Adjacent scenes or map areas are visible when they shouldn't be.
   - **Solution**:
     - Confirm that the `bg` property is set to fill empty spaces.
     - Adjust the scene boundaries to fully cover the intended area.

### Debugging Tips

- **Use the Status Bar**:
  - The `Name` and `Message` properties help verify when the player enters a scene.
- **Test Scene Transitions**:
  - Move between scenes in-game to observe camera behavior.
- **Check Layer Order**:
  - The order of layers in Tiled can affect how scenes are recognized.

---

## Conclusion

By effectively utilizing scenes in Looperlands, map-makers can control the player's view, enhance immersion, and optimize map performance. Remember to:

- **Define clear scene boundaries** using the `scenes` layer.
- **Configure custom properties** to tailor each scene's behavior and appearance.
- **Test your scenes** thoroughly to ensure they function as intended.

With these tools and techniques, you can create engaging environments that enrich the player's experience in Looperlands.

---

## Additional Resources

- **Looperlands Map-Making Community**: Join fellow map-makers to share tips and ask questions.
- **Tiled Map Editor Documentation**: [Tiled Official Site](https://www.mapeditor.org/)
- **Looperlands Game Documentation**: Refer to other sections for more information on quests, dialogues, and entities.

*Happy map-making!*

---

**Note**: This documentation is intended for use with the Looperlands game and is specific to its scene and camera control implementation.