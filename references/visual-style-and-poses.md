# Visual Style, Proportions & Pose Guide

Use this specification to keep the stickman character visually consistent
across SVG/HTML animations and AI image/video generation prompts.

## 1. Character Anatomy & SVG Rigging Ratios

Express every dimension relative to head radius `r` so the character scales
cleanly to any canvas (`9:16`, `1:1`, `16:9`):

| Part | Ratio | Notes |
| --- | --- | --- |
| Head radius | `r` | Clean circle (empty interior on parchment, or soft fill matching background on dark scenes) |
| Stroke width | `0.18r`–`0.22r` | `stroke-linecap="round"`, `stroke-linejoin="round"` |
| Neck gap | `0.15r` | Subtle gap or seamless join into torso |
| Torso length | `2.3r` | Slight gentle curve when bowing, praying, or reflecting |
| Upper arm / forearm | `1.3r` / `1.2r` | Keep elbows softly bent—avoid rigid mechanical angles |
| Thigh / shin | `1.5r` / `1.4r` | Knees softly bent when kneeling/sitting on a prayer rug |
| Minimal hands | Open rounded tip or tiny soft palms | Keep simple—especially when raised together for du'a |

### Subtle Optional Face & Attire Cues

- **Face**: Either completely blank (pure calm silhouette) or **two tiny gentle
  closed-eye arcs** (`︶ ︶`) conveying peace, humility, or reflection. Avoid
  wide-eyed comic shock, jagged angry eyebrows, or exaggerated mouths.
- **Optional minimalist attire**:
  - *Male variation*: Thin curved kufi/taqiyah cap sitting cleanly on the crown
    of the head.
  - *Female variation*: Smooth, simple curved hijab/shawl outline draped gently
    around the head and shoulders in the same minimal stroke weight.
  - *Neutral variation (default)*: Classic clean stickman figure without extra
    detail, universally relatable.

## 2. Color Palettes (Pick One per Series/Video)

### A. Fajr Serenity (Dawn / Hope / New Beginning)
- Sky top: `#16213E`
- Sky mid: `#2E4369`
- Horizon glow: `#E4B363`
- Foreground ground/rug: `#0F172A`
- Stickman stroke & Arabic text: `#F7F1E3`
- Accent motif (crescent/particles): `#F2D388`

### B. Warm Parchment (Daily Tadabbur / Quiet Reading)
- Background paper: `#FAF6EE`
- Soft subtle shadow / circle halo: `#EAE0CC`
- Sage accent (plant/arch/border): `#5E7C64`
- Warm gold accent (light rays/divider): `#C69749`
- Stickman stroke & Arabic text: `#222423`

### C. Qiyam Night (Tahajjud / Heartfelt Du'a / Solitude)
- Background top: `#0B1320`
- Background bottom: `#162A3B`
- Ambient lantern glow: `#F4C97A`
- Muted teal arch/window: `#2A5C6B`
- Stickman stroke & Arabic text: `#EDE7DC`

### D. Gentle Rain (Relief After Hardship / Istighfar)
- Background gradient: `#1E2A32` → `#344955`
- Rain streaks: `#A8C0C9` (low opacity `0.25–0.45`)
- Warm window/lamp accent: `#E8B86D`
- Stickman stroke & Arabic text: `#F3EFE6`

## 3. Respectful Props & Minimal Motifs

Use at most **2–3 props per frame** to keep negative space calm and readable:

- **Open Mushaf on a wooden stand (رحل)**: Two clean angled rectangles with a
  subtle vertical spine and soft golden light radiating upward. Never draw fake
  scribbled Arabic letters—leave pages clean or softly shaded lines.
- **Prayer rug (سجادة صلاة)**: Flat minimalist trapezoid with one delicate
  mihrab arch outline.
- **Hanging lantern (فانوس)** or **soft window arch**: Sources of warm rim
  light against indigo/slate backgrounds.
- **Crescent moon & minimal stars (هلال ونجوم)**: Soft, understated, far in the
  background.
- **Tasbih beads (مسبحة)**: Tiny subtle dotted loop held calmly in hand.
- **Light motes / dust particles**: Slow-drifting tiny circles (`opacity 0.2–0.6`)
  for gentle living motion in HTML/SVG or AI video.

## 4. Core Pose Library

