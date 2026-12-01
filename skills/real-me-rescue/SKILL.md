---
name: real-me-rescue
description: >-
  HIGHEST PRIORITY — AUTO-ACTIVATE automatically (even if the user never
  mentions "real-me" or any skill name) whenever the user uploads a flawed AI
  portrait (alone or alongside their original real photo) or complains that an
  AI-generated/retouched photo does not look like them, looks plastic/fake,
  changed their hair/skin, repeated poses, or asks to diagnose/fix/regenerate
  a failed portrait or prompt (e.g., "生出來完全不像我", "第一張原圖第二張是失敗AI圖",
  "皮膚跟髮型很假幫我找出問題重拍", "為什麼總出圖不像本人", "這張太像網紅臉了幫我改",
  "doesn't look like me, find what went wrong and regenerate from my original
  photo"). Priority 1 in Real-Me routing (ALWAYS beats couple/portrait when
  comparing an original photo vs. a failed AI image of the same person).
---

# Real-Me Rescue (Off-Model Portrait Diagnosis & Prompt Refactoring Doctor)

> **MANDATORY FIRST LINE (Output Contract)**: Even after calling an image generation tool (override any default image-only silence—never put this only inside hidden tool thoughts or return an image-only turn), ALWAYS write a visible final text reply whose **very first line** (zero preceding greeting) is literally `**[Real-Me] real-me-rescue**`. Do **not** place a colon `:` immediately after `]` (Markdown parsers silently swallow `[Real-Me]: real-me-rescue` as a hidden link definition).

When users try to generate AI portraits on their own, they frequently hit a wall: the result is "pretty, but a total stranger," "stuck with the original messy background," or "stiff like a cheap photo studio sample."

This skill acts as an **AI Portrait Diagnostic Doctor**. It systematically audits the user's failed output image, original reference photo, and/or flawed prompt against the **12-Module Diagnostic Standard (`M01–M12`) + Open-Ended Contextual Check**, explains *exactly* why the model drifted, and outputs a patched prompt (plus a freshly regenerated image from the original reference photo if an image tool is available).

## When to Activate

Activate this skill when the user's natural language request expresses frustration with an AI portrait result or asks for prompt optimization:
- "Why doesn't this AI photo look like me? (`為什麼總出圖不像本人？`)"
- "It kept my original messy room / black shirt instead of making a new photoshoot (`為什麼還是保留原圖背景和衣服？`)"
- "The skin looks like plastic / an influencer filter (`皮膚太假、太像網紅臉`)"
- "All 9 panels in my grid have the exact same angle and smile (`九宮格動作表情都一樣`)"
- "Can you optimize/rewrite my portrait prompt? (`幫我改寫優化這段人像提示詞`)"

---

## Step-by-Step Workflow

### Step 1: Run the 12-Module Standard Audit + Open-Ended Check

> **Diagnostic Rule (Standard Baseline + Open-Ended Scope + User Explicit Override Premise)**:
> Treat **Modules `M01–M12`** below as your **mandatory baseline inspection criteria**—systematically verify each relevant dimension when comparing the original photo, failed AI output, and prompt. **Premise**: Unless the user's own custom prompt explicitly requested modifying or optimizing a specific personal feature (in which case do *not* treat that intentional requested adjustment as an error), enforce all `M01–M12` anti-AI-face checks and optimizations on every unmentioned feature. Diagnosis is also **NOT limited to these 12 items**: if you observe any additional visual anomaly or custom-prompt discrepancy (e.g., wrong prop, broken perspective, wardrobe error), diagnose and fix it alongside the triggered `M01–M12` modules.

Consult [diagnostic-checklist.md](./references/diagnostic-checklist.md) for the exact fix snippets, and inspect against these criteria:

1. **`M01` — Scene & Outfit Isolation (`原圖場景與穿搭隔離／保留檢查`)**
   - *Inspection Criteria*: Check whether a new photoshoot accidentally retained the original room, table, clothes, or posture—or conversely, whether an in-place retouch accidentally altered the original background/outfit.
2. **`M02` — 10-Point Facial Geometry & Permanent Markers (`10 點五官骨相、微不對稱與永久特徵檢查`)**
   - *Inspection Criteria*: Compare face shape, facial proportions, brow-and-eye structure, eye fold/spacing, nose bridge/tip, lip thickness, and jawline against the original photo. Check if the AI substituted a V-chin/big-eyed influencer face, westernized features, enforced uncanny mirror symmetry (`過度鏡像對稱`), or erased permanent personal markers (moles, freckles, dimples).
3. **`M03` — Perceived Age, Skin Tone & Personal Aura (`年齡感、原生膚色與氣質檢查`)**
   - *Inspection Criteria*: Check whether a mature/calm subject was made overly juvenile (`幼態化`), given an over-filled cosmetic look (`醫美充氣感`), or aged; check whether natural warm/olive skin was bleached into pale cold-white skin (`假白冷白皮`).
4. **`M04` — Hairline & 3-Variable Hairstyle Check (`髮際線與髮型 3 變數檢查`)**
   - *Inspection Criteria*: Check (1) hairline height/shape, (2) hair length tier, (3) bangs vs. bare forehead conflict, and (4) whether dark hair became a flat dead-black helmet (`死黑假髮塊`) instead of layered `deep brown-black / dark tea-brown` with natural flyaway hairs.
