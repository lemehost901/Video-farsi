---
name: multi-niche-map-animation
description: 'Create vertical 9:16 multi-style map & diorama animation videos (3D, 2D, 2D Vector, 2.5D, Pixel Art) in Persian or English across multiple niches (Documentary, History, True Crime & Mystery, Comedy, Science & Fun Facts, Survival & Human Stories, or custom topics/scripts). Synced to a user voiceover (.mp3) using a 5-layer physical compositing architecture: clean environment/map plates, atmospheric overlays & labels, tangible physical props, chroma-keyed RGBA chibi peg-doll characters with articulated stick-arms, smooth S-curve camera tracking, auto-fit subtitles (with full Persian/RTL & English support), and sparse one-shot foley SFX—strictly free of neon route lines. Always finishes with a publishing package: title options, YouTube & Instagram descriptions, a 9:16 cover image, and platform-ready tags/hashtags.'
---

# Multi-Niche & Multi-Style Map Animation (All-in-One Skill)

## Summary

Produce vertical (`9:16`, `720x1280`, `30 FPS`) animated map & diorama shorts in **Persian (فارسی)** or **English** across diverse content niches and **5 distinct visual styles**, synced to a user-provided voiceover (`.mp3`) using a strict 5-layer physical compositing architecture—**with zero colored neon route lines**:

1. **Layer 0 (Clean Environment & Map Plates)**: High-detail `900x1600` overscan backgrounds tailored to the chosen **Visual Style** (3D, 2D, 2D Vector, 2.5D, or Pixel Art) in matching day and moonlit-night lighting, plus ground-level dioramas. Strictly empty plates with zero baked-in characters, vehicles, or text.
2. **Layer 1 (Atmospheric Water, Wind & Map Labels)**: Subtle drifting water-crest ripples, translucent wind-gust ribbons, and clean typography labels (supporting both Persian RTL shaping and English serif fonts) with crisp drop shadows.
3. **Layer 2 (Tangible Physical Props & Constructions)**: All narrative action is shown through physical objects rather than abstract lines—sequentially locking iron chain links, timber plank bridges, wooden barrels, cargo crates, bundled reeds, watchtowers, fluttering camp banners, flying parabolic scrolls, evidence markers, lab gear, and alpha-composited translucent flame/ember clusters (`draw_flame_cluster`).
4. **Layer 3 (Articulated Cutout Sprites & Stick-Arm Rigging)**: Chroma-keyed RGBA cutout sprites (characters, vessels, vehicles, props) extracted from `#00FF00` green-screen plates via HSV masking + green-spill suppression (`extract_green_screen_sprite`), styled consistently with the selected visual style, and animated with `spring_pop` scale pop-ins (`0.0 -> 1.16 -> 0.96 -> 1.0`), `parabolic_hop` arcs, `walk_bob` cycles, thin black stick-arms with white-gloved hands holding props (`pointer`, `sword`, `spear`, `jug`, `log`, `scroll`, `torch`, `magnifying_glass`, `flask`), dynamic eyebrows (`neutral`, `angry`, `shocked`), and 8-frame directional motion-blur head-tilt snaps.
5. **Layer 4 (Continuous S-Curve Camera, Auto-Fit Subtitles & Sparse One-Shot Foley)**: Smooth `smootherstep` virtual camera tracking (`900x1600 -> 720x1280`) with optional camera roll and impact shake, lower-third 2–4 word captions (with proper Persian RTL rendering or English styling) that auto-shrink to preserve side margins, and sparse, unique one-shot procedural foley accents mixed gently under foreground narration.

---

## Mandatory Interactive Onboarding (Stage 0)

Before generating ideas, scripts, or assets, confirm the user's preferences across **3 quick selections** (skip any parameter the user has already specified in their prompt):

### 1. Language Selection (انتخاب زبان)
Ask the user to choose the project language (for titles, voiceover script, map labels, and subtitles):
* **فارسی (Persian)**
* **English (انگلیسی)**