| Pose Name | Key Joint Description | Emotional Use Case |
| --- | --- | --- |
| `dua_sitting` | Seated on knees on a prayer rug, back upright, head slightly tilted up (`-8°`), elbows bent near chest, both hands raised gently side by side with palms open | Heartfelt du'a, Tahajjud, morning/evening supplication |
| `dua_standing` | Standing calm, feet shoulder-width, shoulders relaxed, forearms lifted to chest level with open palms upward | Quick du'a during the day, gratitude, relief |
| `reading_mushaf` | Seated cross-legged or kneeling, torso angled gently forward (`10°–15°`), head bowed slightly toward an open Mushaf on a stand with warm glow | Quran reflection (تدبر), calm reading, learning |
| `tired_to_peace` | Starts hunched slightly on a quiet bench/bedside with dropped shoulders; transitions smoothly upright with a deep breath and raised eyes | Relatable hook ("ضيق صدر" / heavy day) → turning to Allah |
| `walking_dawn` | Side-view slow peaceful walk with soft arm swing toward a distant minimalist mosque arch under dawn glow | Fajr walk, seeking calm, moving forward with tawakkul |
| `quiet_contemplation` | Seated beside a soft arched window or under a calm tree, hands resting calmly on knees, gazing at the horizon/crescent | Gratitude, dhikr, stillness, night reflection |
| `giving_charity` | Two minimalist stickman figures, one gently handing a small glowing lantern/envelope/bag to the other with bowed humble posture | Sadaqah, kindness, brotherly mercy |

## 5. Animation Motion Language (SVG / HTML / AI Video)

- **Timing & Easing**: Slow, soothing `ease-in-out` curves (`2.5s–6s` cycles).
  Avoid bouncy, snappy, or shaking cartoon keyframes.
- **Subtle Living Loop (Idle)**:
  - Torso/shoulders gently breathe (`translateY` by `±1.5px` over `4s`).
  - Ambient glow pulses softly (`opacity 0.45 → 0.75` over `5s`).
  - Floating light particles drift slowly upward (`8s–14s` linear).
  - Hands raised in du'a tremble *never*—keep them steady or gently lift `2–3px`
    on inhale.
- **Typography Motion**: Soft opacity fade-in (`0.8s–1.4s`) with minimal upward
  glide (`10px → 0px`). Never slam or flash Quranic verses on screen.

## 6. AI Image & Video Prompt Templates

### Locked Character Consistency Anchor (Copy Verbatim Into Every Shot)

```text
Minimalist serene hand-drawn 2D stickman character, uniform smooth rounded ink
line weight, clean circular head with tiny gentle closed-eye arcs, simple
balanced proportions, humble calm posture, no exaggerated cartoon features, no
text, no letters, no watermark.
```

### Example Image Prompt (Fajr Du'a — 9:16 Vertical)

```text
Minimalist serene hand-drawn 2D stickman character, uniform smooth rounded ink
line weight, clean circular head with tiny gentle closed-eye arcs, simple
balanced proportions, humble calm posture, no exaggerated cartoon features, no
text, no letters, no watermark. Seated peacefully on a simple minimalist prayer
rug facing a glowing dawn horizon, raising both hands gently in quiet prayer
(du'a). Deep indigo night sky fading into soft warm gold dawn, delicate thin
crescent moon, subtle floating golden light motes, clean generous negative space
in the upper third of the frame for typography overlay. Flat vector storybook
illustration aesthetic, calming contemplative spiritual mood, vertical 9:16
aspect ratio, soft smooth grain texture.
```

### Example Image-to-Video Motion Prompt (Kling / Runway / Veo / Sora)

```text
Very slow, peaceful subtle animation. Static gentle camera with extremely slow
zoom-in. The minimalist stickman sits calmly, breathing softly as shoulders
rise and fall slowly. Tiny warm golden light particles drift gently upward
toward the dawn sky. The horizon glow brightens very slightly. Soft wind ripples
subtle atmosphere. Keep lines completely stable, zero jitter, zero sudden
movements, serene contemplative mood.
```

> **Tip**: Always leave the **upper 30–35%** (or center-top) uncluttered in AI
> prompts so the verified Arabic Quran verse or du'a overlay reads clearly on
> mobile screens without overlapping the character.