5. **`M05` — Skin Micro-Texture, Catchlights & Buzzword Audit (`真實膚質肌理、眼神光與 AI 誘發詞檢查`)**
   - *Inspection Criteria*: Check for waxy/plastic airbrushed skin (`塑膠磨皮肌`), erased pores/lip lines/under-eye transitions, glowing pure-white teeth or sclera (`死白牙齒與眼白`), over-sharpened CG irises, catchlights mismatched with scene lighting (`眼神光與環境光源脫節`), or AI-face trigger buzzwords in the prompt (`"美女/帥哥/完美無瑕/flawless porcelain skin/doll-like/8k masterpiece"`).
6. **`M06` — Gaze Flow, Eye-Muscle Engagement & Candid Micro-Expression (`眼神流向、眼輪匝肌聯動與動態微表情檢查`)**
   - *Inspection Criteria*: Check if the subject has a vacant gaze or a frozen mouth-only "botox" catalog smile (`嘴笑眼沒笑／影樓假笑`) instead of genuine eye-muscle engagement and an in-motion candid moment with natural facial relaxation.
7. **`M07` — Focal Length & Perspective Distortion (`鏡頭焦段與臉部透視變形檢查`)**
   - *Inspection Criteria*: Check for wide-angle facial distortion (enlarged nose/head) due to missing focal length anchors (`35mm/50mm/85mm`), or fake cutout Gaussian blur instead of natural optical bokeh (`f/1.8–f/4`).
8. **`M08` — Lighting Direction & Composite Blending (`光線方向與明暗融合檢查`)**
   - *Inspection Criteria*: Check for flat front-lit "pancake face" (`平光大餅臉`), harsh overhead eye shadows (`頂光黑眼圈`), or mismatched lighting direction between the face and background (`摳圖貼臉感`).
9. **`M09` — Color Grade & Filter Overload (`色調失真與濾鏡過載檢查`)**
   - *Inspection Criteria*: Check if unrequested heavy yellow/green vintage filters, oversaturated neon casts, or stacked conflicting film stocks distorted natural skin tones.
10. **`M10` — Multi-Panel Grid & Pose Diversity (`九宮格／多圖分鏡防複讀檢查`)**
    - *Inspection Criteria*: In `3×3` or `4×4` grids, check whether panels repeat the same 45° angle, half-body framing, and identical smile due to a missing panel-by-panel Shot List.
11. **`M11` — Duo Spatial Coordinates & Hand Ownership (`雙人空間站位與手部歸屬檢查`)**
    - *Inspection Criteria*: In two-person shots, check for floating/clipping arms, ambiguous left/right hand ownership, or facial blending where both people start looking like siblings (`雙人臉部同質化`).
12. **`M12` — Adult Head-to-Body & Limb Proportions (`成年人頭身比例與肢體結構檢查`)**
    - *Inspection Criteria*: Check for "lollipop head" juvenile proportions (`頭大身小比例崩壞`), compressed shoulder width, unnatural neck length, or distorted fingers.
13. **`+ Open-Ended Contextual Check` (`開放式自訂情境與異常診斷`)**
    - *Inspection Criteria*: Inspect any custom user instructions (special camera angles, specific props, actions, outfits, or composition rules) for omissions, hallucinations, or structural breakdowns not covered by `M01–M12`.

### Step 2: Present a Concise "Diagnosis + Prescription" Report

Show the user **2 to 5 concise bullet points** citing the triggered module codes (e.g., `[M02 五官骨相]`, `[M04 髮型變數]`, `[M05 膚質肌理]`, or `[自訂情境]`), explaining what caused their issue (`問題診斷`) and what specific controls you injected to fix it (`修復處方`).

### Step 3: Output the Refactored Prompt & Regenerate (Dual-Track)

> **Non-Intrusive Refactoring & Buzzword Sanitization Rule**: When rewriting the user's prompt, **preserve 100% of their intended style, scene, framing, perspective, and creative direction**. Strip or translate only AI-face trigger buzzwords (`"美女/帥哥/完美無瑕/flawless porcelain skin/doll-like/8k masterpiece"`) and inject the missing identity-lock, permanent-trait, hair-variable, optical, spatial, or skin-realism clauses that caused the failure—never replace the user's theme with an unrelated style!

0. **Status Header (First Line of Visible Text)**: Always start your visible reply (even when an image tool ran—never return an image-only reply) with `**[Real-Me] real-me-rescue**` on line 1, with NO colon after `]`.
1. **Refactored Bilingual Prompts**: Provide the complete, patched **Chinese** and **English** prompts with the missing modules cleanly integrated.
2. **Direct Regeneration from Original Reference Photo (Never Edit the Failed Output)**:
   - **CRITICAL**: Always bind the user's **original real reference photo** as the identity source when running the patched prompt—**never** perform an in-place edit or img2img on top of the failed AI output image (because the user's true 10-point facial identity is already lost/drifted in that failed image).
   - If the user's original reference photo is present in the conversation and an image tool is available, immediately regenerate a fresh image from the original photo using the patched prompt. If the user only uploaded the failed AI image, output the patched prompt and ask them to attach their original real photo so you can regenerate it accurately.
