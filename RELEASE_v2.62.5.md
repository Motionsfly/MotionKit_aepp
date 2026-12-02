# MotionKit v2.62.5

- **Fix:** After Effects: the red bar "MotionKit scripts could not load in After Effects" that appeared from time to time (mostly AE 2025 / 2026 with other panels installed) is fixed - MotionKit now writes and reads its own data safely, even when another extension changes the shared script engine
- **Fix:** The panel can read every answer from After Effects, Premiere Pro and Photoshop again, so tools no longer fail silently after another panel was opened
- **Improved:** New Windows installer (MotionKit-Setup-2.62.5.exe): no admin needed, checks that the Adobe apps are closed, keeps the old version until the new one is fully installed, clears the old panel cache, uninstall from Windows Settings > Apps
- **Improved:** New Mac installer: asks before installing, checks the Adobe apps are closed, safe replace, removes the download quarantine from the panel files and clears the old panel cache
- **New:** After Effects: Editor Mode > Viral > Pixel - pixel reveal on the selected layers (Scan Glow, Block Noise, Scan Edges), In / Out, at the layer start or the playhead, stagger for many layers (2.60)
- **New:** After Effects: Quick tab > Text Box rebuilt - 5 one-click styles (Box, Outline, Square, Underline, Bubble), the box follows the layer, every value stays live on the box layer (2.62.1)
- **New:** Photoshop: Design tab - palette generator (7 harmonies), curated palettes, recent colours, gradient fill layers, type styles, the real font list, canvas presets, layout grid guides, quick styles and sized shapes (2.60)
- **New:** Photoshop: Elements > premade social media templates - posts, stories, carousels with Export slides, link in bio, YouTube thumbnails and end screens, highlight covers, Pinterest pins, banners - all editable layers (2.61)
- **New:** Photoshop: 3D Depth - extrude the selected layer(s); one clean tab layout (Layers, Create, Color, Adjust, Effects, Select ...) (2.61)
- **Improved:** Photoshop <-> After Effects: layer styles come across as editable Layer Styles with the same settings (2.61)
- **Fix:** Photoshop: document names with / \ : * ? " < > | work; guides exact on any resolution; template fonts that are missing fall back to a close font (2.61)
- **Fix:** Premiere Pro: Snapshot works again (waits for the exported frame) + choose your own Snapshot folder in Settings (2.62.3)

**Update:** download the new zip from your [Gumroad library](https://app.gumroad.com/library) and run the installer for your system:
- **Windows:** `Windows/MotionKit-Setup-2.62.5.exe`
- **Mac:** `Mac/MotionKit Installer.app` (right-click > Open)

Restart After Effects, Premiere Pro and Photoshop after updating. License, settings and presets stay.
