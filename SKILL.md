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
* **100% Authentic Local Growtopia Assets (Zero AI Redraws, Zero Manual Flags, Zero Generic Fonts, Zero Low-Res Web Screenshots):**
  * NEVER use AI image generation to draw Growtopia characters, items, or blocks.
  * NEVER draw manual flag rectangles or use generic system fonts (`Arial`/`Segoe UI`) for GrowID—always load the **official Growtopia font** (`C:\Users\OWNER\growclass-website\setplanner\public\ui\font.ttf`) and **official Growtopia flag sprites** (`C:\Users\OWNER\growclass-website\public\ui\flags\`).
  * **Local Modular Character Atlases First:** Always extract modular body & clothing parts directly from local Growtopia atlases at `C:\Users\OWNER\growclass-website\public\atlas\` (`player_body_only.png`, `player_arm*.png`, `player_eyes*.png`, `player_face*.png`, `player_chestitem*.png`, `player_cosmetics*.png`, `player_back*.png`) and `C:\Users\OWNER\growclass-website\public\items.json` / `public\sprites\i\`, rather than cropping low-res website screenshots.
  * **Multi-Plane Environment Cutouts:** Build each depth plane's buildings/trees/terraces separately (never one lazy single-pass world dump) via `growflation-world-architect` MCP + `https://planner.growflation.my.id/world` and authentic Growtopia Weather assets (`C:\Users\OWNER\growclass-website\setplanner\public\weather\`).
* **Pixel-Crisp Sprites:** Characters, items, and world blocks MUST retain crisp nearest-neighbor pixel edges—never vectorize, smooth, or AI-smudge the pixel grid.
* **Cinematic Lighting & Depth:** Apply soft airbrushed shadows, directional rim lights, atmospheric haze, Depth of Field (DoF) blur, and post-processing *around and over* the crisp pixel layers.
* **Eye-Friendly Balance (Anti-Sakit-Mata):** Keep bloom/glow controlled, avoid clipping pure `#FFFFFF` across large areas, and separate the subject from the background using **atmospheric haze + DoF blur** rather than cranking global saturation or contrast.
* **Dual Deliverable (`.png` + `.psd`):** Always produce both a final composited `.png` and a layered `.psd` so every shading, haze, and rim-light layer remains editable.

---

## 2. Production Pipeline

### Step 1: Modular 2.5D Environment Assembly (NOT One Flat World Screenshot!)
> [!IMPORTANT]
> **Never use a single flat world screenshot as a lazy blurred backdrop.** Pro Growtopia GFX environments feel alive because they are built from **separate transparent cutout props** (individual trees, individual houses, separate dirt/grass terrace strips, distant hills) stacked across **5–6 depth planes** with **increasing scale** (small in far-back → medium in mid → huge in foreground) and **atmospheric haze sandwiched between every plane**:
* **Authentic Growtopia Weather Background (Never Generic Gradients):** Always use an **authentic Growtopia Weather Machine background** matching the theme (e.g., `sunny`, `spring`, `rainy_city`, `night`, `snowy_night`, `sunset`, `spooky`, `undersea`, `warp`, `arid`, `steampunk`, etc., complete with authentic Growtopia sky, clouds, hills, sun/moon, or skyline). Even if custom grading or a custom sky tweak is needed, it must strictly harmonize with authentic Growtopia weather assets and palettes—never invent random generic gradient backdrops.
* **Individual Cutout Props (`10×10` to `50×50` per structure):** Build/export each prop separately (e.g., `mainhouse`, `house2`, `house3`, `Treebig`, `trees`, `Dirtgrass`, `rockyhills`) using `growflation-world-architect` + `https://planner.growflation.my.id/world` (or existing transparent cutouts like `Pohon2.png` / `rumah_1.png`), with matching **background wallpapers (`bg`)**, **Block Glue (`glued: true`)**, and **NO checkerboard foliage/terrain grids**.
* **Multi-Tiered Terrain Terraces:** Stack 2–3 separate ground layers at increasing scales (`rockyhills` in back → `Dirtgrass` in midground → `Dirtgrass copy` huge in foreground) so the ground has real 2.5D perspective depth.
* **Depth Scale + Progressive Haze Sandwich:** Place smaller houses/trees in the back behind `30%` haze, medium hero houses/trees in midground behind `20%` → `10%` haze, huge crisp hero trees/ground in near-foreground (`0%` haze), and **darkened Gaussian-blurred framing trees** anchored at the **bottom-left & bottom-right corners** (never floating in the sky).
* **Per-Prop Volume Lighting:** On EVERY building/tree cutout, apply:
  1. `InnerShadow` rim highlight (`Color Dodge`, sky tint `RGB(89, 121, 154)`, `size: 1–2px`, `distance: 3–7px`, `angle: 20°–50°`).
  2. Clipped `[CLIP] Shadow` (`Multiply 40%–55%`) on the shaded/bottom side of every prop and dirt terrace.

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

### Playbook A: Profile Avatar (`PROFILE` Style — Verified Layer-by-Layer Workflow)
Every pro Growtopia 1:1 Profile Avatar follows this exact bottom-to-top layer architecture:

1. **Layer 1 — Cohesive Zoomed-In World Scene (Background):**
   * Build a clean, natural, asymmetric Growtopia scene (e.g., 1 hero tree on left + rolling hills/sky + fence/house on right, or multi-plane cutouts like the PSD blueprint)—**never** mirror-cloned identical trees on a flat line, and **always** verify block orientation in the planner before rendering.
   * Color-grade the background to harmonize with the character's palette, and apply gentle **DoF / motion blur** + soft atmospheric sky haze so the background stays airy and lets the character pop.
2. **Layer 2 — Ground Ledge (Midground Base):**
   * Place a clean, tilted or horizontal **ground/cliff ledge** at the bottom of the frame (`Grass + Dirt + Flowers/Rocks`) that the character actually stands/sits on, anchoring them in the world.
3. **Layer 3 — Modular Rigged Character (75%–90% Frame, Dutch Tilt 5°–12°):**
   * **NEVER chop holes into a single flat PNG with `clearRect`!** Assemble the character from **clean separate layers** (`back_arm` → `torso/skirt/shoes` → `front_arm` → `head` → `eyes/mouth` → `glasses` → `hair/hood` → `held_item`) so limbs can bend naturally at the shoulder/elbow (waving, touching glasses, holding item) with **zero detached square shoulder corners**.
   * **Per-Part Inter-Layer AO Shadows:** Paint soft dark Ambient Occlusion shadows *between* overlapping parts: hair/hood casting shadow onto forehead & eyes, glasses casting shadow onto cheeks, head casting shadow onto neck/chest, and raised front arm/item casting shadow onto torso.
   * **Character Volume & Details:**
     * Soft directional `Multiply (30%–45%)` shading on the shadow side of the body/face for 3D roundness.
     * Soft warm/cool sunlit rim light (`Screen` / `Color Dodge`, soft-edged, never harsh neon-magenta artifacts) on the lit edge.
     * Clean diagonal white **specular gloss** inside glasses lenses + subtle warm cheek blush for cheerful poses.
4. **Layer 4 — Foreground Depth Framing (Bottom/Corner Edges Only):**
   * Add soft **out-of-focus foreground elements** strictly at the corners/bottom edge (blurred leaves/vines ONLY—never accidental tree trunks—or blurred Growtopia clouds / foreground grass ledge / companion pet) to create a clean 3D sandwich.
5. **Layer 5 — Lighting Unifier (`Sunbeams` / `Light Leak` / `Bokeh`):**
   * Soft diagonal sunbeams (`Screen 20%–35%`), subtle dust/pollen motes, and gentle top-corner light leak—always balanced and eye-friendly.
6. **Layer 6 — In-Game GrowID Nameplate (Top-Center Over Hat/Hairline):**
   * Place the GrowID **above the eyes along the top of the hat/hairline** (aligned horizontally or gently tilted with the head), paired with an optional authentic **Growtopia Flag/Badge icon** on the left (e.g., Flag ID).
   * **High-Contrast Color Rule:** Pick a crisp solid nameplate color that contrasts strongly against the hat/hair behind it (e.g., vibrant green `#3be843` or cyan/red on a **white** hat/hood—never white text on a white hood!), with **only a soft drop shadow** (no thick cartoon black outline, no oversized bottom banner).

### Playbook B: World Banner / Poster
* **Lighting:** Define **1 Key Light** (sun, moon, lantern) + **1–2 Rim/Bounce Lights** (complementary color from weapon/portal/water).
* **Thematic VFX:**
  * *Underwater / Beach:* **Split-Water** line across character/props; tint submerged parts teal/cyan, lower contrast slightly, add caustics and bottom deep-water vignette.
  * *Action / Sci-Fi:* Dual-tone rim light (e.g., Cyan + Magenta), glowing weapon core (white core + colored outer bloom), sparks/debris.
  * *Moody / Cave:* Volumetric god rays from top corner + warm localized lantern point light (`Screen`/`Add`).
* **Typography Sandwich:** For large poster titles, layer the title **behind the character's head/top layer** (`Background -> Title -> Character`) for 3D depth, or place subtext in the darkest corner for clean readability.
