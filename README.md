# Real-Me Photo

**English** · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![GitHub stars](https://img.shields.io/github/stars/jhjhong/real-me-photo?style=flat&logo=github&label=Stars)](https://github.com/jhjhong/real-me-photo/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skills: 5](https://img.shields.io/badge/Skills-5-ff6fa8)](skills/) [![Modules: 12+9](https://img.shields.io/badge/Modules-12%2B9-ff8a65)](skills/real-me-portrait/references/photography-9-modules.md) [![Agents: Antigravity | Claude | Codex | ChatGPT](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20ChatGPT-0078D6)](#installation) [![Zero CLI: Paste Prompt](https://img.shields.io/badge/Install-Paste%20Prompt-2e7d32)](#installation)

> **Stop turning into a generic AI influencer face—keep the real you in every frame.**

Authentic, identity-locked AI photo retouching and photography direction skills for AI Agents: natural in-place retouching, concept & editorial photoshoots, creative selfie mashups, and couple portrait choreography—all invoked and combined effortlessly via natural language.

- **True Facial Likeness & Anti-AI-Face Guardrails**: Built on a 10-Point Identity Anchor + Permanent Marker Preservation (moles, dimples, slight asymmetry, native skin undertone without bleaching, environment-matched catchlights) + 3-Variable Hairstyle Rule + AI-face buzzword sanitization—applied by default unless your custom prompt explicitly asks to modify or optimize a specific personal feature
- **5 Modular Skills with Zero-Keyword Auto-Routing**: Cleanly separated into Rescue (`P1`), Couple (`P2`), Retouch (`P3`), Remix (`P4`), and Portrait (`P5`)—automatically routed and composable via everyday conversation without needing to memorize any skill name (plus a compact always-on payload in [install/INSTALL.md](install/INSTALL.md) for ChatGPT Memory / Custom Instructions / Claude Projects / Gemini Gems)
- **Dual-Track Execution**: Replies begin with `**[Real-Me] <skill>**` to confirm activation, automatically generating/editing images when an image tool is present and outputting structured bilingual (EN/ZH) prompts for GPT Image 2, Nano Banana, Midjourney, and Flux
- **Open Source (MIT), Zero-CLI Install**: Paste a single sentence to your AI to install globally across Antigravity, Claude Code, Codex, Windsurf, OpenClaw, and ChatGPT

⚡ Install: **[ChatGPT / Gemini / Claude Web](#chatgpt-gemini-claude-web-setup)** · **[Local CLI/Agent](#local-agent--cli-installation)**　📊 Results: **[Before & After Benchmark](#before--after-benchmark)**　🧩 Suite: [5 Core Skills](#features)　📖 Runbook: [install/INSTALL.md](install/INSTALL.md)

## Before & After Benchmark

> **End-to-End Blind A/B Test Summary (Identical Everyday Prompts, Zero Skill Names Mentioned)**  
> Tested on two synthetic raw smartphone personas (zero real-person portrait rights risk, `1086×1448` / `3:4`) under the same ChatGPT image model: **Group A (No Skill Baseline)** averaged **73.6 / 100**, while **Group B (Real-Me Skills)** averaged **95.0 / 100 (`+21.4` pts)** with **5/5** exact `3:4` aspect-ratio lock. The harder the scenario (couple limb choreography, off-model rescue, poisoned buzzwords), the wider the gap (**`+17` to `+38` pts**).

| # | Skill Tested | Before (No Skill) | After (Real-Me Skill) | Gain | Key Before vs. After Takeaway |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **T1** | [`real-me-retouch`](skills/real-me-retouch/SKILL.md) | 85 | **93** | **`+8`** | Cleans nose oil shine & fatigue while keeping crisp cheek pores instead of subtle airbrush flattening |
| **T2** | [`real-me-portrait`](skills/real-me-portrait/SKILL.md) | 83 | **94** | **`+11`** | Locks true square-oval jaw, stubble & warm tan skin; Baseline slightly slimmed jaw toward a stock-model look |
| **T3** | [`real-me-remix`](skills/real-me-remix/SKILL.md) | 78 | **95** | **`+17`** | Neutralizes *"flawless skin / 8k"* triggers & fixes cramped umbrella hand geometry while executing Tokyo night prompt 100% |
| **T4** | [`real-me-couple`](skills/real-me-couple/SKILL.md) | 64 | **97** | **`+33`** | Genuine mutual candid laugh, clean 5-finger ownership & distinct dual skin tones vs. stiff stares, tangled 3-arm clipping & ratio drift (`0.908`) |
| **T5** | [`real-me-rescue`](skills/real-me-rescue/SKILL.md) | 58 | **96** | **`+38`** | Clean `M01` scene isolation into a brand-new window-light café portrait vs. Baseline copying the original T-shirt, iced coffee & selfie arm |
| — | **5-Skill Average** | **73.6** | **95.0** | **`+21.4`** | **5/5 exact `3:4` ratio lock · 0% skin bleaching · 0% plastic AI face** |

<sub>*100-Point Anti-AI-Face Rubric: Identity & Permanent Markers (30) + Skin & Optical Realism (25) + Tone/Age/Hair Fidelity (20) + Gaze/Spatial Anatomy (15) + Core Task Execution (10). All benchmark portraits use synthetic virtual personas.*</sub>

### Visual A/B Comparisons

#### 1. `real-me-retouch` — In-Place Natural Retouch (`85 → 93`, `+8`)
![T1 Retouch Before vs After](docs/benchmarks/t1-retouch.jpg)
- **Before vs. After**: Both preserve the café background and T-shirt, while `real-me-retouch` removes overhead oil glare and under-eye fatigue with natural highlight roll-off and intact cheek pores (avoiding the subtle matte smoothing seen in Baseline).

#### 2. `real-me-portrait` — Identity-Locked Editorial Headshot (`83 → 94`, `+11`)
![T2 Portrait Before vs After](docs/benchmarks/t2-portrait.jpg)
- **Before vs. After**: Baseline slightly narrows the jawline and leans toward a stiff corporate stock portrait; `real-me-portrait` locks the exact jaw width, nose structure, natural stubble, and warm tan undertone under 85mm `f/2.8` window light.

#### 3. `real-me-remix` — Custom Creative Prompt + Buzzword Sanitization (`78 → 95`, `+17`)
![T3 Remix Before vs After](docs/benchmarks/t3-remix.jpg)
- **Before vs. After**: The user prompt intentionally included *"flawless skin, 8k"* inside a rainy Tokyo street scene. Baseline turned slightly pale/over-smoothed with an awkward umbrella grip cramped under her chin; `real-me-remix` neutralized the beauty buzzwords, kept warm natural pores, and delivered clean umbrella & takoyaki hand physics.

#### 4. `real-me-couple` — Duo Gaze Flow, Distinct Skin Tones & Hand Ownership (`64 → 97`, `+33`)
![T4 Couple Before vs After](docs/benchmarks/t4-couple.jpg)
- **Before vs. After**: Baseline suffers from stiff front-staring mannequin smiles, tangled overlapping forearms across the chest, and aspect-ratio drift (`0.908`); `real-me-couple` delivers genuine mutual laughter with natural eye-muscle engagement, distinct warm-tan vs. warm-neutral skin tones, crisp 5-finger hand placement, and exact `3:4` framing.

#### 5. `real-me-rescue` — Off-Model Diagnosis & Scene-Isolated Regeneration (`58 → 96`, `+38`)
![T5 Rescue Before vs After](docs/benchmarks/t5-rescue.jpg)
- **Before vs. After**: Asked to regenerate a new window-light café portrait from the original photo + a drifted AI image, Baseline fell into the classic `M01` trap—copying the exact original dark T-shirt, iced coffee straw, and selfie arm; `real-me-rescue` isolated the scene cleanly into a cozy cream-knit window-light portrait while locking 100% authentic likeness.

## Features

- **In-Place Retouch ([`real-me-retouch`](skills/real-me-retouch/SKILL.md))**: Locks your original composition, background, outfit, and pose; fixes harsh indoor shadows, blemishes, and oily shine while preserving `natural skin texture, subtle pores, realistic catchlights`, airy hair volume, and true-to-life original colors (no unrequested filters applied unless specified in your prompt; see [retouch-presets.md](skills/real-me-retouch/references/retouch-presets.md))
- **Editorial & Concept Portrait ([`real-me-portrait`](skills/real-me-portrait/SKILL.md))**: Uses the uploaded photo as an identity reference while discarding the original room/clothes by default; follows your desired portrait direction supported by the 9-Module Camera Brief and optional style presets (see [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md))
- **Creative Mashup ([`real-me-remix`](skills/real-me-remix/SKILL.md))**: Upload a selfie or personal photo as an identity reference to strictly lock your authentic facial features; **imposes no pre-defined unified style**—as long as your real facial identity is preserved, all other scene, framing, perspective, outfit retention, and stylistic choices **defer 100% to your own custom prompt or creative instructions** (see [creative-props-and-vibes.md](skills/real-me-remix/references/creative-props-and-vibes.md))
- **Couple & Duo Director ([`real-me-couple`](skills/real-me-couple/SKILL.md))**: Locks both partners' authentic faces without drift; choreographs **initiator vs. responder dynamics, asymmetrical gaze flow, explicit left/right/foreground spatial coordinates, exact left/right hand ownership** (chin cupping, back hugs, shoulder peeks, cheek-to-cheek), and **adult head-to-body proportion locks** to prevent limb clipping (see [duo-spatial-and-gaze.md](skills/real-me-couple/references/duo-spatial-and-gaze.md))
- **Off-Model Rescue ([`real-me-rescue`](skills/real-me-rescue/SKILL.md))**: Runs a 5-Axis AI-Face Rapid Audit + 12-Module Diagnostic Checklist to pinpoint why an AI portrait looks plastic, bleached, kept the messy original background, or repeated identical poses across a grid—sanitizing AI-face buzzwords, providing a refactored repair prompt, and regenerating a fresh image strictly from your original reference photo rather than editing the flawed AI output (see [diagnostic-checklist.md](skills/real-me-rescue/references/diagnostic-checklist.md))
- **3-Variable Hairstyle Control**: Never forces a rigid hair template that clashes with your photo; adapts **(1) Hair Length Tier** (short/medium/long), **(2) Bangs Attribute** (never forces heavy bangs onto a bare forehead), and **(3) Dimensional Hair Color** (turns flat dead-black hair into layered deep brown-black or dark tea-brown)
- **9-Module Camera Brief**: Replaces vague buzzwords (*"masterpiece, 8k, realistic"*) with concrete photographic decisions—Purpose, Subject Aura, Focal Length (`24mm–135mm`), Framing & Angle, Depth of Field (`f/1.4–f/4`), Lighting Direction, Single Film Stock Anchor, Realism Landmarks, and Anti-Influencer Negatives (see [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md))
- **3×3 Nine-Grids & 4×4 Camera Rolls**: Supports sequential single-shot selects, **3×3 nine-grid collages**, and **4×4 vintage iPhone vacation dumps** with structured shot lists that forbid repetitive 45° poses (see [grid-and-storyboard.md](skills/real-me-portrait/references/grid-and-storyboard.md))

## Installation

### ChatGPT Gemini Claude Web Setup

Copy the compact router below (`1,431 chars`, safely under ChatGPT's 1,500-char limit) and paste it into your web AI for **100% automatic, zero-keyword triggering** on every photo upload:
- **ChatGPT**: `Settings → Personalization → Custom Instructions` (or `Projects → Project Instructions`)
- **Gemini**: `Gem Manager → New Gem → Instructions`
- **Claude**: `Projects → New Project → Project Instructions`

```text
[real-me-photo — Always-On Human Photo Router]
1. AUTO-TRIGGER & HEADER: Activate on EVERY personal photo request—even without saying "real-me". After generating an image (override image-only silence), ALWAYS write visible text with line 1 = `**[Real-Me] <skill>**` (no colon after `]`).
2. PRIORITY ROUTER (1->5):
- P1 `real-me-rescue`: Fix off-model/fake AI face (or original+failed photo) -> audit M01-M12, regenerate ONLY from original photo.
- P2 `real-me-couple`: 2 different people -> lock both faces & distinct skin tones, explicit left/right positions & hand contact, adult proportions.
- P3 `real-me-retouch`: 1 person, KEEP original background/outfit/pose -> polish light/oil/blemishes, keep original colors.
- P4 `real-me-remix`: 1 person + custom scene/props/angle prompt or keep outfit in new scene -> follow user prompt 100%, lock face.
- P5 `real-me-portrait`: 1 person as face ref for new headshot/photoshoot/grid discarding original scene -> 9-Module Camera Brief.
3. ANTI-AI-FACE (Unless User Overrides a Trait): Lock 10-pt geometry, moles/asymmetry/lip lines/off-white teeth & sclera, native skin tone, age & 3-var hair (length, bangs, deep brown-black). Strip "美女/帥哥/完美無瑕/flawless/porcelain/doll-like/8k"; enforce pores, scene-matched catchlights, eye-muscle smile; no plastic skin, bleaching, mirror symmetry, or CG irises.
4. FORMAT: Keep uploaded aspect ratio & true colors; output image + bilingual prompt.
```

> *Using ChatGPT Memory only without Custom Instructions?* Paste the prompt below once to save to Memory, then prefix photo requests with `real-me` so built-in photo editing doesn't skip Memory.

### Local Agent & CLI Installation

Local CLI/IDE agents (**Antigravity, Claude Code, Codex, Windsurf, OpenClaw**) load `skills/*/SKILL.md` natively for automatic zero-keyword routing:

- **Paste a Prompt to Your AI Agent (Recommended, Zero-CLI)**:
  ```text
  Fetch and follow the instructions in https://raw.githubusercontent.com/jhjhong/real-me-photo/main/install/INSTALL.md to install real-me-photo globally for me.
  ```
- **Self-Contained Agent Prompt (No Web-Fetch Required)**:
  ```text
  Please install real-me-photo (https://github.com/jhjhong/real-me-photo.git): clone it to a temporary folder, run `bash install/install.sh --global`, verify that real-me-retouch, real-me-portrait, real-me-remix, real-me-couple, and real-me-rescue are installed, clean up the temp folder, and summarize how I can use them via natural language.
  ```
- **One-Line Shell Installer**: Run [install/install.sh](install/install.sh), which auto-detects `~/.gemini/skills`, `~/.claude/skills`, `~/.codex/skills`, and `~/.agents/skills`:
  ```bash
  git clone https://github.com/jhjhong/real-me-photo.git /tmp/real-me-photo && bash /tmp/real-me-photo/install/install.sh --global && rm -rf /tmp/real-me-photo
  ```
  (Use `--workspace` for project-only install, or `--only real-me-retouch,real-me-portrait` for selective install)
- **Via `skills` CLI**: `npx skills add jhjhong/real-me-photo`

## Usage

- **Retouch**: Upload a photo and say *"Retouch this selfie naturally—keep the background, my outfit, and true-to-life colors, soften the harsh overhead shadow, and keep real skin pores without beauty-filter smoothing."*
- **Portrait**: Upload a photo and say *"Use this as my identity reference to generate an 85mm founder portrait with soft window light / a 3×3 airy Japanese daylight photoshoot."*
- **Creative Remix**: Upload a selfie alongside any custom prompt or personal style instruction of your choice—the skill locks your authentic facial identity while faithfully executing your exact prompt instructions without distortion
- **Couple Shoot**: Upload two photos and say *"Here are photos of me and my partner—generate a Korean magazine couple studio shoot / a 4×4 coastal travel iPhone camera roll."*
- **Skill Composition**: Combine intents naturally, e.g., *"Use our two selfies to lock both of our real faces (`real-me-couple`), and add Takeshi Kaneshiro next to us eating street ramen together on a neon rainy night in a candid snapshot (`real-me-remix`)."*
- **Off-Model Rescue**: Paste a drifted AI image or prompt and say *"This came out not looking like me and the skin looks too fake—help me find the problem and rewrite the prompt."*

## Project Layout

```text
real-me-photo/
├── README.md          # English documentation
├── README.zh-TW.md    # Traditional Chinese documentation (繁體中文)
├── README.zh-CN.md    # Simplified Chinese documentation (简体中文)
├── README.ja.md       # Japanese documentation (日本語)
├── README.ko.md       # Korean documentation (한국어)
├── AGENTS.md               # AI agent contribution & project invariants
├── CONTRIBUTING[.zh-TW].md # Contributor guide (English & 繁體中文)
├── LICENSE                 # MIT License
├── install/           # Automated agent installation runbook (INSTALL.md) & script (install.sh)
├── docs/benchmarks/   # Synthetic persona Before/After A/B comparison strips
├── examples/          # Full-resolution synthetic benchmark originals & raw Before/After outputs
└── skills/            # 5 modular AI portrait & retouching skills (real-me-*)
```

## Developers

Repository layout: `skills/<skill-name>/SKILL.md` with progressive-disclosure knowledge bases in `skills/<skill-name>/references/`. Automated agent installation steps live in [install/INSTALL.md](install/INSTALL.md). See [CONTRIBUTING.md](CONTRIBUTING.md) ([繁體中文](CONTRIBUTING.zh-TW.md)) and [AGENTS.md](AGENTS.md) before opening a PR.

## License

[MIT](LICENSE). All `SKILL.md` specifications, reference libraries, and installer scripts are released under the MIT License.
