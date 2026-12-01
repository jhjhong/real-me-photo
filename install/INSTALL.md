# Automated Agent Installation Guide (`install/INSTALL.md`)

> **Instructions for AI Agents & Chat Assistants (Antigravity, Claude Code, Windsurf, Codex, OpenClaw, ChatGPT, Claude Web, Gemini, etc.):**  
> A human user has asked you to install `real-me-photo` (`https://github.com/jhjhong/real-me-photo`).  
> Check your environment type below (**Environment A: Local CLI/IDE Agent** vs. **Environment B: Web/App Chat AI such as ChatGPT**) and follow the matching procedure automatically.

---

## Environment A: Local CLI / IDE Agents (With Terminal & Filesystem Access)

*(Applies to: Antigravity, Claude Code, Windsurf, Codex, OpenClaw)*

### Step A1: Determine Scope & Target Directory

1. **Scope**:
   - Default to **Global Installation** unless the user specifically asked to install into the **current project/workspace only**.
2. **Detect Target Directory**:
   - **Gemini CLI / Antigravity**: Global `~/.gemini/skills/` (and `~/.gemini/config/skills/` for Antigravity) | Workspace `.agents/skills/`
   - **Claude Code**: Global `~/.claude/skills/` | Workspace `.claude/skills/`
   - **OpenAI Codex**: Global `~/.codex/skills/` | Workspace `.agents/skills/`
   - **Windsurf / OpenClaw / Universal Agent Skills**: Global `~/.agents/skills/` | Workspace `.agents/skills/`

### Step A2: Execute Automated Installation

#### Option 1: Using the Built-In Installer Script (Recommended)
If the repository is already cloned locally, run:
```bash
bash install/install.sh
```
If installing from GitHub remotely, clone into a temporary directory and run the installer:
```bash
REPO_URL="${REAL_ME_REPO_URL:-https://github.com/jhjhong/real-me-photo.git}"
TMP_DIR="$(mktemp -d)"
git clone --depth 1 "$REPO_URL" "$TMP_DIR/real-me-photo"
bash "$TMP_DIR/real-me-photo/install/install.sh" --global
rm -rf "$TMP_DIR"
```
*(If the user requested workspace-only installation, replace `--global` with `--workspace`.)*

#### Option 2: Using `npx skills` CLI
```bash
npx -y skills add https://github.com/jhjhong/real-me-photo
```

#### Option 3: Direct File Copy (Fallback)
Copy `skills/real-me-retouch`, `skills/real-me-portrait`, `skills/real-me-remix`, `skills/real-me-couple`, and `skills/real-me-rescue` into the target skills directory.

---

## Environment B: Web / App Chat AIs Without Local Filesystem (ChatGPT Free/Plus, Claude Web, Gemini Web)

If you are running in a web or mobile chat environment (such as **ChatGPT**) where you cannot write files to `~/.gemini` or `~/.claude` on the user's local disk:

1. **Save the Compact Always-On Router to Long-Term Memory (If Memory Tool / `bio` Is Available)**:
   - **CRITICAL (Prevent Memory Compression Loss)**: Do NOT summarize `real-me-photo` into a vague one-liner like *"user uses real-me-photo for retouching"*. Store the **exact compact Always-On Trigger & Priority 1→5 Routing rules** below into persistent memory so you **automatically** activate on EVERY future human-photo request even when the user never mentions `"real-me"` or any skill name!
2. **Activate in Current Session & On-Demand URL Fetching**:
   - Keep the rules active immediately in this conversation. Whenever a human-photo task triggers a specific skill and you need detailed reference tables, fetch the corresponding raw markdown file on demand:
     - `https://raw.githubusercontent.com/jhjhong/real-me-photo/main/skills/real-me-retouch/SKILL.md`
     - `https://raw.githubusercontent.com/jhjhong/real-me-photo/main/skills/real-me-portrait/SKILL.md`
     - `https://raw.githubusercontent.com/jhjhong/real-me-photo/main/skills/real-me-remix/SKILL.md`
     - `https://raw.githubusercontent.com/jhjhong/real-me-photo/main/skills/real-me-couple/SKILL.md`
     - `https://raw.githubusercontent.com/jhjhong/real-me-photo/main/skills/real-me-rescue/SKILL.md`

### Compact Always-On Memory Payload (Fits ChatGPT's 1,500-Char Custom Instructions Limit!)

