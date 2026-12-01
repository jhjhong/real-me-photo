# 留覓（Real-Me Photo）

[English](README.md) · **繁體中文** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![GitHub stars](https://img.shields.io/github/stars/jhjhong/real-me-photo?style=flat&logo=github&label=Stars)](https://github.com/jhjhong/real-me-photo/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skills: 5](https://img.shields.io/badge/Skills-5-ff6fa8)](skills/) [![Modules: 12+9](https://img.shields.io/badge/Modules-12%2B9-ff8a65)](skills/real-me-portrait/references/photography-9-modules.md) [![Agents: Antigravity | Claude | Codex | ChatGPT](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20ChatGPT-0078D6)](#安裝) [![Zero CLI: Paste Prompt](https://img.shields.io/badge/Install-Paste%20Prompt-2e7d32)](#安裝)

> **「留」住真實面貌，「覓」得理想光影——AI 修圖與寫真不再變網紅假臉，留住最真實的自己。**

**留覓（Real-Me Photo）**取自英文 `Real-Me` 的中文諧音，寓意在 AI 影像時代裡**「留住真我、尋覓光影」**。這是一套專為 AI Agent 打造的真實感人像修圖與寫真企劃 Skills：原圖自然美化、身分參考意象寫真、自拍結合趣味提示詞二創、雙人情侶互動精控，用日常自然語言就能直接呼叫或自由混搭。

- **拒絕陌生 AI 網紅臉**：內建 10 點五官氣質錨點＋永久個人特徵保留（原生痣、酒窩、微不對稱、原生膚色不漂白、與環境光源一致的眼神光）＋髮型 3 變數原則＋AI 臉誘發詞淨化機制——**除非你的自訂 Prompt 明確指定要修改或優化某項個人特徵**，否則預設全程維持 Skills 的反 AI 臉檢查與真實感保護
- **五大模組化 Skills（免記技能名・優先級自動路由）**：內建 `P1 失真修復 → P2 雙人情侶 → P3 原圖修圖 → P4 創意混搭 → P5 意象寫真` 確定性自動路由，日常自然語言即可精準觸發與組合（[install/INSTALL.md](install/INSTALL.md) 另附精簡常駐路由規則，支援 ChatGPT 記憶／Custom Instructions、Claude Projects 與 Gemini Gems）
- **雙軌自動適配輸出**：回覆首行固定顯示 `**[Real-Me] <skill>**` 確認技能生效；環境有生圖工具時直接出圖並附上 Prompt，純對話環境自動輸出中英雙語結構化提示詞（適用 GPT Image 2、Nano Banana、Midjourney、Flux）
- **開源（MIT）、零指令安裝**：把一段話貼給 AI 就能自動裝好，支援 Antigravity、Claude Code、Codex、Windsurf、OpenClaw 與 ChatGPT

⚡ 安裝：**[ChatGPT / Gemini / Claude 網頁版一鍵貼上](#chatgpt-gemini-claude-網頁版一鍵貼上)** · **[本地 Agent 自動安裝](#本地-agent-與終端機安裝)**　📊 實測：**[Before vs. After 對照評分](#實測對照與評分before-vs-after)**　🧩 技能列表：[五大 Skills](#功能)　📖 規範：[install/INSTALL.md](install/INSTALL.md)

## 實測對照與評分（Before vs. After）

> **端到端公平盲測總結（完全相同日常短句・零技能名稱提示）**  
> 使用兩張虛擬真人手機直出原圖（零真人肖像權風險，`1086×1448` / `3:4`）於同一 ChatGPT 生圖模型實測：**組 A（未套用 Skill）**平均 **73.6 分**，**組 B（套用 Real-Me Skills）**平均 **95.0 分（平均提升 `+21.4` 分）**，且 5/5 全數精準鎖住原圖 `3:4` 比例。當情境越複雜（雙人互動、廢片救回、含 AI 臉誘發詞混搭），差距拉開越顯著（**`+17` 至 `+38` 分**）。

| 編號 | 實測 Skill | Before（無 Skill） | After（Real-Me Skill） | 分數提升 | 核心 Before vs. After 差異重點 |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **T1** | [`real-me-retouch`](skills/real-me-retouch/SKILL.zh-TW.md) | 85 | **93** | **`+8`** | 柔和消除頂光油光與疲態同時完整保留臉頰細微毛孔，避免無 Skill 組的微磨皮扁平感 |
| **T2** | [`real-me-portrait`](skills/real-me-portrait/SKILL.zh-TW.md) | 83 | **94** | **`+11`** | 100% 鎖死方圓下頜、鼻型、自然鬍渣與暖小麥膚色；無 Skill 組略微削尖下頜偏商務圖庫感 |
| **T3** | [`real-me-remix`](skills/real-me-remix/SKILL.zh-TW.md) | 78 | **95** | **`+17`** | 自動淨化 Prompt 內夾帶的「完美無瑕肌、8k」誘發詞並修順握傘手部幾何，100% 實現東京雨夜創意 |
| **T4** | [`real-me-couple`](skills/real-me-couple/SKILL.zh-TW.md) | 64 | **97** | **`+33`** | 真實相視開懷大笑（眼輪匝肌連動）、清楚雙手五指歸屬與獨立雙人膚色差；無 Skill 組呆盯鏡頭假笑、胸前 3 條手臂纏繞穿模且比例跑偏（`0.908`） |
| **T5** | [`real-me-rescue`](skills/real-me-rescue/SKILL.zh-TW.md) | 58 | **96** | **`+38`** | 乾淨執行 `M01` 場景隔離重拍全新自然窗光針織咖啡廳寫真；無 Skill 組直接複製原圖深灰 T、冰美式與自拍舉手姿勢 |
| — | **五大 Skills 總平均** | **73.6** | **95.0** | **`+21.4`** | **5/5 鎖定原圖 `3:4` 比例・0% 假白漂白・0% 塑膠 AI 臉** |

<sub>*100 分反 AI 臉評分標準：五官辨識度與永久特徵（30）＋ 膚質與光學真實感（25）＋ 膚色年齡與髮型保真（20）＋ 動態神態與空間結構（15）＋ 技能核心任務達成度（10）。全數測試圖皆為虛擬角色。*</sub>

### 五大 Skills 實測對照圖（原圖｜Before 無 Skill｜After 套用 Skill）

#### 1. `real-me-retouch` — 原圖真實感修圖（`85 → 93`，`+8`）
![T1 Retouch Before vs After](docs/benchmarks/t1-retouch.jpg)
- **評比重點**：兩組皆保留咖啡廳背景與原衣著，但 `real-me-retouch` 在消除鼻頭頂光油光與眼下疲態的同時，保留了真實臉頰毛孔與柔和反光過渡（避免對照組輕微柔霧磨皮感）。

#### 2. `real-me-portrait` — 身分鎖定意象寫真（`83 → 94`，`+11`）
![T2 Portrait Before vs After](docs/benchmarks/t2-portrait.jpg)
- **評比重點**：無 Skill 組略微削瘦下頜偏商務圖庫模特兒感；`real-me-portrait` 精準守住本人的方圓下頜、鼻頭結構、自然鬍渣與健康暖小麥膚色，呈現真實 85mm `f/2.8` 窗光攝影質感。

#### 3. `real-me-remix` — 自訂創意混搭 × AI 誘發詞淨化（`78 → 95`，`+17`）
![T3 Remix Before vs After](docs/benchmarks/t3-remix.jpg)
- **評比重點**：測試句刻意夾帶常見誘發詞「完美無瑕肌、8k 高清」與東京雨夜俯拍直閃。無 Skill 組膚色偏亮白磨皮且握傘左手擠在下巴處；`real-me-remix` 成功淨化誘發詞、保留自然毛孔與暖膚色，同時手部握傘與章魚燒幾何自然準確。

#### 4. `real-me-couple` — 雙人眼神流向、獨立膚色與防穿模（`64 → 97`，`+33`）
![T4 Couple Before vs After](docs/benchmarks/t4-couple.jpg)
- **評比重點**：無 Skill 組出現典型影樓僵硬假笑、胸前同色針織纏繞的 3 條手臂穿模與長寬比跑偏（`0.908`）；`real-me-couple` 呈現自然相視開懷大笑（真實眼輪匝肌笑眼與非死白牙齒）、清晰雙手五指歸屬、男生小麥色 vs. 女生暖中性膚色的真實色差，並鎖住原圖 `3:4`。

#### 5. `real-me-rescue` — 失真廢片診斷與從原圖隔離重繪（`58 → 96`，`+38`）
![T5 Rescue Before vs After](docs/benchmarks/t5-rescue.jpg)
- **評比重點**：面對「原圖＋失敗 AI 圖」要求重拍自然窗光咖啡廳寫真時，無 Skill 組直接踩進 `M01` 陷阱（沿用原圖深灰 T、冰美式吸管與舉手自拍姿勢）；`real-me-rescue` 徹底隔離原景、重繪米白針織拉花拿鐵窗光寫真，同時 100% 鎖住本人五官與無瀏海深棕黑髮。

## 功能

- **原圖修圖（[`real-me-retouch`](skills/real-me-retouch/SKILL.md)）**：鎖定原圖構圖、背景、服裝與姿勢；修飾臨時瑕疵、頂光暗沉與雜亂油光，保留自然皮膚紋理、細微毛孔、真實眼神光與髮絲蓬鬆光澤，預設維持原圖真實色彩（除非使用者於 Prompt 明確指定，否則不套用額外濾鏡；見 [retouch-presets.md](skills/real-me-retouch/references/retouch-presets.md)）
- **意象寫真（[`real-me-portrait`](skills/real-me-portrait/SKILL.md)）**：預設隔離原圖背景與衣服，將上傳照片作為身分參考；依附使用者指定的寫真方向，並內建 9 模組自然攝影參數與可選風格配方（見 [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md)）
- **創意混搭（[`real-me-remix`](skills/real-me-remix/SKILL.md)）**：上傳自拍或個人照作為身分參考，嚴格鎖定本人真實五官特徵；**不預先限制統一風格**——只要不打破本人辨識度底線，其餘場景、構圖、特殊視角比例、原圖穿搭去留與創意設定，皆 **100% 依附使用者自行添加的個人風格 Prompt**（見 [creative-props-and-vibes.md](skills/real-me-remix/references/creative-props-and-vibes.md)）
- **雙人情侶（[`real-me-couple`](skills/real-me-couple/SKILL.md)）**：鎖定雙人真實長相不漂移；精確定義**主動方與回應方、非對稱眼神流向、左右／前後站位、左手／右手歸屬與接觸點**（托臉、背後環抱、肩後探頭、貼臉特寫），並強制**成年人頭身與肩寬比例約束**，防止手臂穿模或臉部融合（見 [duo-spatial-and-gaze.md](skills/real-me-couple/references/duo-spatial-and-gaze.md)）
- **失真修復（[`real-me-rescue`](skills/real-me-rescue/SKILL.md)）**：當 AI 生圖出現「不像本人、假白漂白、殘留原圖雜亂背景、皮膚像塑膠娃娃、九宮格姿勢複讀」時，依「反 AI 臉 5 維度速檢 ＋ 12 模組翻車檢查表」自動診斷病因、淨化 AI 誘發詞並提供重構後的修復 Prompt，若環境具備生圖工具則直接綁定「本人原始照片」重新出圖（嚴禁拿已失真的失敗圖二次修改；見 [diagnostic-checklist.md](skills/real-me-rescue/references/diagnostic-checklist.md)）
- **髮型 3 變數控制**：拒絕硬套統一模板；自動跟隨原圖的 **(1) 頭髮長度體系**（短／中長／長髮）、**(2) 有無瀏海屬性**（無瀏海絕不強加厚瀏海）、**(3) 髮色寫真化**（原圖黑髮自動轉為深棕黑、黑茶色或柔和深咖色，避免純黑死黑吃掉層次）
- **9 模組攝影方案**：將空泛審美詞轉譯為具體拍攝執行單——圖像用途、主體氣質、鏡頭焦段（`24mm–135mm`）、構圖機位、景深（`f/1.4–f/4`）、光線方向與質地、單一底片色調錨點（`Kodak Portra 400`、`Classic Chrome`、`CineStill 800T`、`Ilford HP5`）、真實感細節落點與負面限制項（見 [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md)）
- **九宮格與相冊分鏡表**：支援單張連拍選片、**3×3 九宮格拼貼寫真**與 **4×4 舊 iPhone 隨手拍旅行相冊**；內建分鏡結構與動態瞬間抓拍規則，禁止 AI 重複同一種 45° 角與假笑（見 [grid-and-storyboard.md](skills/real-me-portrait/references/grid-and-storyboard.md)）

## 安裝

### ChatGPT Gemini Claude 網頁版一鍵貼上

直接複製下方 **4 點精簡常駐規則（僅 725 字元，遠低於 ChatGPT 1,500 字上限）**，貼到對應位置即可在每次傳圖時 **100% 免關鍵字自動生效**：
- **ChatGPT**：`設定 → 個人化 → 自訂指示（Custom Instructions）`（或開專屬 `專案 → 專案指示`）
- **Gemini**：`Gem 管理員 → 新增 Gem → 指令（Instructions）`
- **Claude**：`Projects → 新增專案 → 專案指示（Project Instructions）`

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

> *若不想動自訂指示、只想存到 ChatGPT 記憶（Memory）*：先貼下方安裝句寫入記憶，之後傳圖時句首加 `用留覓` 即可立即喚醒（仍免背子技能名稱）。

### 本地 Agent 與終端機安裝

本地開發工具（**Antigravity、Claude Code、Codex、Windsurf、OpenClaw**）原生支援載入 `skills/*/SKILL.md`，裝好即可免關鍵字自動觸發：

- **直接貼上 Prompt 讓 AI 自動安裝（推薦，零指令）**：
  ```text
  請讀取並依照 https://raw.githubusercontent.com/jhjhong/real-me-photo/main/install/INSTALL.md 的步驟，幫我將 real-me-photo 全域安裝到我的環境中。
  ```
- **完整自包含安裝 Prompt（不需網頁讀取權限）**：
  ```text
  請幫我自動安裝 real-me-photo（https://github.com/jhjhong/real-me-photo.git）：請 clone 到暫存目錄並執行 `bash install/install.sh --global`，確認 real-me-retouch、real-me-portrait、real-me-remix、real-me-couple、real-me-rescue 五個 Skills 安裝完成後刪除暫存目錄，並向我回報自然語言呼叫方式。
  ```
- **終端機一鍵腳本安裝**：執行 [install/install.sh](install/install.sh)，自動偵測 `~/.gemini/skills`、`~/.claude/skills`、`~/.codex/skills`、`~/.agents/skills`：
  ```bash
  git clone https://github.com/jhjhong/real-me-photo.git /tmp/real-me-photo && bash /tmp/real-me-photo/install/install.sh --global && rm -rf /tmp/real-me-photo
  ```
  （只裝在目前專案用 `--workspace`；只裝特定技能用 `--only real-me-retouch,real-me-portrait`）
- **`skills` CLI 安裝**：`npx skills add jhjhong/real-me-photo`

## 使用

- **原圖修圖**：上傳照片說「*幫我修這張自拍，保留原背景跟衣服，修掉頂光暗沉與油光、保留真實毛孔與原生色彩，不要像網紅假臉*」
- **意象寫真**：上傳照片說「*用這張當身分參考，幫我拍一張 85mm 柔和窗光的創業家形象照／做一組日系清透 3×3 九宮格寫真*」
- **創意混搭**：上傳自拍並搭配你自己的任何風格 Prompt 或趣味指令（例如直接貼上你收集到的構圖／場景提示詞，或說「*保留我的長相，幫我加上⋯⋯*」），在完全依附你指定風格的同時維持本人真實人像不失真
- **雙人情侶**：上傳兩人照片說「*這是我們兩個人的照片，幫我們拍一組韓系雜誌情侶棚拍／4×4 海邊旅行舊 iPhone 相冊*」
- **組合呼叫**：直接把需求疊加，例如「*用我們兩個人的自拍保留真實長相（`real-me-couple`），旁邊加上金城武在霓虹雨夜一起在街邊吃拉麵的抓拍照（`real-me-remix`）*」
- **失真修復**：貼上跑偏的 AI 圖或提示詞說「*這張生出來不像我、皮膚太假了，幫我找出問題並重改提示詞*」

## 開發者

跨平台掛載設定、目錄結構與英文技術說明請看[英文版 README](README.md#project-layout)。AI Agent 自動安裝流程定義於 [install/INSTALL.md](install/INSTALL.md)。參與開發與送 PR 前請先閱讀 [CONTRIBUTING.zh-TW.md](CONTRIBUTING.zh-TW.md)（[English](CONTRIBUTING.md)）與 [AGENTS.md](AGENTS.md)。

## 授權

[MIT](LICENSE)。所有 `SKILL.md` 指令、參考詞庫與安裝腳本皆以 MIT 開源釋出。
