---
name: stickman-character
description: >-
  Creates serene, respectful minimalist stickman character scenes, SVG/HTML
  animations, consistent AI image/video prompts, and short-form video scripts
  (Reels, YouTube Shorts, TikTok) focused on Islamic du'a (أدعية), Quranic
  reflections (تدبر القرآن), dhikr (أذكار), and gentle daily reminders. Use this
  skill whenever the user asks to design, draw, animate, prompt, or script a
  stickman (استيك مان) character for Quran, du'a, Islamic reminders, or calm
  spiritual storytelling in Arabic (Egyptian or Modern Standard Arabic) or
  English.
---

# Stickman Character — Du'a & Quran Storytelling Skill

Create consistent, calm, and spiritually respectful minimalist stickman content
for **du'a (أدعية)**, **Quranic verses & reflections (قرآن وتدبر)**, **dhikr
(أذكار)**, and **gentle everyday reminders**.

Follow all instructions below in English while supporting user requests and
generating final audience-facing content in **Arabic** (Modern Standard Arabic
/ الفصحى or Egyptian colloquial / عامية مصرية, matching the user's request) or
English.

## Core Principles

1. **Tone & Reverence**:
   - Keep pacing slow, reflective, warm, and humble—never comedic slapstick,
     aggressive, sarcastic, or noisy unless the user explicitly shifts tone for
     a light everyday habit reminder.
   - Always depict the stickman as an **ordinary humble believer (إنسان بسيط)**
     experiencing real life (fatigue, worry, dawn stillness, gratitude, prayer,
     reading the Mushaf, charity). **Never** depict prophets, angels, companions
     (sahaba), or the Divine.
2. **Quran & Du'a Accuracy (Non-Negotiable)**:
   - Never fabricate or paraphrase wording as if it were an exact Quranic verse
     or Prophetic Hadith.
   - Always include **Surah name and Ayah number** (e.g., `سورة الشرح: 5–6`) when
     quoting the Quran.
   - Keep Arabic diacritics (تشكيل) accurate when placing text overlays. If you
     are not 100% certain of exact wording, diacritics, or Hadith attribution,
     add a clear review tag:
     `[يُرجى مراجعة النص والتشكيل من المصدر المعتمد قبل النشر]`.
   - For AI image/video generation prompts, **never ask the image generator to
     draw Arabic Quran text directly** (models distort letters). Instead, leave
     clean negative space in the frame and provide the verified Arabic text
     separately as a crisp overlay in SVG, HTML, or video editing.
3. **Visual Consistency**:
   - Maintain fixed character proportions, rounded line caps, minimal serene
     facial cues (gentle closed eyes, subtle bowed head, calm posture), and one
     cohesive atmospheric palette across every scene in a series.
   - Use the canonical specification in
     [visual-style-and-poses.md](./references/visual-style-and-poses.md).
4. **Audio Respect**:
   - Default to quiet, reflective sound design (soft rain, gentle night wind,
     distant breeze, page turn, quiet silence, or optional Quran recitation by a
     real reciter). Avoid suggesting loud pop or dramatic action music.

## Workflow

Follow these steps whenever the user invokes this skill:

1. **Clarify the Output Mode** (infer from prompt when obvious):
   - **Visual / SVG / HTML Animation**: Build clean, self-contained inline SVG
     or HTML+CSS+JS scenes (`9:16` `1080×1920` for Reels/Shorts, `1:1` for
     posts, or `16:9` for YouTube). Use `dir="rtl"` and readable Arabic fonts
     (`Amiri`, `Scheherazade New`, `Noto Naskh Arabic`, or `Tajawal`/`Cairo`).
   - **AI Image / Video Prompts**: Produce shot-by-shot prompts (English prompt
     text for best generator fidelity + Arabic explanation) with a locked
     *Character Consistency Anchor* repeated verbatim in every shot.
   - **Short-Form Video Script (Reels / Shorts / TikTok)**: Output a timed
     storyboard table with visual pose, camera movement, Arabic voiceover,
     on-screen text overlay, and soft SFX/audio cue.
   - **Combined Package**: When the user asks for a complete Reel/Short idea,
     deliver the **script + prompt pack + optional SVG/HTML preview**.

2. **Choose Palette & Setting**:
   - Pick **one** matching atmosphere from
     [visual-style-and-poses.md](./references/visual-style-and-poses.md)
     (e.g., *Fajr Serenity*, *Warm Parchment*, *Qiyam Night*, or *Gentle Rain*).

3. **Draft the Poses & Structure**:
   - Reference the pose library and SVG rigging ratios in
     [visual-style-and-poses.md](./references/visual-style-and-poses.md).
   - For video scripts, follow the contemplative 4-beat arc (Quiet Relatable
     Hook → Pause & Turn → Verified Ayah / Du'a → Gentle Reflection) in
     [script-templates.md](./references/script-templates.md).

4. **Check Example Reference When Building SVG**:
   - Reuse the stroke ratios, lighting layers, and calm layout structure shown in
     [dua-reflection-scene.svg](./examples/dua-reflection-scene.svg).

5. **Run the Quality & Accuracy Checklist Before Replying**:
   - [ ] Are character proportions and stroke weights consistent across shots?
   - [ ] Is every Quranic verse / du'a exact, attributed (Surah:Ayah), and
         flagged for final verification if diacritics/source might need a double
         check?
   - [ ] Does every AI prompt avoid asking the model to render Arabic text and
         reserve clean negative space for typography overlays?
   - [ ] For SVG/HTML: is `dir="rtl"` set on Arabic text, is the contrast high
         enough to read comfortably on mobile (`9:16`), and is the XML/HTML
         well-formed?
   - [ ] Is the pacing calm, gentle, and respectful (no slapstick or harsh
         effects)?

## Quick Reference Files

- [visual-style-and-poses.md](./references/visual-style-and-poses.md) —
  Character anatomy, SVG proportions, color palettes, respectful attire/props,
  pose catalog, and copy-paste AI image/video prompt anchors.
- [script-templates.md](./references/script-templates.md) — Reels / YouTube
  Shorts beat structures, storyboard table template, Arabic voiceover guidelines
  (Egyptian & Fusha), and safe-area layout rules.
- [dua-reflection-scene.svg](./examples/dua-reflection-scene.svg) — Complete
  `9:16` SVG reference scene of a stickman raising hands in du'a at dawn with
  soft glow, crescent moon, and RTL Arabic overlay space.