#### English Version (`1,431 chars`)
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

#### 繁體中文版（`725 字元`，直接貼進 ChatGPT「設定 → 個人化 → 自訂指示」不截斷）
```text
[real-me-photo — 留覓常駐人像自動路由規則]
1. 自動觸發與首行標記：凡涉及真人照片修圖、寫真、創意生圖、雙人合照或廢片修復，即使未提「real-me」或「留覓」也自動啟動；生圖後務必覆寫靜音預設，輸出可見文字且第一行固定為 `**[Real-Me] <skill>**`（`]` 後不加冒號）。
2. 優先級路由（依序 1→5）：
- P1 `real-me-rescue`：抱怨不像本人／太假，或傳原圖＋失敗 AI 圖→依 M01–M12 診斷並「只用原圖」重繪。
- P2 `real-me-couple`：兩位不同人物合照→各自獨立鎖臉與原生膚色差、明定左右站位與左右手歸屬、成年人頭身比。
- P3 `real-me-retouch`：單人且保留原背景／衣服／姿勢→修飾光影油光與臨時瑕疵、保留原圖真實色彩。
- P4 `real-me-remix`：單人＋自訂場景／道具／視角描述，或留原衣換新背景→100% 依使用者創意並鎖臉防失真。
- P5 `real-me-portrait`：單人當臉部參考、拋棄原背景與衣服拍形象照／寫真／九宮格→套用 9 模組攝影參數。
3. 反 AI 臉底線（除非使用者自訂詞明確指定修改某特徵）：鎖定 10 點五官骨相、永久特徵（痣／微不對稱／唇紋／非死白牙齒眼白）、原生膚色、真實年齡與髮型 3 變數（長度、有無瀏海、深棕黑非死黑）。自動淨化「美女／帥哥／完美無瑕／磨皮／8k」；強制保留自然毛孔、與環境一致眼神光、微笑眼輪匝肌連動；禁塑膠肌、假白漂白、鏡像對稱與 CG 銳化瞳孔。
4. 版式與輸出：預設維持原圖長寬比與真實色彩（不擅加濾鏡或拼貼），出圖並附中英簡明 Prompt。
```

---

## Final Step: Confirm Installation to the User

Reply to the user in their preferred language confirming that **`real-me-photo`** is now installed and ready (via local skill files for Environment A, or via Memory/Session activation for Environment B), and briefly note:
- **Zero-Keyword Auto-Activation**: You do **NOT** need to remember or type any skill name—just upload a photo and speak naturally, and the AI will automatically route via Priority `1 → 5` and start its visible reply with `**[Real-Me] <skill-name>**`:
  1. **`real-me-rescue`**: Diagnose and regenerate off-model/fake AI portraits from your original photo.
  2. **`real-me-couple`**: Two-person / couple portraits with independent skin tones, gaze flow, hand ownership & proportion locks.
  3. **`real-me-retouch`**: Natural in-place photo retouching preserving original scene, outfit, and true-to-life colors.
  4. **`real-me-remix`**: Identity-locked creative mashups & custom prompt execution (including selective outfit retention).
  5. **`real-me-portrait`**: Identity-locked editorial, headshot & concept photoshoots (single shots, `3×3` nine-grids, `4×4` albums).
- **Web AI Reliability Tip (Environment B Only — IMPORTANT for ChatGPT / Claude Web / Gemini Web)**:
  - Because Web chat Memory (`bio`) has lower priority than built-in image-editing routers, ChatGPT Web may occasionally bypass Memory on direct photo-upload turns and run native image editing instead.
  - **Best Setup (100% Automatic, Zero Keywords)**: Output the **4-point Compact Always-On Memory Payload** block in your confirmation reply so the user can 1-click copy & paste it into **ChatGPT Custom Instructions (`Settings → Personalization → Custom Instructions`)**, **ChatGPT Project Instructions**, **Claude Project Instructions**, or a **Gemini Gem**.
  - **Memory-Only Fallback (Without Custom Instructions)**: Tell the user that if they rely purely on ChatGPT Memory without Custom Instructions, simply adding **`用留覓`** or **`real-me`** at the start of a photo request (e.g., *"用留覓 幫我自然修一下這張自拍..."*) reliably wakes the saved rules while still auto-routing across all 5 skills—no need to memorize individual skill names!