### 2. Niche / Content Category Selection (انتخاب حوزه / نیچ)
Present the following options exactly as structured:
> لطفاً حوزه (نیچ) مورد نظر خود را انتخاب کنید:
> ۱. مستند (Documentary)
> ۲. تاریخ (History)
> ۳. جنایی واقعی و معمایی (True Crime & Mystery)
> ۴. کمدی (Comedy)
> ۵. علم و حقایق جالب (Science & Fun Facts)
> ۶. بقا و داستان‌های انسانی (Survival & Human Stories)
>
> **با شماره یا نام حوزه (نیش) پاسخ دهید. همچنین می‌توانید یک حوزه کاملاً متفاوت را دستی تایپ کنید، یا سناریوی دلخواه خودتان را بنویسید.**

### 3. Visual Style Selection (انتخاب سبک بصری)
Ask the user to select one of the **5 visual styles**:
1. **سه‌بعدی (3D Render / Clay-Diorama 3D)** – Rich volumetric 3D lighting, depth-of-field, sculpted relief terrain, and 3D-shaded sprites.
2. **دوبعدی (Classic 2D Illustrated)** – Hand-crafted storybook/editorial 2D illustration with textured brushwork, ink outlines, and warm cel-shading.
3. **وکتوری دوبعدی (2D Flat/Clean Vector)** – Crisp geometric vector shapes, clean gradients, sharp minimal edges, and modern infographic-style map layers.
4. **۲.۵ بعدی (2.5D Layered Cutout / Parallax)** – Multi-plane paper/wood-cutout diorama depth with soft drop shadows between layers and cel-shaded peg-doll sprites.
5. **پیکسلی (Pixel Art / 16-Bit Retro)** – Authentic retro pixel-art aesthetic with crisp pixel grids, dithered terrain shading, and pixelated peg-doll sprites (using nearest-neighbor scaling).

---

## Mandatory 5-Stage Execution Workflow

### Stage 1: Idea Generation vs. Custom Script Routing

Evaluate what the user provided in Stage 0:
* **Case A — User provided a Niche or a General Topic (No full script yet):**
  Generate **10 viral video concepts** (`60–180s` format) tailored to the chosen **Language**, **Niche**, and **Visual Style**. For each of the 10 ideas, provide:
  1. **Title (عنوان جذاب و وایرال)**
  2. **Cold-Open Hook (00:00–00:10 / قلاب شروع)**
  3. **Visual Map & Physical Prop Gag (ایده بصری و تعامل کاراکترها بدون خط نئونی)**
  Wait for the user to pick one of the 10 ideas before moving to Stage 2.

* **Case B — User provided their own Custom Script (سناریوی دلخواه):**
  Skip idea generation completely, adopt the user's custom script directly, and move straight to Stage 2 to structure it into timed beats and a scene-by-scene visual storyboard.

### Stage 2: Deliver the Timed Voiceover Script & Scene-by-Scene Storyboard

