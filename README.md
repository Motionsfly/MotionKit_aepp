# MotionKit by Motionsfly

All-in-one panel for **After Effects**, **Premiere Pro** and **Photoshop** (Windows + macOS).

## Latest version: v2.62.8 (6 Dec 2026)

**New in v2.62.8**
- **New:** License: move your license to any computer yourself - one license works on 2 computers at the same time; Settings > License > Remove license from this computer (needs internet) frees that seat right away, then activate the key on the new computer. No email needed
- **Improved:** License: computers that were activated with an older version are put on record automatically the next time MotionKit starts - nothing to do

**v2.62.7**
- **Fix:** License: after Settings > License > Remove license from this computer, the same key can be activated again on that computer or on your other computer - switch between your 2 computers as often as you like (before, the second switch said the key was already active on 2 computers)
- **Fix:** License: MotionKit no longer asks for the license key again after a while - this happened when Windows / macOS answered slowly at start-up or when the computer was renamed
- **Improved:** Clear license messages: moving to a brand-new computer? Email your key and we free a seat for you

**v2.62.6**
- **New:** Captions > Style: 53 new caption styles right after the Static styles, with tabs - Trending (30), Real Estate (12), Talking Head (32), Documentary (10). Gradient colours, 3D depth, glowing keywords, a big keyword on its own line, serif and script accents - in After Effects and Premiere Pro
- **New:** Captions > Generate > Edit & Subtitles > Highlight words: click any word to highlight it before you create the captions; Auto lets the style pick, None removes the highlight from a line - works with every style
- **New:** Caption styles can now use gradient fills (After Effects: Gradient Ramp), 3D extrude (stacked Drop Shadows), a slight tilt, and keyword lines with their own font, size, glow and entrance
- **Improved:** 5 new caption fonts: Poppins Light, Medium, Medium Italic, ExtraBold Italic and Russo One (restart After Effects once after updating)

**v2.62.5**
- **Fix:** After Effects: the red bar "MotionKit scripts could not load in After Effects" that appeared from time to time (mostly AE 2025 / 2026 with other panels installed) is fixed - MotionKit now writes and reads its own data safely, even when another extension changes the shared script engine
- **Fix:** The panel can read every answer from After Effects, Premiere Pro and Photoshop again, so tools no longer fail silently after another panel was opened
- **Improved:** New Windows installer (MotionKit-Setup-2.62.8.exe): no admin needed, checks that the Adobe apps are closed, keeps the old version until the new one is fully installed, clears the old panel cache, uninstall from Windows Settings > Apps
- **Improved:** New Mac installer: asks before installing, checks the Adobe apps are closed, safe replace, removes the download quarantine from the panel files and clears the old panel cache
- **New:** After Effects: Editor Mode > Viral > Pixel - pixel reveal on the selected layers (Scan Glow, Block Noise, Scan Edges), In / Out, at the layer start or the playhead, stagger for many layers (2.60)
- **New:** After Effects: Quick tab > Text Box rebuilt - 5 one-click styles (Box, Outline, Square, Underline, Bubble), the box follows the layer, every value stays live on the box layer (2.62.1)
- **New:** Photoshop: Design tab - palette generator (7 harmonies), curated palettes, recent colours, gradient fill layers, type styles, the real font list, canvas presets, layout grid guides, quick styles and sized shapes (2.60)
- **New:** Photoshop: Elements > premade social media templates - posts, stories, carousels with Export slides, link in bio, YouTube thumbnails and end screens, highlight covers, Pinterest pins, banners - all editable layers (2.61)
- **New:** Photoshop: 3D Depth - extrude the selected layer(s); one clean tab layout (Layers, Create, Color, Adjust, Effects, Select ...) (2.61)
- **Improved:** Photoshop <-> After Effects: layer styles come across as editable Layer Styles with the same settings (2.61)
- **Fix:** Photoshop: document names with / \ : * ? " < > | work; guides exact on any resolution; template fonts that are missing fall back to a close font (2.61)
- **Fix:** Premiere Pro: Snapshot works again (waits for the exported frame) + choose your own Snapshot folder in Settings (2.62.3)

**v2.59.2**
- **New:** After Effects: one Photoshop button in the Quick tab (next to Snapshot, Import, Export) - the comp at the playhead goes to Photoshop as editable layers: text = editable text, solids and simple shapes = editable shape layers, images = Smart Objects, drop shadow / glow / stroke / colour overlay = editable layer styles
- **New:** Photoshop: Send to After Effects button (Layers tab) - the document comes into After Effects as an editable comp
- **New:** Photoshop: Color Studio - solid or gradient Color Overlay, gradient / solid Stroke, fill layers, 18 colours, 16 gradients, blend mode, opacity, angle, scale, reverse - on every selected layer
- **New:** Photoshop: Image Download - paste links from Google Images, Instagram, Pinterest, X, Reddit, Unsplash, Pexels or any website; images only, straight into Photoshop
- **New:** Elements: new Automation tab - 49 animations (workflow nodes, IF branches, checklists, CI/CD, gears, toasts, email, schedule, API, data sync, switch, counters, bots, conveyor)
- **New:** Theme: Cursor effects - 14 animations that follow the mouse in the panel (glow, ring, sparkles, comet, ribbon, bubbles, embers, snow, confetti, pixels, hearts, ripples, orbit, electric) with On / Off, amount, size and colour
- **New:** Guides: "My profile" - Reels, TikTok, Shorts, Stories, YouTube and Pinterest guides show the Motionsfly profile (avatar, name, verified badge, likes, comments, caption, audio)
- **Improved:** Captions upgraded to CaptionKit 2.3: every language gets a font that has its letters, right-to-left languages, better offline Whisper on Mac, shared API key vault
- **Fix:** Comp Saver / Library (AE + Premiere): the category row no longer lists every sub-folder - only folders with saved items, the rest in a Folders menu
- **Improved:** Photoshop: the Download section is images only (no video / audio)

