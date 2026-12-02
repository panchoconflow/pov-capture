# POV Capture

Record Minecraft gameplay and import the take into Blender as an editable scene. The Fabric mod records the take, and the Blender add-on imports it.

## Downloads

- [minecraft-pov-capture-1.22.11+26.3.jar](https://raw.githubusercontent.com/panchoconflow/pov-capture/refs/heads/main/downloads/beta-1/minecraft-pov-capture-1.22.11%2B26.3.jar) — Minecraft Java 26.3, Fabric Loader 0.20.1 or newer, Java 25.
- [Minecraft-POV-Blender-5.2-v1.11.14.zip](https://raw.githubusercontent.com/panchoconflow/pov-capture/refs/heads/main/downloads/beta-1/Minecraft-POV-Blender-5.2-v1.11.14.zip) — Blender 5.2 add-on. Install the ZIP directly.

## What you can import

- Animated camera, field of view, terrain and recorded block changes.
- Supported entities, a 3D first-person hand and held items, and supported weather, particles and gameplay effects.
- HUD and other transparent overlays, plus an optional synchronized game reference with an opacity slider in Blender.
- Recorded one-shot sounds in the Sequencer and timeline markers.

## Quick start

1. Add the JAR to your Minecraft Fabric profile. Open **POV Capture** with **F7**. For a first test, pick **Automatic Region** and record a short take with **K**.
2. In Blender, use **Edit → Preferences → Add-ons → Install from Disk** to install the ZIP. In the 3D viewport, press **N** and open **Minecraft POV**.
3. Use **Import Take** and select the take’s `camera.csv` inside your Minecraft profile’s `pov-captures` folder.
4. For larger scenes, **Mineways Background + Changes** uses the separately installed Mineways executable. Set its path under **Advanced** if needed.

This is a public beta tested on Windows. Supported geometry varies by item and effect, and long captures can use substantial disk space. Report problems in [Issues](https://github.com/panchoconflow/pov-capture/issues) with your version pair and capture mode.

Development used generative AI assistance, including code and release documentation. This is an independent project. It is not affiliated with Mojang, Microsoft or the Blender Foundation.