Write (in the selected **Language**):
1. A **Timed Voiceover Script** (`00:00–02:15`, ~320–350 words—or adapted from the user's custom script) plus a clean copy-ready version so the user can record or generate their `.mp3`.
2. A **Scene-by-Scene Multi-Layer Storyboard Table** (`10–14 scenes`) specifying for each scene:
   * Timestamp & voiceover beat
   * Layer 0 clean background plate (reusing 3–4 plates with continuous camera pans so geography/environment stays connected)
   * Layer 1 & 2 physical props, constructions, and map/scene labels
   * Layer 3 cutout sprite choreography and stick-arm prop gags
   * Layer 4 S-curve camera trajectory and sparse one-shot foley cue

**Wait for the user's `.mp3` voiceover file** (or explicit approval) before running Stages 3 and 4 so every scene transition, action beat, subtitle, and foley hit syncs to the exact audio timestamps.

### Stage 3: Generate Clean Plates & Isolated `#00FF00` Cutout Sprites

Adapt the `[STYLE_MODIFIER]` in every prompt below based on the user's chosen **Visual Style**:
* **3D**: `"rendered in rich volumetric 3D miniature diorama style with soft global illumination and sculpted textures"`
* **2D**: `"rendered in classic hand-illustrated 2D storybook style with textured brushwork, dark ink outlines, and warm cel-shading"`
* **2D Vector**: `"rendered in crisp modern 2D vector illustration style with clean geometric shapes, smooth gradients, and sharp outlines"`
* **2.5D**: `"rendered in 2.5D multi-layered papercraft and cel-shaded strategy diorama style with subtle layer depth"`
* **Pixel Art**: `"rendered in authentic 16-bit retro pixel art style with crisp pixel clusters, dithered shading, and zero anti-aliasing blur"`

#### A. Clean Map / Top-Down Environment Plate (`aspect_ratio="9:16"`)
```
Vertical 9:16 top-down map/environment plate of [GEOGRAPHIC_REGION_OR_SETTING], [STYLE_MODIFIER]. High-detail terrain, landmarks, and coastlines tailored to a [NICHE] narrative with warm parchment-tan and olive-green terrain (#B59F78), snow-capped peaks (#F4F7FA), and slate-teal waters (#4B7282) [OR NICHE-APPROPRIATE PALETTE]. Strictly an empty environment background plate only: NO characters, NO people, NO animals, NO vehicles, NO text labels, NO UI, NO watermarks.
```

#### B. Clean Night / Moody Lighting Plate (`aspect_ratio="9:16"`)
```
Vertical 9:16 top-down map/environment plate of [GEOGRAPHIC_REGION_OR_SETTING] at night under cool silver-blue moonlight [OR dramatic mystery/noir lighting], [STYLE_MODIFIER]. High-detail shaded terrain, deep navy-teal waters, and atmospheric shadows. Strictly an empty environment background plate only: NO characters, NO people, NO animals, NO vehicles, NO text labels, NO UI, NO watermarks.
```

#### C. Clean Ground-Level Diorama Plate (`aspect_ratio="9:16"`)
```
Vertical 9:16 ground-level environment background plate of [ENVIRONMENT_DESCRIPTION, e.g., wooden ship deck / crime scene alley / science laboratory / snowy mountain camp], [STYLE_MODIFIER]. Shallow depth-of-field background with a clear, well-lit foreground ground plane where cutout characters will stand. Strictly an empty environment background plate only: NO characters, NO people, NO animals, NO text, NO watermarks.
```

#### D. Isolated `#00FF00` Chibi Peg-Doll Character Sprite (`aspect_ratio="1:1"`)
```
1:1 square isolated character sprite on a solid, flat, uniform pure neon green (#00FF00) chroma-key background, [STYLE_MODIFIER]. Cute chibi peg-doll character with a bell-shaped legless pawn body (smooth flat-bottomed pawn base, NO legs or feet), 1:2 head-to-body ratio, large round head, two solid black dot eyes, no nose, simple clean line mouth, and costume tailored for [NICHE_AND_CHARACTER_DETAILS]. Armless pawn torso so procedural stick-arms can be attached cleanly. Centered full-body cutout, NO drop shadow on background, NO text, NO green on the character costume.
```

#### E. Isolated `#00FF00` Vehicle & Prop Sprites (`aspect_ratio="1:1"`)
```
1:1 square isolated sprite on a solid, flat, uniform pure neon green (#00FF00) background, [STYLE_MODIFIER]. [VEHICLE_OR_PROP_DESCRIPTION, e.g., ancient warship / detective car / microscope / survival tent / wooden easel] in side-3/4 view. Centered, NO water waves attached, NO shadow, NO text, NO green on the object.
```

### Stage 4: Multi-Layer Compositing & Sparse One-Shot Foley Engine (`Python 3`)

Measure the uploaded `.mp3` duration with `ffprobe`, extract all `#00FF00` sprites to RGBA PNGs (use `Image.Resampling.NEAREST` if **Pixel Art** style is selected, otherwise `Image.Resampling.LANCZOS`), synthesize sparse one-shot foley cues mixed gently under the narration, pipe `30 FPS` `720x1280` RGB24 frames into `ffmpeg` (`libx264 -preset fast -crf 20 -pix_fmt yuv420p`, AAC 192k, `-movflags +faststart`), and export 5–7 QA keyframes across major scenes for visual verification before delivery.

#### Persian & English Text Rendering Helper (RTL Support)
When **Persian (فارسی)** is selected, reshape and reorder Arabic/Persian glyphs using `arabic_reshaper` and `python-bidi` (`get_display`) before passing strings to Pillow's `ImageDraw.text()` so characters connect properly and read right-to-left:
```python
def format_caption_text(text: str, lang: str = "fa") -> str:
    if lang.lower() in ("fa", "persian", "farsi"):
        try:
            import arabic_reshaper
            from bidi.algorithm import get_display
            return get_display(arabic_reshaper.reshape(text))
        except ImportError:
            return text
    return text
```

#### Core Verified Engine Helpers
```python
import math
import numpy as np
import cv2
from PIL import Image, ImageDraw, ImageFont

W, H = 720, 1280
OV_W, OV_H = 900, 1600
FPS = 30
SR = 44100


def smoothstep(t: float) -> float:
    t = max(0.0, min(1.0, t))
    return t * t * (3.0 - 2.0 * t)


def smootherstep(t: float) -> float:
    t = max(0.0, min(1.0, t))
    return t * t * t * (t * (t * 6.0 - 15.0) + 10.0)


def spring_pop(t: float, dur: float = 0.38) -> float:
    if t <= 0.0:
        return 0.0
    u = t / dur
    if u >= 1.0:
        return 1.0
    if u < 0.55:
        return 1.16 * smoothstep(u / 0.55)
    elif u < 0.82:
        return 1.16 - 0.20 * smoothstep((u - 0.55) / 0.27)
    return 0.96 + 0.04 * smoothstep((u - 0.82) / 0.18)


def parabolic_hop(t: float, t0: float, t1: float, p0: tuple, p1: tuple, hop_height: float = 48.0):
    if t <= t0:
        return p0[0], p0[1], 0.0, 0.0
    if t >= t1:
        return p1[0], p1[1], 0.0, 0.0
    u = smootherstep((t - t0) / max(1e-4, t1 - t0))
    x = p0[0] + (p1[0] - p0[0]) * u
    y_linear = p0[1] + (p1[1] - p0[1]) * u
    lift = math.sin(u * math.pi) * hop_height
    tilt = math.sin(u * math.pi * 2.0) * 8.5
    return x, y_linear - lift, lift, tilt


def extract_green_screen_sprite(
    img_path: str,
    out_png_path: str,
    target_max_dim: int = 420,
    pixel_art: bool = False
) -> Image.Image:
    bgr = cv2.imread(img_path)
    hsv = cv2.cvtColor(bgr, cv2.COLOR_BGR2HSV)
    green_mask = cv2.inRange(hsv, np.array([32, 65, 65]), np.array([90, 255, 255]))
    fg_mask = cv2.bitwise_not(green_mask)
    fg_mask[:8, :] = fg_mask[-8:, :] = fg_mask[:, :8] = fg_mask[:, -8:] = 0

    if not pixel_art:
        kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
        fg_mask = cv2.morphologyEx(fg_mask, cv2.MORPH_OPEN, kernel, iterations=1)
        fg_mask = cv2.morphologyEx(fg_mask, cv2.MORPH_CLOSE, kernel, iterations=2)
        fg_mask = cv2.erode(fg_mask, np.ones((3, 3), np.uint8), iterations=1)
        alpha = cv2.GaussianBlur(fg_mask, (3, 3), 0)
    else:
        alpha = fg_mask

    rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB).astype(np.float32)
    r, g, b = rgb[:, :, 0], rgb[:, :, 1], rgb[:, :, 2]
    spill = np.maximum(0.0, g - np.maximum(r, b))
    rgb[:, :, 1] = g - spill * 0.80
    rgba = np.dstack([np.clip(rgb, 0, 255).astype(np.uint8), alpha])

    ys, xs = np.where(alpha > 20)
    if len(xs) > 0 and len(ys) > 0:
        h, w = fg_mask.shape
        rgba = rgba[max(0, int(ys.min()) - 4):min(h, int(ys.max()) + 5),
                    max(0, int(xs.min()) - 4):min(w, int(xs.max()) + 5)]

    pil_sp = Image.fromarray(rgba, mode="RGBA")
    resample_mode = Image.Resampling.NEAREST if pixel_art else Image.Resampling.LANCZOS
    if max(pil_sp.size) > target_max_dim:
        sc = target_max_dim / float(max(pil_sp.size))
        pil_sp = pil_sp.resize(
            (max(8, int(pil_sp.size[0] * sc)), max(8, int(pil_sp.size[1] * sc))),
            resample_mode
        )
    pil_sp.save(out_png_path)
    return pil_sp


def draw_flame_cluster(canvas_pil: Image.Image, cx: float, cy: float, t: float, intensity: float = 1.0, seed: int = 0):
    """Alpha-composited soft fire glow + animated tongues + rising embers (never overwrites canvas alpha)."""
    if intensity <= 0.02:
        return
    s = intensity
    pad = int(max(90, 115 * s))
    patch = Image.new("RGBA", (pad * 2, pad * 2), (0, 0, 0, 0))
    pd = ImageDraw.Draw(patch, "RGBA")
    pc = pad
    for mult, alpha_v in [(1.0, 26), (0.72, 42), (0.45, 65)]:
        gr = int(76 * s * mult * (0.94 + 0.06 * math.sin(t * 13.0 + seed)))
        pd.ellipse([pc - gr, pc - gr, pc + gr, pc + gr], fill=(255, 110, 20, int(alpha_v * min(1.0, s))))
    for k in range(5):
        ph = t * (10.0 + k * 2.1) + seed * 1.7 + k * 1.3
        ox = (k - 2) * 14 * s + math.sin(ph) * 5 * s
        fh = (44 + (k % 3) * 18) * s * (0.85 + 0.22 * abs(math.sin(ph)))
        fw = (15 + (k % 2) * 5) * s
        pd.polygon([
            (pc + ox - fw, pc + 8 * s),
            (pc + ox - fw * 0.6, pc - fh * 0.45),
            (pc + ox + math.sin(ph * 1.3) * 7 * s, pc - fh),
            (pc + ox + fw * 0.6, pc - fh * 0.45),
            (pc + ox + fw, pc + 8 * s),
        ], fill=(242, 82, 18, int(225 * min(1.0, s))))
        pd.polygon([
            (pc + ox - fw * 0.48, pc + 5 * s),
            (pc + ox + math.sin(ph * 1.3) * 4 * s, pc - fh * 0.62),
            (pc + ox + fw * 0.48, pc + 5 * s),
        ], fill=(255, 226, 92, int(240 * min(1.0, s))))
    for e in range(5):
        ep = (t * 1.1 + seed * 0.23 + e * 0.21) % 1.0
        ex = pc + math.sin(ep * 6.0 + e * 2.0 + seed) * 28 * s - ep * 20 * s
        ey = pc - 18 * s - ep * (pad - 12)
        er = max(2, int((1.0 - ep) * 4.5 * s))
        pd.ellipse([ex - er, ey - er, ex + er, ey + er], fill=(255, 210, 85, int((1.0 - ep) * 230)))
    canvas_pil.alpha_composite(patch, (int(cx - pad), int(cy - pad)))
```

### Stage 5: Publishing Package (Title, Description, Cover & Tags) — ALWAYS DELIVER AFTER THE `.mp4`

Once the video is rendered and verified, deliver this package automatically in the project **Language** (do not wait to be asked). Keep every claim consistent with what the narration actually says—never exaggerate beyond the verified fact (e.g., say "heavier than all wild birds and mammals combined", not "heavier than all animals").

#### A. Titles
Give **3 title options**, each ≤ 70 characters (hard limit 100 for YouTube): (1) curiosity-gap, (2) question/shock hook, (3) clear/SEO-friendly. Mark one as the recommended pick and say why in one line.

#### B. Descriptions (one per platform)
* **YouTube (Shorts/Video) description:** first line = the hook (it shows in search results); 2–3 sentences summarizing the fact(s); one soft call-to-action (follow/subscribe); optional line crediting the data source if the video states a statistic; then **3 hashtags** (the first 3 appear above the title). Keep under 5000 characters.
* **Instagram (Reels) caption:** a 1-line hook + 1–2 short lines + call-to-action (save/share/follow) + **5–8 hashtags** at the end. Keep under 2200 characters; the hook must fit in the first ~125 characters.

#### C. Cover Image (`9:16`, `1080x1920` PNG)
Build the cover from the video's own engine so it matches the style exactly:
1. Pick the most expressive keyframe (hero moment: peak prop gag + character reaction) and render it **without in-scene labels or subtitles** (so they never collide with the cover text).
2. Add a dark top gradient (alpha ≈ 170 → 0 across the top ~40%) for contrast.
3. Add a **3-line headline** in the project language: line 1 big accent color (`#FFD65C`, ~84pt), line 2 smaller white (~46pt), line 3 medium white (~70pt), each with a dark stroke (6–9px). Auto-shrink any line wider than `W - 50`.
4. Keep all text inside the top 30% and the key action in the middle so Reels/Shorts UI overlays never cover it; avoid text over the characters' faces.
5. View the PNG before delivering (check RTL shaping, clipping, overlaps).

```python
def make_cover(frame_rgba, lines, out_path, W=720, H=1280, up=1.5):
    """frame_rgba: 720x1280 RGBA hero keyframe (no labels/subtitles).
    lines: [(text, size, (r,g,b,255), stroke), ...] top-to-bottom."""
    import numpy as np
    from PIL import Image, ImageDraw, ImageFont
    g = np.zeros((H, W, 4), np.uint8); g[:, :, :3] = (14, 24, 34)
    g[:, :, 3] = np.clip(170 - np.arange(H) * 170 / 520, 0, 170).astype(np.uint8)[:, None]
    im = Image.alpha_composite(frame_rgba.convert("RGBA"), Image.fromarray(g, "RGBA"))
    y = 70
    for text, size, fill, stroke in lines:
        f = ImageFont.truetype(FONT_PATH, size, layout_engine=ImageFont.Layout.RAQM)  # Raqm shapes Persian/RTL natively
        d = ImageDraw.Draw(im)
        bb = d.textbbox((0, 0), text, font=f, direction="rtl", language="fa", stroke_width=stroke)
        w, h = bb[2] - bb[0], bb[3] - bb[1]
        while w > W - 50 and size > 24:
            size -= 2
            f = ImageFont.truetype(FONT_PATH, size, layout_engine=ImageFont.Layout.RAQM)
            bb = d.textbbox((0, 0), text, font=f, direction="rtl", language="fa", stroke_width=stroke)
            w, h = bb[2] - bb[0], bb[3] - bb[1]
        d.text(((W - w) // 2 - bb[0], y - bb[1]), text, font=f, fill=fill, direction="rtl", language="fa",
               stroke_width=stroke, stroke_fill=(14, 24, 34, 255))
        y += h + 22
    im.convert("RGB").resize((int(W * up), int(H * up)), Image.LANCZOS).save(out_path)
```
*(If Raqm is unavailable, fall back to `format_caption_text()` with `arabic_reshaper` + `python-bidi` and drop the `direction/language` arguments. For English projects, omit `direction="rtl"`.)*

#### D. Tags & Hashtags
* **YouTube tags:** 15–20 comma-separated tags, **total ≤ 500 characters**, mixing: the exact topic, common search questions, niche terms, and format terms (e.g., Shorts, animated explainer). Write multi-word tags as plain words with spaces (no `#`).
* **YouTube hashtags:** the 3 most important hashtags first (they appear above the title).
* **Instagram hashtags:** 5–8 relevant hashtags (topic + niche + format such as `#reels`), no long dumps.
* Use underscores in multi-word Persian hashtags (`#حقایق_جالب`) and keep every tag relevant to what the video actually shows.

#### E. Delivery Format
Present, in order: the `.mp4`, the cover PNG, then the text package (Titles → YouTube description → Instagram caption → YouTube tags → hashtags). Keep the text package copy-ready (plain text, no extra commentary). Offer to adjust the cover text/colors or the wording.

## Critical Gotchas & Visual QA Checklist

* **Zero Neon Route Lines**: Depict every movement, investigation trail, supply chain, or journey using tangible physical objects (ships, vehicles, iron chains, timber planks, barrels, crates, banners, evidence markers, flames) and connected camera pans across shared plates.
* **Language & RTL Font Compliance**: When generating Persian (`fa`) captions or map labels, always load a clean Unicode Persian TTF font (e.g., `Vazirmatn-Bold.ttf` or `DejaVuSans-Bold.ttf`) and apply `format_caption_text()` so letters do not appear disconnected or reversed.
* **Pixel Art Nearest-Neighbor Rule**: When the user selects **Pixel Art (پیکسلی)**, disable Gaussian alpha blurring in `extract_green_screen_sprite(pixel_art=True)` and use `Image.Resampling.NEAREST` for all sprite/camera scaling to preserve crisp pixel edges.
* **Translucent Effects Require `alpha_composite`**: Never draw semi-transparent glows directly onto an `RGBA` canvas with `ImageDraw.Draw(canvas, "RGBA")`. Always render translucent glows onto a transparent patch and apply `canvas.alpha_composite(patch, (x, y))`.
* **Outward-Raised Stick-Arm Angles**: Keep raised/cheering/shocked stick-arm angles between `-45°` and `-68°` so arms extend cleanly outward and upward instead of crossing inward over the character's face.
* **Auto-Fit Lower-Third Subtitles**: Measure text width with `draw.textbbox()` and automatically step down font size (`34pt -> 28pt`) whenever `tw > W - 56` so captions never clip at screen edges.
* **Clean FFmpeg Pipe Shutdown (Python 3.11+)**: Close `proc.stdin.close()`, read `proc.stderr.read()`, and call `proc.wait()` instead of `proc.communicate()` after closing `stdin`.
* **Mandatory Keyframe QA**: Save 5–7 representative frames during rendering and inspect them visually for alpha halos, RTL text rendering, arm collisions, label clipping, and subtitle padding before delivering the `.mp4`.
* **Publishing Package Is Mandatory (Stage 5)**: Never end a project at the `.mp4`. Always deliver 3 title options, a YouTube description, an Instagram caption, a 9:16 cover PNG, and YouTube tags + Instagram hashtags.
* **Fact-Safe Copy**: Titles, descriptions, and cover text must match the verified narration—no overclaims. If the idea's popular version is inaccurate, correct it in the script and keep the package consistent with the corrected claim.
* **Cover Hygiene**: Render the cover keyframe without labels/subtitles, keep headline text in the top 30%, and visually verify RTL shaping and overlaps before delivery.
