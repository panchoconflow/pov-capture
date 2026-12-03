# POV Capture

Record Minecraft gameplay and import the take into Blender with an animated camera, terrain, supported 3D entities, a 3D first-person hand, and transparent overlays.

## Downloads

- [minecraft-pov-capture-1.22.18+26.3.jar](https://raw.githubusercontent.com/panchoconflow/pov-capture/refs/heads/main/downloads/minecraft-pov-capture-1.22.18%2B26.3.jar) — Minecraft Java 26.3, Fabric Loader 0.20.1 or newer, Java 25.
- [Minecraft-POV-Blender-5.2-v1.11.14.zip](https://raw.githubusercontent.com/panchoconflow/pov-capture/refs/heads/main/downloads/beta-1/Minecraft-POV-Blender-5.2-v1.11.14.zip) — Blender 5.2 add-on. Install the ZIP directly.

[Public Beta 1](https://github.com/panchoconflow/pov-capture/releases/tag/v0.1.0-beta.1)

## Features

- **Dynamic Minecraft lighting.** When world time is recorded, Blender uses the captured sky and block lighting to reproduce how the terrain brightens and darkens throughout the take, from gradual sunsets to instant time changes made with commands.

> [!IMPORTANT]
> **High import impact — World Time.** Capturing changes in time enables dynamic lighting in Blender. Calculating it can substantially increase import time and, on large or memory-heavy scenes, may cause Blender to freeze or crash. Turn off **Calculate lighting on import** to import the scene first and calculate terrain lighting later. A smaller background can also help.

- Record camera motion, field of view, terrain changes, supported entities, their worn armor, and world time.
- Capture animated arrows, spectral arrows, tridents, boats, and minecarts as 3D models. Chest lids are captured in Automatic Region and POV Only mode when 3D Entities is enabled.
- Capture the visible rain, snow, and lightning mesh from Minecraft. Compatible 3D particles include block and item sprites.
- In **Capture Layers**, click **Particles**, **Ground Items**, **Item Pickup**, **Experience Orbs**, **Block Outline**, **Block Breaking** **Contact Shadows**, or **First-person Hand** to cycle between **Off**, **3D** and **2D**. Compatible geometry appears in Blender and respects scene depth. With **3D** selected for particles, groups that use special renderers still appear in the transparent overlay.
- New capture configurations default to **3D** for these layers. Use **All 2D** or **All 3D** to switch the layers supporting both formats. The Blender materials use the captured Minecraft lighting for particles and item geometry, while 3D block-breaking textures darken the underlying surface.
- Dropped and picked-up items combine the captured lightmap with Minecraft's two directional lights. The outline uses a screen-space width, and the Outliner groups imported 3D effects by purpose.
- The **Nether Portal Effect** records the purple screen overlay and the changing view distortion. The Blender add-on applies the distortion to the 3D render before adding the transparent capture. The HUD, fire, inventory, and pause menu use the screen overlay.
- Move and edit the captured 3D first-person hand and held items in Blender. Some materials and items use the transparent image as a fallback. The hand is drawn above the terrain in the camera view.
- Enable **Minecraft Reference** to record a synchronized game view. Adjust its opacity in Blender under **Performance → Reference Opacity**.
- Choose what to record in **Capture Layers**. Chat, vignette and underwater fog are enabled by default. Underwater Fog records the color and range of Minecraft's fog while the camera is submerged. Blender applies it by distance to the 3D scene when Fog is enabled in Minecraft Look. For on-screen layers, enabling capture lets the mod record what Minecraft draws. If chat visibility is set to Hidden or vignette is disabled in Minecraft's own settings, those overlays will be absent from the capture. Each layer's tooltip states whether it produces 3D scene data or a transparent PNG sequence for compositing. The crosshair has its own PNG sequence.
- Terrain captures include the motion of falling blocks such as sand, gravel, and anvils, with a handoff to the placed block when it lands.
- Capture one-shot game sounds as editable Blender Sequencer clips with their recorded timing, pitch, and volume. Repeated sounds reuse the same source file. Music and looping ambience are outside the current audio capture.
- Add timeline markers while recording with `/pov mark <label>`. The markers appear on the same frames in Blender.
- Record in the Overworld, Nether, or End. The Nether and End use their own lighting and captured fog. End takes also save the resource pack's sky texture. Recording resumes automatically after loading the new dimension and saves each dimension as a separate part of the same capture.
- Capture at a target of **10-250 FPS**, with **60 FPS** as the default, and set a duration between **1 and 600 seconds** or leave it blank for **Unlimited** recording until you stop. Actual capture speed depends on the render rate and system performance.

## Requirements

- Minecraft Java Edition **26.3** with **Fabric**.
- **Blender 5.2** and the companion **Minecraft POV Blender add-on**. The initial beta pairs mod **1.22.11** with add-on **1.11.14**. This pair was tested on Windows.
- **Mineways** for generating the terrain background in the default hybrid mode. Install it separately and point the add-on to its executable under **Advanced** if it is not detected.

## Record a take

1. Open the mod menu with **F7**. The language button switches between English, Spanish, and Portuguese. Hover over a setting to see what it does.
2. Pick a terrain mode under **Map and Duration**. **Mineways Background + Changes** is the default. It uses a Mineways background and records block changes within a configurable radius of the player. The add-on uses the recorded water textures for both the background and the changed blocks. **Automatic Region** records a fixed area around the starting position. **POV Only** records the camera and the selected layers without exporting terrain.
3. Adjust the **FPS** slider and the duration, then choose the layers you want to record. Click **Save and Record** or start recording with **K**.
4. Press **K** again to stop. You can rebind the menu and recording shortcuts under **Options → Controls → Key Binds → POV Capture**. A dedicated **Stop Recording** shortcut is also available.
5. Wait for Minecraft to finish saving. Takes are saved in the profile's `pov-captures` folder. Unchanged crosshair frames share disk storage where the filesystem supports hard links. Minecraft ends the recording when free space falls below 128 MiB.

## Import into Blender

1. In Blender, open **Edit → Preferences → Add-ons → Install from Disk** and install the add-on ZIP.
2. Open the **Minecraft POV** tab in the 3D Viewport sidebar (**N**).
3. Set **Minecraft Profile** to the folder containing 'pov-captures'.
4. Click **Import Take** to open the file picker inside the latest take. Select `camera.csv` and confirm. Use **Captures** to pick an older take and **Check** to inspect the selected take's files and Mineways requirements. **Open in a New Blender Window** imports into a fresh project and keeps your current edits open.
5. **Calculate Lighting on Import** is enabled by default. Turn it off to defer the terrain lighting pass, then use **Calculate Terrain Lighting** before rendering. For local terrain changes that qualify, the importer recalculates block light around the changed cells and reuses the light outside that area.
6. To blend block shading at the corners, enable **Minecraft Look / Smooth Lighting**, then apply the look or calculate terrain lighting. Smooth Lighting is disabled by default.
7. In **Import**, choose terrain, 3D entities, **3D Weather and Gameplay Effects**, compositor passes, crosshair, audio, and markers. **Set Frame Range on Import** limits playback and rendering to the chosen range while retaining the take's original frame numbers and animation data. Keep the take folder accessible while scrubbing or rendering 3D effects.
8. For lighter viewport playback, set **Overlay Proxy Scale** under **Performance** and click the image button. Scales below 100% use FFmpeg to build camera backgrounds. The compositor renders with the full-resolution sequences.

## Move or recover a take

- Use **ZIP** in the Minecraft POV panel to package a take with its captured assets. For hybrid takes, import the take with automatic Mineways export first so the package can include the cached background OBJ and materials. Unzip the result on the destination machine and import its `camera.csv`.
- Use **Captures** to select each part of a cross-dimension recording. Import each part into its own project and package it separately if needed. Loading screens between dimensions are omitted.
- If Minecraft exited during capture, browse to the take and enable **Import Available Frames**. Disable **Terrain** if the region files are missing, or **Compositor** if the overlay files are missing. Recovery depends on the files Minecraft had finished writing.

For a second camera angle, use the imported terrain and entities. The transparent overlays are aligned to the original recorded camera. Long takes at high frame rates can produce many PNG files and take longer to save and import.

## Downloads, support and credits

Report problems in [GitHub Issues](https://github.com/panchoconflow/pov-capture/issues). Include the mod and add-on versions, the capture mode and relevant error messages.

Development used generative AI assistance, including code and documentation. POV Capture is an independent project and is not affiliated with Mojang, Microsoft or the Blender Foundation.
