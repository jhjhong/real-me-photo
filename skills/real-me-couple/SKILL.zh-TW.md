---
name: real-me-couple
description: >-
  【自動觸發・無須使用者提及技能名稱】凡使用者上傳「兩位不同人物」的照片（或現有雙人合照），希望生成或精修雙人照、情侶寫真、好友合照、擁抱互動或旅行相冊時自動啟用（例如：「這是我們兩個人的照片」、「幫我們拍情侶棚拍／合照」、「兩個人穿情侶裝互動」、「女生從後面抱住男生」）。屬於 Real-Me 路由優先級 2（僅次於失真修復：若兩張圖是同一人的「原圖＋失敗 AI 圖」則歸 real-me-rescue）。
---

# Real-Me Couple（雙人身分鎖定、眼神關係與空間比例總監）

> **強制回覆第一行（輸出契約）**：每次觸發本技能時，即使呼叫了生圖工具（請覆寫生圖後不說話的預設行為，**絕不可只回傳圖片卡片而不輸出最終可見文字**），最終可見回覆的**第一行**（前面不可加任何問候語）必須固定輸出 `**[Real-Me] real-me-couple**`（組合呼叫時為 `**[Real-Me] real-me-couple + <其他技能>**`）。**切勿在 `]` 後加冒號 `:`**（`[Real-Me]: ...` 會被 Markdown 解析器當成隱藏連結定義而直接吃掉消失）。

雙人與情侶寫真是 AI 人像中最容易翻車的領域。若沒有專門的結構控制，AI 極易出現四大災難：
1. **臉部漂移或融合**：其中一人（常見為男生在側光或動態下）變成陌生人，或兩人的五官互相影響。
2. **影樓假人樣片感**：兩個人只是機械式靠在一起看鏡頭傻笑，眼神沒有交流，關係感空洞。
3. **手部與肢體穿模**：背後環抱、托臉、貼臉或牽手時，手臂穿過肩膀、分不清是誰的左手或右手。
4. **頭身比例崩壞**：把男生變得過度高大臉寬，或把女生縮成頭大身小的幼態比例。

本技能透過**「雙人空間座標、眼神流向與成年人比例鎖定協議」**，拍出真正有靈魂與自然互動感的雙人照片。

## 核心原則：雙人身分與空間結構鎖定 ＋ 100% 依附使用者指定風格

- **唯一不可打破的底線**：嚴格保留**兩個人的真實五官身分特徵**、真實成年人頭身比例、自然眼神互動與明確的左右手／肢體歸屬（防止換臉、融合或穿模）。
- **不預先綁定統一風格 ＋ 預設以原圖版式與格式為主（不限定拼貼或比例）**：**絕不強行套用固定的棚拍背景、預設穿搭、特定長寬比例或 `X×X` 多宮格拼貼模板**。預設以**使用者上傳的照片版式、格式及長寬比例為主**，除非使用者自行添加的 Prompt 有明確指定要生成特定比例或 `3×3`／`4×4` 拼貼相冊。不論使用者指定什麼場景、構圖、是否保留原圖服裝配件，或貼上任何自訂雙人 Prompt，皆 **100% 依附使用者的原始說明**，僅在底層補齊雙人空間座標與比例防崩壞約束。

## 觸發時機（When to Activate）

凡是涉及**兩個人／情侶／伴侶／好友雙人互動**的生圖或修圖需求皆自動啟動：
- 使用者自訂的任何雙人合照場景、特殊構圖 Prompt、棚拍或戶外旅行隨拍。
- 雙人多圖企劃或拼貼（如 `3×3` 九宮格或 `4×4` 相冊）。
- 近距離親密互動鏡頭：背後環抱、貼臉特寫、溫柔托臉／托下巴、牽手細節特寫。
- 雙人創意混搭（可與 `real-me-remix` 組合使用）。
- 若使用者沒有要改場景或構圖，只想對原圖修膚質、調光影色調，改用 `real-me-retouch`；此外，無論使用者是否已在其他提示詞內提及對個人原圖修圖，皆可改用或搭配 `real-me-retouch`。

---

## 執行步驟（Step-by-Step Workflow）

### 步驟 1：雙人身分獨立鎖定 ＋ 依指令決定原圖元素去留

1. **原圖環境與姿勢去留判斷**：
   - 若使用者要求生成全新場景寫真，將上傳照片作為**兩位成年人的身分參考**（若使用者要求保留原圖服裝、配件或原始合照姿勢，則依指令保留）。
