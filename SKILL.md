---
name: growtopia-gfx
description: >
  Creates cinematic Growtopia GFX banners, posters, and profile avatars using Hybrid Pixel-to-2.5D compositing.
  Combines authentic Growtopia world/building layouts (via growflation-world-architect MCP), modular character
  rigs, multi-plane parallax depth, atmospheric haze gradients, Color Dodge pixel rim lighting, Multiply
  clipping shadows, thematic VFX (split-water, god rays, motion blur, light leaks), and integrated typography.
  Use when the user asks for a Growtopia banner, poster, thumbnail, or profile picture (PFP/avatar).
---

# Growtopia Cinematic GFX (Banner, Poster & Profile)

## 1. Core Visual Philosophy: Hybrid Pixel-to-2.5D
* **100% Authentic Growtopia Sprites (Zero AI Redraws):** NEVER use AI image generation to draw Growtopia characters, items, or blocks. Source character/item sprites strictly from authentic game assets (`assets/`, `source-code/`, or SetPlanner) and world/building layouts from `growflation-world-architect` MCP rendered via `https://planner.growflation.my.id/world`.
* **Pixel-Crisp Sprites:** Characters, items, and world blocks MUST retain crisp nearest-neighbor pixel edges—never vectorize, smooth, or AI-smudge the pixel grid.
* **Cinematic Lighting & Depth:** Apply soft airbrushed shadows, directional rim lights, atmospheric haze, Depth of Field (DoF) blur, and post-processing *around and over* the crisp pixel layers.
* **Eye-Friendly Balance (Anti-Sakit-Mata):** Keep bloom/glow controlled, avoid clipping pure `#FFFFFF` across large areas, and separate the subject from the background using **atmospheric haze + DoF blur** rather than cranking global saturation or contrast.
* **Dual Deliverable (`.png` + `.psd`):** Always produce both a final composited `.png` and a layered `.psd` so every shading, haze, and rim-light layer remains editable.

---

## 2. Production Pipeline

### Step 1: Environment & Building Layout (`growflation-world-architect` MCP)
* Use `growflation-world-architect` MCP to search the Growtopia catalog and generate world/building structures (houses, trees, docks, terrain, props) matching the requested theme.
* Load/render the generated world layout (JSON/`.DAT`) via `https://planner.growflation.my.id/world` to export crisp building/world visual layers.
* Separate the environment into **depth planes** (far background, mid-back, midground, foreground) before compositing.

### Step 2: Modular Character Assembly
Assemble characters as **separate body/equipment layers** (bottom-to-top order, modeled after standard Growtopia GFX rigs):
1. `wings` / back item
2. `back_hand`
3. `shoes`
4. `torso` & `pants` (plus belt/detail layers)
5. `head_group`: `sclera` $\rightarrow$ `pupils` $\rightarrow$ `face_base` $\rightarrow$ `mouth` $\rightarrow$ `glasses` $\rightarrow$ `hair` $\rightarrow$ `hat`
6. `shirt` / shoulder armor
7. `held_item` (weapon/tool) & `front_hand` / `front_shoulder`

> Splitting parts allows posing (tilting head, holding items in front of face) and painting **Ambient Occlusion (AO)** between overlapping parts (e.g., shadow under hat brim, under glasses, under hair, under chin).

---

## 3. 2.5D Environment Compositing Rules (PSD Blueprint)
Work in **16-bit color** when compositing gradients/glows to prevent color banding. Standard canvas sizes:
* **Banner / Poster:** `2560 × 1440` (16:9) or `1920 × 1080`
* **Profile Avatar (PFP):** `1080 × 1080` or `1500 × 1500` (1:1)

### A. Multi-Plane Parallax & Atmospheric Haze (`OverlayGradient`)
Insert soft sky/ambient gradient haze layers *between* each depth plane, decreasing opacity from back to front:
* **Plane 0 (Sky & Far Hills):** Base Sky/BG $\rightarrow$ Haze `85%` $\rightarrow$ Far Hills $\rightarrow$ Haze `34%`
* **Plane 1 (Mid-Back Structures):** Distant buildings/trees $\rightarrow$ Haze `30%`
* **Plane 2 (Midground Hero Area):** Main buildings/trees/ground $\rightarrow$ Haze `20%` $\rightarrow$ Haze `10%`
* **Plane 3 (Foreground Framing):** Foreground trees/rocks/water with **Gaussian/Lens Blur (DoF)** + diagonal dark framing shadows

### B. Automatic Pixel Rim Light (`InnerShadow` Trick)
To give blocky buildings, trees, and props instant sky/key rim lighting without manual edge painting:
* Apply an inner-edge highlight (`InnerShadow` style) set to:
  * **Blend Mode:** `Color Dodge` (or `Linear Dodge`)
  * **Opacity:** `80%–100%`
  * **Color:** Soft ambient/sky tint (e.g. `RGB(89, 121, 154)` for daylight, or theme-matched cyan/warm gold)
  * **Size:** `1–2 px` | **Distance:** `3–7 px`

### C. Clipped Shadows (`[CLIP] Shadow`)
* Add clipped shadow layers on top of terrain, buildings, and character parts using **`Multiply` at `40%–55%` opacity**.
* Add subtle diagonal `Multiply (40%)` vignette/framing shadows in bottom corners to guide eye focus toward the center/subject.

### D. Final Unifying Light (`Light Leeks`)
* Topmost lighting layer: soft **Light Leak / Sun Flare / Rainbow Arc** using **`Linear Dodge (Add)`** or **`Screen`** at controlled opacity (`30%–100%` depending on source intensity) to unify all planes.

---

## 4. Format-Specific Playbooks

### Playbook A: Profile Avatar (`PROFILE` Style)
* **Framing:** Tight bust/head close-up with a subtle **Dutch angle (5°–15° tilt)** for dynamic energy.
* **Background:** Softly blurred themed world/sky with subtle **radial/diagonal motion blur** streaks; keep background brightness/contrast lower than the character.
* **Character Shading:**
  * Soft AO shadows under hat/glasses/hair/chin.
  * Diagonal white **specular gloss** on glasses/visor/metallic items.
  * Subtle **rim light** around hair & shoulders matching the sky/light source, plus soft **bounce light** from any glowing held item onto hands/chest.
* **GrowID Typography:** Place GrowID cleanly (bottom-center or top-arc) with high-contrast readable font, subtle dark drop shadow/outline, and never let it cover the character's face.
* **Post-Processing:** Light bloom/halation, subtle film grain (2–4%), and optional tiny chromatic aberration only at outer edges.

### Playbook B: World Banner / Poster
* **Lighting:** Define **1 Key Light** (sun, moon, lantern) + **1–2 Rim/Bounce Lights** (complementary color from weapon/portal/water).
* **Thematic VFX:**
  * *Underwater / Beach:* **Split-Water** line across character/props; tint submerged parts teal/cyan, lower contrast slightly, add caustics and bottom deep-water vignette.
  * *Action / Sci-Fi:* Dual-tone rim light (e.g., Cyan + Magenta), glowing weapon core (white core + colored outer bloom), sparks/debris.
  * *Moody / Cave:* Volumetric god rays from top corner + warm localized lantern point light (`Screen`/`Add`).
* **Typography Sandwich:** For large poster titles, layer the title **behind the character's head/top layer** (`Background -> Title -> Character`) for 3D depth, or place subtext in the darkest corner for clean readability.
