# Real-Me Photo（留覓）

[English](README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

[![GitHub stars](https://img.shields.io/github/stars/jhjhong/real-me-photo?style=flat&logo=github&label=Stars)](https://github.com/jhjhong/real-me-photo/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skills: 5](https://img.shields.io/badge/Skills-5-ff6fa8)](skills/) [![Modules: 12+9](https://img.shields.io/badge/Modules-12%2B9-ff8a65)](skills/real-me-portrait/references/photography-9-modules.md) [![Agents: Antigravity | Claude | Codex | ChatGPT](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20ChatGPT-0078D6)](#インストール) [![Zero CLI: Paste Prompt](https://img.shields.io/badge/Install-Paste%20Prompt-2e7d32)](#インストール)

> **AIレタッチで「量産型の別人顔」になるのを防ぎ、ありのままの自分をすべてのフレームに残す。**

AIエージェント向けに設計された、本人の顔立ちを厳密に保持するリアル志向のポートレートレタッチ＆撮影ディレクションSkillsスイートです。元写真の自然な補正、本人確認用の参照写真を使ったコンセプト撮影、自撮りと自由なプロンプトのクリエイティブ合成、カップル写真の視線・空間演出まで、日常の自然言語で呼び出し・組み合わせが可能です。

- **量産型AI顔を徹底排除**：10項目の顔立ちアンカー＋固有の永久特徴保持（ほくろ・えくぼ・自然な微非対称・白浮きさせない本来の肌色・環境光と一致するキャッチライト）＋ヘアスタイル3変数ルール＋AI顔誘発ワード浄化を内蔵——**カスタムプロンプトで特定の個人特徴の修正・最適化を明示しない限り**、デフォルトでSkillsの反AI顔チェックと本人らしさ保護を維持します
- **5つのモジュール式Skills（スキル名不要・優先度自動ルーティング）**：`P1 レスキュー → P2 カップル → P3 レタッチ → P4 リミックス → P5 ポートレート` の確定的な優先度ルーティングを内蔵し、スキル名を覚えなくても日常の自然言語で正確に自動起動＆組み合わせ可能（[install/INSTALL.md](install/INSTALL.md) には ChatGPT Memory／Custom Instructions・Claude Projects・Gemini Gems 用の常駐コンパクトルールも収録）
- **デュアルトラック出力**：回答の1行目に `**[Real-Me] <skill>**` を表示して稼働を明示。画像生成ツールがある環境では直接画像を生成しつつ、GPT Image 2、Nano Banana、Midjourney、Flux向けの構造化プロンプトを併記
- **オープンソース（MIT）・コマンド不要インストール**：1行の文章をAIに貼り付けるだけで、Antigravity、Claude Code、Codex、Windsurf、OpenClaw、ChatGPTに自動導入

⚡ 導入：**[ChatGPT / Gemini / Claude Web 版ワンクリック設定](#chatgpt-gemini-claude-web-版ワンクリック設定)** · **[ローカル Agent 導入](#ローカル-agent--cli-インストール)**　📊 比較：**[Before vs. After 実測スコア](#before--after-実測ベンチマーク)**　🧩 一覧：[5つのSkills](#機能)　📖 仕様：[install/INSTALL.md](install/INSTALL.md)

## Before & After 実測ベンチマーク

> **エンドツーエンド公平A/Bテスト総括（同一の日常プロンプト・スキル名指定なし）**  
> 肖像権リスクゼロの仮想スマホ素撮り原画2枚（`1086×1448` / `3:4`）を同一のChatGPT画像モデルで比較検証：**グループA（スキルなし）**平均 **73.6点** に対し、**グループB（Real-Me Skills）**は平均 **95.0点（平均 `+21.4` 点向上）**・全5種で元の `3:4` 比率を完全維持。カップル構図・別人化レスキュー・誇張ワード混入など高難度になるほど差が開きます（**`+17`〜`+38` 点**）。

| # | テスト対象 Skill | Before（スキルなし） | After（Real-Me Skill） | スコア差 | Before vs. After の決定的違い |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **T1** | [`real-me-retouch`](skills/real-me-retouch/SKILL.md) | 85 | **93** | **`+8`** | テカリと目元の疲れを自然に整えつつ頬の微細な毛穴を保持（対照群の平坦な美肌ぼかしを回避） |
| **T2** | [`real-me-portrait`](skills/real-me-portrait/SKILL.md) | 83 | **94** | **`+11`** | 輪郭幅・鼻筋・うっすら無精髭・健康的な小麦肌を完全保持（対照群は顎が細まりストック素材調に） |
| **T3** | [`real-me-remix`](skills/real-me-remix/SKILL.md) | 78 | **95** | **`+17`** | 意図的に混ぜた「完璧無瑕肌・8k」を自動浄化し傘の持ち手構造も修正しつつ東京雨夜の演出を100%再現 |
| **T4** | [`real-me-couple`](skills/real-me-couple/SKILL.md) | 64 | **97** | **`+33`** | 自然に見つめ合う本物の笑顔・5本指の明確な配置・2人本来の肌色差を再現（対照群は硬いカメラ目線・胸前の腕3本絡み・比率崩れ `0.908`） |
| **T5** | [`real-me-rescue`](skills/real-me-rescue/SKILL.md) | 58 | **96** | **`+38`** | `M01` 背景分離で全く新しい窓光カフェ写眞を再生成（対照群は元のグレーT・アイスコーヒー・自撮り腕をそのまま複写） |
| — | **5 Skills 平均** | **73.6** | **95.0** | **`+21.4`** | **5/5 で元の `3:4` 比率維持・白浮き漂白 0%・プラスチックAI顔 0%** |

<sub>*100点満点評価基準：顔立ち識別性・固有特徴（30）＋ 肌質感・光学リアリティ（25）＋ 肌色・年齢・髪型保持（20）＋ 表情・空間人体構造（15）＋ タスク達成度（10）。検証画像はすべて仮想ペルソナです。*</sub>

### 5大 Skills ビジュアル比較（原画｜Before スキルなし｜After Real-Me Skill）

#### 1. `real-me-retouch` — 元写真リアルレタッチ（`85 → 93`, `+8`）
![T1 Retouch Before vs After](docs/benchmarks/t1-retouch.jpg)
- **比較ポイント**：背景・服装は双方維持しつつ、`real-me-retouch` は鼻のテカリと疲れ影だけを抑え、頬の微細な毛穴と自然なハイライト階調を保っています。

#### 2. `real-me-portrait` — 顔立ちロック・コンセプト写眞（`83 → 94`, `+11`）
![T2 Portrait Before vs After](docs/benchmarks/t2-portrait.jpg)
- **比較ポイント**：スキルなしは顎がややシャープになり素材写真風へ寄る一方、`real-me-portrait` は元の骨格幅・無精髭・暖色小麦肌を85mm `f/2.8` の自然な窓光で忠実に再現しています。

#### 3. `real-me-remix` — カスタム演出 × AI顔誘発ワード浄化（`78 → 95`, `+17`）
![T3 Remix Before vs After](docs/benchmarks/t3-remix.jpg)
- **比較ポイント**：「完璧無瑕肌・8k」を混ぜた東京雨夜プロンプトに対し、スキルなしは肌が白浮き平滑化し傘の持ち手も顎下に詰まりましたが、`real-me-remix` は誘発ワードを浄化し自然な毛穴と傘・たこ焼きの自然な手の構造を実現しました。

#### 4. `real-me-couple` — カップル視線・独立肌色・腕貫通防止（`64 → 97`, `+33`）
![T4 Couple Before vs After](docs/benchmarks/t4-couple.jpg)
- **比較ポイント**：スキルなしは硬い正面笑顔・胸前の3本腕絡み・比率崩れ（`0.908`）が発生。`real-me-couple` は目尻まで自然に笑う本物の掛け合い、男女それぞれの肌色差、破綻のない5本指配置と `3:4` 比率を完璧に両立しました。

#### 5. `real-me-rescue` — 別人化診断＆元写真からの背景分離再生成（`58 → 96`, `+38`）
![T5 Rescue Before vs After](docs/benchmarks/t5-rescue.jpg)
- **比較ポイント**：元写真＋失敗AI画像から新しい窓光カフェ写眞を再生成する課題で、スキルなしは元のグレーT・ストロー付きアイスコーヒー・自撮り腕をそのまま複写（`M01` 失敗）。`real-me-rescue` は背景と服を完全に一新しつつ本人の顔立ちと前髪なしヘアを100%復元しました。

## 機能

- **元写真レタッチ（[`real-me-retouch`](skills/real-me-retouch/SKILL.md)）**：元の構図・背景・服装・ポーズを固定したまま、室内頂光による影や一時的な肌荒れ、テカリを自然に補正。肌のキメ・微細な毛穴・瞳のキャッチライト・髪の空気感を残し、デフォルトで元写真の自然な色味を維持します（プロンプトで明示しない限り、勝手なフィルターは適用しません。詳細は [retouch-presets.md](skills/real-me-retouch/references/retouch-presets.md)）
- **コンセプト＆エディトリアル写眞（[`real-me-portrait`](skills/real-me-portrait/SKILL.md)）**：アップロードした写真を「本人の顔立ち参照用」としてのみ使用し、元の背景や服装を分離。希望の撮影コンセプトに従い、9モジュール撮影設計で自然なポートレートを生成します（詳細は [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md)）
- **クリエイティブリミックス（[`real-me-remix`](skills/real-me-remix/SKILL.md)）**：自撮りや個人写真から本人の顔の特徴を厳密にロック。**画一的なスタイル制限を設けず**、本人の識別性を損なわない限り、シーン・構図・特殊アングル・元の服装の維持や小道具などの設定は **100%ユーザーのカスタムプロンプトに従います**（詳細は [creative-props-and-vibes.md](skills/real-me-remix/references/creative-props-and-vibes.md)）
- **カップル＆ペア撮影ディレクター（[`real-me-couple`](skills/real-me-couple/SKILL.md)）**：2人の本当の顔立ちを崩さずロック。**主導側と応答側の関係性、非対称な視線の流れ、左右・前後の立ち位置、左手・右手の接触ポイント**（顎添え・バックハグ・肩越し・頬寄せ）、さらに**大人の頭身・肩幅バランス**を厳密に制御し、腕の貫通や顔の同質化を防ぎます（詳細は [duo-spatial-and-gaze.md](skills/real-me-couple/references/duo-spatial-and-gaze.md)）
- **別人化診断＆レスキュー（[`real-me-rescue`](skills/real-me-rescue/SKILL.md)）**：「自分に似ていない」「白浮き漂白」「元の散らかった背景が残る」「肌がプラスチック人形みたい」「9分割グリッドで同じポーズばかり繰り返す」といった失敗を、反AI顔5軸クイック診断＋12モジュール診断基準（`M01–M12`）＋オープン診断で特定。AI顔誘発ワードを浄化した改善プロンプトを出力し、必ず「元の本人写真」をベースに再生成します（失敗したAI画像の二次編集は行いません。詳細は [diagnostic-checklist.md](skills/real-me-rescue/references/diagnostic-checklist.md)）
- **ヘアスタイル3変数コントロール**：元の写真と矛盾する髪型テンプレートを押し付けません。**(1) 髪の長さ**（ショート／ミディアム／ロング）、**(2) 前髪の有無**（おでこを出した写真に重い前髪を強制しない）、**(3) 黒髪の立体感**（ベタ塗りの真っ黒な髪を避け、透明感のあるダークブラウンブラックや黒茶色に変換）を自動適用します
- **9モジュールカメラ設計**：抽象的な美辞麗句（*"masterpiece, 8k"* など）を具体的な撮影パラメータに変換——用途、被写体の雰囲気、焦点距離（`24mm–135mm`）、構図とアングル、被写界深度（`f/1.4–f/4`）、光の方向と質、単一フィルムトーン（`Kodak Portra 400`、`Classic Chrome`、`CineStill 800T`、`Ilford HP5`）、リアリズム要素、ネガティブ制約（詳細は [photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md)）
- **3×3 9分割グリッド＆4×4 カメラロール**：単発カットの連番セレクト、**3×3 9分割コラージュ写眞**、**4×4 旧型iPhone風旅行スナップアルバム**に対応。45°角の同じ笑顔の繰り返しを禁止する絵コンテ構造を内蔵しています（詳細は [grid-and-storyboard.md](skills/real-me-portrait/references/grid-and-storyboard.md)）

## インストール

### ChatGPT Gemini Claude Web 版ワンクリック設定

下の **コンパクト常駐ルール（702文字・ChatGPT 1,500文字制限内）** をコピーして貼り付けるだけで、写真をアップするたびに **100% キーワード不要で自動起動** します：
- **ChatGPT**：`設定 → パーソナライズ → カスタム指示（Custom Instructions）`（または `プロジェクト → プロジェクト指示`）
- **Gemini**：`Gem マネージャー → 新しい Gem → カスタム指示（Instructions）`
- **Claude**：`Projects → 新規プロジェクト → プロジェクト指示（Project Instructions）`

```text
[real-me-photo — 常駐ポートレート自動ルーター]
1. 自動起動＆先頭ヘッダー：人物写真のレタッチ・写眞・合成・カップル・別人化修正の依頼時は「real-me」未言及でも自動起動。画像生成後も必ず可視テキストを返し、1行目に `**[Real-Me] <skill>**`（`]` 後にコロン不要）を表示。
2. 優先度ルーティング（1→5）：
- P1 `real-me-rescue`：別人化・不自然なAI画像の診断修正→M01–M12で点検し必ず「元の本人写真」から再生成。
- P2 `real-me-couple`：2人の写真→各自の顔と肌色差を独立ロック、左右配置と両手接触点・大人比率を明記。
- P3 `real-me-retouch`：1人・元背景と服装維持→テカリ・影・一時的肌荒れのみ補正し自然な色味を維持。
- P4 `real-me-remix`：1人＋独自シーン／小道具／視点指定や元服維持の新背景→指示に100%従いつつ顔を維持。
- P5 `real-me-portrait`：1人の顔参照で背景・服を刷新する新規写眞／グリッド→9モジュール撮影設計を適用。
3. 反AI顔基準（明示的な修正指定がない限り適用）：10項目の骨格、ほくろ・微非対称・唇の縦ジワ・自然な歯と白目、本来の肌色・年齢、髪3変数（長さ・前髪有無・深茶黒）を保持。「美女／完璧無瑕／8k」等を浄化し、毛穴・環境一致キャッチライト・目尻の自然な笑みを維持。プラスチック肌・白浮き漂白・鏡面対称・CG瞳を禁止。
4. 出力：元比率と自然な色味を既定とし、画像＋日英/中英プロンプトを提示。
```

> *Custom Instructions を使わず ChatGPT Memory のみで運用する場合*：下のインストール用プロンプトで Memory に保存したうえ、写真依頼の文頭に `real-me` を付けると確実に起動します。

### ローカル Agent & CLI インストール

ローカル環境（**Antigravity・Claude Code・Codex・Windsurf・OpenClaw**）は `skills/*/SKILL.md` をネイティブ読込するため、導入後そのままキーワード不要で自動起動します：

- **AIにプロンプトを貼って自動インストール（推奨・コマンド不要）**：
  ```text
  https://raw.githubusercontent.com/jhjhong/real-me-photo/main/install/INSTALL.md の手順を読み取り、real-me-photo を私の環境にグローバルインストールしてください。
  ```
- **自己完結型インストールプロンプト（Web取得権限不要）**：
  ```text
  real-me-photo（https://github.com/jhjhong/real-me-photo.git）をインストールしてください：一時フォルダに clone して `bash install/install.sh --global` を実行し、real-me-retouch、real-me-portrait、real-me-remix、real-me-couple、real-me-rescue の5つのSkillsが導入されたことを確認後、一時フォルダを削除して自然言語での使い方を教えてください。
  ```
- **ワンライン・シェルインストーラー**：[install/install.sh](install/install.sh) を実行すると、`~/.gemini/skills`、`~/.claude/skills`、`~/.codex/skills`、`~/.agents/skills` を自動検出します：
  ```bash
  git clone https://github.com/jhjhong/real-me-photo.git /tmp/real-me-photo && bash /tmp/real-me-photo/install/install.sh --global && rm -rf /tmp/real-me-photo
  ```
  （現在のプロジェクトのみは `--workspace`、特定スキルのみは `--only real-me-retouch,real-me-portrait`）
- **`skills` CLI での導入**：`npx skills add jhjhong/real-me-photo`

## 使い方

- **元写真レタッチ**：写真をアップロードして「*この自撮りを自然にレタッチして。背景と服と元の色味は変えずに、上からの強い影とテカリを抑えて、毛穴の質感は残して*」
- **コンセプト写眞**：写真をアップロードして「*この写真を顔立ちの参考にして、85mmの柔らかい窓光で起業家プロフィール写真を撮って／透明感のある3×3の9分割ポートレートを作って*」
- **クリエイティブリミックス**：自撮りと一緒に自分の好きなスタイルプロンプトやアイデアを送信——本人の顔立ちを維持したまま、指定した構図や世界観を忠実に再現します
- **カップル写眞**：2人の写真をアップロードして「*私たち2人の写真を使って、韓国マガジン風のカップルスタジオ写真／4×4の海辺旅行iPhoneスナップアルバムを作って*」
- **スキルの組み合わせ**：複数の意図を自然に重ねることも可能です（例：「*2人の自撮りで本当の顔立ちを固定しつつ（`real-me-couple`）、雨のネオン街の屋台で金城武と一緒にラーメンを食べているスナップ写真にして（`real-me-remix`）*」）
- **別人化レスキュー**：崩れたAI画像やプロンプトを貼って「*これだと自分に似ていないし肌が作り物っぽいから、原因を診断してプロンプトを書き直して*」

## 開発者向け

ディレクトリ構成や技術仕様の詳細は[英語版 README](README.md#project-layout) を参照してください。AIエージェントの自動インストール仕様は [install/INSTALL.md](install/INSTALL.md) に定義されています。コントリビュートや PR の前に [CONTRIBUTING.md](CONTRIBUTING.md)（[繁體中文](CONTRIBUTING.zh-TW.md)）および [AGENTS.md](AGENTS.md) をご覧ください。

## ライセンス

[MIT](LICENSE)。すべての `SKILL.md` 仕様、リファレンス辞書、インストールスクリプトは MIT ライセンスで公開されています。