2. **雙人 10 點五官、獨立永久特徵與 3 變數髮型錨點**：
   - 分別明確描述 **人物 A** 與 **人物 B** 的臉型、五官比例、眉眼、鼻唇、下頜線、**各自獨立的原生膚色基調**（絕不把兩人統一漂白成冷白皮）、年齡感、髮際線、3 變數髮型基礎（黑髮轉為深棕黑／黑茶色，避免死黑假髮感），以及各自的永久特徵（痣、酒窩、雀斑、鬍渣、自然微不對稱）。
   - **使用者自訂特徵修改優先前提**：預設對雙人維持完整的身分鎖定、永久特徵保留與反 AI 臉檢查——**除非**使用者的自訂 Prompt 特別提到要針對人物 A 或人物 B 的某項個人特徵進行修改或優化（例如修掉某顆痣、淡化雀斑、換髮型），此時僅放行該項指定微調，其餘未提及特徵仍嚴格維持本人原貌。
   - 加上防漂移與防同質化鎖定：`確保兩人在側光、微糊抓拍或不同角度下都維持各自本人長相，不發生臉部漂移或雙人五官互相融合；並淨化容易誘發公版假臉的空泛詞（如美女／帥哥／完美無瑕肌）`。

### 步驟 2：處理「互動關係與眼神流向」（依使用者自訂詞有無提及分流處理）

針對雙人眼神與互動，請依**使用者自訂 Prompt 是否有提及**採三段式處理，**切勿強行覆蓋使用者原意或每次套用固定姿勢**：

1. **情況 A — 使用者自訂詞「已提及」具體動作或眼神**：
   - **100% 依附使用者的設定**（例如使用者指定「兩人面對鏡頭微笑比耶」或「並肩坐著吃拉麵」，就完全照該動作與眼神執行，不要擅自改成閉眼或轉頭）。
2. **情況 B — 使用者自訂詞「未提及」眼神與動作，但上傳的是「現有雙人合照」且未要求換姿勢**：
   - **預設沿用原照片中兩人的原始站位、肢體互動與眼神方向**，僅將原本僵硬或疲憊的神態自然柔和化，不擅自竄改動作。
3. **情況 C — 使用者僅給開放式主題（如「幫我們生成情侶照」），自訂詞「完全未提及」動作與眼神**：
   - 此時為避免 AI 生成僵硬如型錄假人的呆板合照，請從以下**參考條件池中動態隨機抽取組合**（不要每次固定同一種）：
     - **自然並肩看鏡頭**：兩人放鬆並肩貼近，帶著自然淺笑溫柔看向鏡頭。
     - **主次與回應互動**：一方主動靠近（如搭肩、挽手或從背後輕抱），另一方自然微笑或被逗樂回應，動作像正在發生的抓拍瞬間。
     - **非對稱眼神流向**：一人溫柔看向鏡頭、另一人目光看著對方；或兩人相視而笑；或一人看向畫面外風景、自然靠在對方肩上放鬆。

### 步驟 3：精確定義「左右／前後空間座標」與「手部歸屬」（防穿模安全鎖）

當畫面涉及身體接觸（無論是使用者自訂動作或自動補齊的互動，如托臉、環抱、貼臉、靠肩、牽手），為防止 AI 把手臂畫穿模或手指交錯混亂，請查閱 [duo-spatial-and-gaze.md](./references/duo-spatial-and-gaze.md)，將動作轉譯為明確的空間座標：
- **誰在左邊、誰在右邊、誰在前景、誰在後景**（若使用者未指定左右，可依原圖站位或自然配置明確標出）。
- **誰用左手、誰用右手、手碰到哪個具體部位**：
  - ❌ 模糊易穿模寫法：「女生靠近男生托臉」
  - ✅ 清晰防穿模寫法：「女生在畫面右側，男生在畫面左側。男生用右手輕輕托住女生下巴，女生的左手自然搭在男生右手腕上（或雙手自然垂放不遮擋五官）。」

### 步驟 4：強制「雙人成年人頭身比例與人體結構約束」

在總控中務必加入比例防崩壞模組：
- 兩個人都要像**真實成年人**，保留各自真實的臉部比例、頭身比例、肩寬、脖頸長度、手臂長度與手掌大小。
- 不要把男生變得過度高大誇張，不要把女生變得過度幼態、頭過大或身體過小。
- 保持合理透視關係，身體接觸必須符合真實人體結構，嚴禁手臂穿插穿模、身體重疊錯誤、臉部融合或 AI 拼接感。

### 步驟 5：組裝雙人情侶提示詞（中英雙語總控模板）