**New in v2.58.1**
- **New:** Photoshop: Import button - images, PSD, AI / PDF / SVG, RAW and video come in as layers (or Open as new documents)
- **New:** Photoshop: Paste Image - copy any image in the browser (right-click > Copy image) or a screenshot and paste it straight into Photoshop; Paste New makes a document from the clipboard
- **New:** Photoshop: choose your own export folder (Save Copy, To Folder, Layers PNG, Social sizes)
- **New:** Quick Tools > Layer: Text Plate replaces Text Box - box, pill, outline, underline or marker that follows the text, with grow-in animation
- **Fix:** After Effects: To Photoshop / From Photoshop buttons work (they showed "Tool not loaded")
- **Fix:** Photoshop: Send to AE / Get from AE really send the document now
- **Fix:** Photoshop: new direct connection - no more "MK_NOT_LOADED"; if scripts can't load, a banner shows the reason
- **Fix:** Photoshop: Select Subject, Remove BG and Stamp work when a hidden layer, group or text layer is selected; clear message instead of "General Photoshop error"
- **Improved:** Removed the 2.57 tools Click Pointer, Dot Burst, Dot Wipe and Smart Reveal
- **Improved:** Photoshop CC 2017 (18.0) and newer can open the panel

**v2.57** - Photoshop got its own MotionKit page; Captions "Host script error" fixed; offline Whisper built in on Mac

**New in v2.54 - Captions tab rebuilt (CaptionKit 2.2 inside MotionKit)**
- **121 caption styles** with live previews, Word / Phrase / Sentence / Smart caption modes, 80+ languages, Hinglish + translation, emoji, swear censor
- **Customize any style** (right-click): fonts, colours, size, drag position in the preview, glow, drop shadow, animation - preview on your own frame
- **Whisper (offline)**: free captions on your computer, no key, nothing uploaded
- **Text to Speech**: Google Gemini voices + ElevenLabs with several keys, credits per key, auto-switch
- **Settings > API Keys > Captions & Text to Speech**: all caption / voice keys and options in one place
- Works in **After Effects** (editable text layers) and **Premiere Pro** (Caption track or Video track)

**v2.53**
- **3D Toolkit** (Editor Mode, After Effects): one-click camera rig, 24 camera moves, Target, 16 camera shakes, Layout, Depth of Field, Depth Fade - live 3D preview you control with the mouse
- **Parallax**, **Putty** (Viral tab), **3D Maps** (search, tilt, Tour camera, pins), 33 new **Grid Reveal** presets, light leaks without "Scan again"

**Also new since v2.42**
- **v2.52** - Text Behind (BETA): text behind the people in any video or image (AE + Premiere); TypePlay flicker + 3D presets, 8 reveal directions
- **v2.51** - 14 new BG Generator looks, Map preview zoom / pan, Mask Splitter cut-outs, Premiere popups + rebuilt Graph, better Auto Duck
- **v2.50** - Map tab, TypePlay, BG Generator, 24 light leak videos, Premiere Project tools, Photoshop version
- **v2.48** - Grid Reveal studio, Mask Splitter, client review links
- **v2.46** - MotionKit Connect (phone preview + remote), theme presets
- **v2.45** - Mockups as precomps with 2D / 3D switch
- **v2.44** - Tracker (track & attach, stabilize), Graph presets
- **v2.43** - Grid Focus, Split Screen mouse control, Align shortcuts, FX slots

Full list: [CHANGELOG.md](CHANGELOG.md)

## How to update (existing buyers)
1. Open your **Gumroad library**: https://app.gumroad.com/library
2. Download the new **MotionKit** zip and unzip it
3. Close After Effects / Premiere Pro / Photoshop and run the installer again (Windows: `MotionKit-Setup-2.62.8.exe`, Mac: right click `MotionKit Installer.app` > Open)
4. Your settings, presets, license and your own light leaks stay

## Get MotionKit
https://officialmotionsfly.gumroad.com/l/motionkit-toolkit

## Support
business.motionsfly@gmail.com  ·  Instagram [@off.motionsfly](https://instagram.com/off.motionsfly)

---
*This repository is also the update feed of the plugin: MotionKit reads `update.json` from here. Keep it public. The plugin files themselves are only on Gumroad.*