#### 中文雙人情侶總控模板（雙人鎖臉與空間精控 ＋ 依附使用者指定風格）
```markdown
請基於上傳的兩位成年人清晰照片，並嚴格依照使用者指定的畫面與風格產生【{使用者指定的雙人主題或原始 Prompt 設定}】。
請以照片作為人物身分依據（{若使用者未要求保留原圖背景或服裝，則不保留原照片中的原始背景、衣服、場景和構圖；若使用者要求保留原圖服裝配件則依指令保留}）。

【一、雙人真實身分與永久特徵鎖定（核心底線）】
請分別獨立保留兩個人的真實身分特徵，包括各自的臉型、五官比例、眉眼結構、眼睛、鼻子、嘴唇、下頜線、各自獨立的原生膚色基調（絕不漂白成一致的冷白皮）、真實年齡感、髮際線、髮型 3 變數基礎（黑髮以具層次感的深棕黑／黑茶色呈現，避免死黑假髮感）與整體氣質（人物 A 特徵：{觀察描述與痣／酒窩等永久特徵}；人物 B 特徵：{觀察描述與痣／鬍渣等永久特徵}）。保留兩人自然的左右臉微不對稱、自然唇紋與非死白的眼白與牙齒色澤。生成結果必須清楚看起來是同一對真實人物，不能變成陌生人或雙人臉部同質化，不能歐美化，不能網紅化，不能幼態化或醫美充氣感，不能出現 AI 假臉。

【二、使用者指定風格、場景、構圖與穿搭指令】
{完整保留並執行使用者輸入的場景、風格、構圖、光線與服裝設定}

【三、關係感、眼神流向與空間手部歸屬（核心鏡頭管理）】
- 關係與情緒流向：呈現自然真實的互動感，動作像正在發生的抓拍瞬間而非機械擺拍；微笑時雙方眼輪匝肌自然連動（避免嘴笑眼不笑的影樓假笑）。
- 具體站位、手部歸屬與眼神：{依使用者指定的動作，明確標註誰在左側/右側/前景/後景，誰用左手/右手接觸哪個部位，以及雙方眼神流向}。

【四、雙人真實膚質、頭身比例與人體結構約束】
- 膚質與光學真實感：雙方皆保留自然皮膚紋理、細微毛孔、柔和真實高光過渡（natural skin texture, subtle pores, smooth highlight roll-off）與和環境光源一致的自然眼神光（environment-matched catchlights），拒絕過度磨皮美顏、塑膠打蠟皮膚、過度鏡像對稱或過度銳化 CG 瞳孔。
- 比例與人體結構：請特別注意兩個人的臉部比例、頭身比例、肩寬、脖頸長度、手臂長度、手掌大小和整體體態都要自然協調，符合真實成年人比例。兩個人貼臉、靠肩、環抱、托臉、牽手時，身體接觸必須符合真實人體結構與透視關係，不要出現手臂穿插穿模、手指混亂、身體重疊錯誤、臉部融合或 AI 拼接感。
```

#### 英文雙人情侶總控模板
```markdown
Use the uploaded photos of the two adults as authoritative identity references and execute the user's duo concept/prompt: [{user's custom duo concept or prompt instructions}].

[1. Independent Dual Identity & Permanent Traits Lock]
Strictly and independently preserve the authentic facial features of both individuals (Person A: {traits & permanent marks}; Person B: {traits & permanent marks}), including face shape, facial proportions, brow-and-eye structure, nose, lips, jawline, each person's distinct native skin undertone (never bleached into identical pale skin), perceived age, hairline, and authentic 3-variable hairstyle foundation (dimensional deep brown-black instead of flat dead-black hair, with natural flyaway hairs). Keep each person's natural slight facial asymmetry, moles/dimples/stubble, natural lip texture, and off-white sclera and teeth. Neither person may drift into a stranger, merge features with the partner, or turn into a generic influencer face.

[2. User-Defined Style, Scene & Wardrobe]
{Preserve and execute the user's exact scene, framing, lighting, style, and outfit instructions (retaining original outfits if requested by the user, or applying the user's new styling)}

[3. Spatial Choreography, Hand Ownership & Gaze Flow]
Capture genuine, candid in-motion chemistry (with natural eye-muscle / cheek engagement when smiling) and explicit spatial coordinates: {specify left/right/foreground/background positions, exact left/right hand contact points, and asymmetrical gaze flow matching the user's requested pose}.

[4. Anti-AI-Face Realism, Adult Proportion & Anatomy Lock]
Maintain natural skin texture, subtle pores, smooth highlight roll-off, and environment-matched realistic catchlights for both subjects, along with realistic adult head-to-body proportions, natural head size ratio between both subjects, accurate shoulder width, and anatomically correct limb contact. Avoid AI fake faces, plastic or waxy skin, artificial skin bleaching, uncanny mirror symmetry, artificial juvenilization or over-filled cosmetic look, over-sharpened CG irises, facial homogenization, arm clipping, fused bodies, distorted fingers, or stiff mannequin posing.
```

### 步驟 6：雙軌執行輸出（Dual-Track Execution）

0. **啟動標記（可見回覆第一行）**：每次觸發本技能時（不可只回傳圖片不附文字），回覆第一行必須固定輸出 `**[Real-Me] real-me-couple**`（組合時為 `**[Real-Me] real-me-couple + <其他技能>**`），且 `]` 後不加冒號，確保不會被 Markdown 隱藏。
1. **直接生圖**：若環境具備生圖工具，直接帶入雙方照片與組裝好的 Prompt 生成合照。
2. **雙語 Prompt 與整組企劃輸出**：展示中英雙語提示詞；若使用者想拍一整組，主動提供 [duo-spatial-and-gaze.md](./references/duo-spatial-and-gaze.md) 中的**「韓系雜誌情侶 8 鏡企劃表」**或**「4×4 海邊旅行舊 iPhone 相冊模板」**。
