# Real-Me Photo（留覓）

[English](README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

[![GitHub stars](https://img.shields.io/github/stars/jhjhong/real-me-photo?style=flat&logo=github&label=Stars)](https://github.com/jhjhong/real-me-photo/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skills: 5](https://img.shields.io/badge/Skills-5-ff6fa8)](skills/) [![Modules: 12+9](https://img.shields.io/badge/Modules-12%2B9-ff8a65)](skills/real-me-portrait/references/photography-9-modules.md) [![Agents: Antigravity | Claude | Codex | ChatGPT](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20ChatGPT-0078D6)](#설치) [![Zero CLI: Paste Prompt](https://img.shields.io/badge/Install-Paste%20Prompt-2e7d32)](#설치)

> **AI 보정으로 똑같은 인플루언서 가짜 얼굴이 되는 것을 멈추고, 모든 프레임에 진짜 나를 남기세요.**

AI 에이전트를 위해 설계된 실제 인물 정체성 고정(Identity-Locked) 사진 보정 및 화보 디렉팅 Skills 스위트입니다. 원본 사진의 자연스러운 보정, 얼굴 참조 기반의 콘셉트 화보, 셀카와 자유 프롬프트를 결합한 크리에이티브 리믹스, 커플 화보의 시선·공간 연출까지 일상적인 자연어로 바로 호출하거나 자유롭게 조합할 수 있습니다.

- **가짜 AI 인플루언서 얼굴 철저 방지**: 10대 이목구비·분위기 앵커 + 영구 개인 특징 보존(점·보조개·자연스러운 미세 비대칭·인위적 표백 없는 원래 피부톤·환경광과 일치하는 캐치라이트) + 헤어스타일 3변수 원칙 + AI 얼굴 유발 키워드 정화 내장——**사용자 커스텀 프롬프트에서 특정 개인 특징의 수정·최적화를 명시하지 않는 한**, 기본적으로 Skills의 반 AI 얼굴 점검과 원본 정체성 보호를 유지합니다
- **5가지 모듈형 Skills (스킬명 암기 불필요 · 우선순위 자동 라우팅)**: `P1 왜곡 복구 → P2 커플 → P3 원본 보정 → P4 리믹스 → P5 콘셉트 화보`의 결정적 우선순위 자동 라우팅을 내장해 스킬 이름을 말하지 않아도 일상 자연어로 정확히 자동 호출·조합 가능 ([install/INSTALL.md](install/INSTALL.md)에 ChatGPT Memory/Custom Instructions, Claude Projects, Gemini Gems용 상시 경량 라우터 수록)
- **듀얼 트랙 자동 출력**: 응답 첫 줄에 `**[Real-Me] <skill>**`을 표시해 스킬 활성화를 즉시 확인. 이미지 생성 도구가 있는 환경에서는 즉시 이미지를 생성하고, GPT Image 2, Nano Banana, Midjourney, Flux용 구조화 프롬프트를 함께 제공
- **오픈소스(MIT), 무명령어 설치**: 문장 한 줄만 AI에게 붙여넣으면 Antigravity, Claude Code, Codex, Windsurf, OpenClaw, ChatGPT에 자동 설치

⚡ 설치: **[ChatGPT / Gemini / Claude 웹 원클릭 설정](#chatgpt-gemini-claude-웹-원클릭-설정)** · **[로컬 Agent 설치](#로컬-agent-및-cli-설치)**　📊 실측: **[Before vs. After 비교 및 점수](#before--after-실측-벤치마크)**　🧩 목록: [5대 Skills](#기능)　📖 명세: [install/INSTALL.md](install/INSTALL.md)

## Before & After 실측 벤치마크

> **엔드투엔드 공정 A/B 블라인드 테스트 요약 (동일한 일상 자연어 문장 · 스킬명 미언급)**  
> 초상권 위험이 없는 가상 스마트폰 원본 인물 사진 2장(`1086×1448` / `3:4`)을 동일한 ChatGPT 이미지 모델에서 비교 테스트한 결과, **그룹 A(스킬 미적용)** 평균 **73.6점** 대비 **그룹 B(Real-Me Skills 적용)** 평균 **95.0점(평균 `+21.4`점 상승)** 및 5/5 전 항목 원본 `3:4` 비율 완벽 유지를 달성했습니다. 커플 포즈·왜곡 복구·과장 키워드 혼입 등 난도가 높을수록 격차가 크게 벌어집니다(**`+17` ~ `+38`점**).

| # | 테스트 Skill | Before (스킬 없음) | After (Real-Me Skill) | 점수 상승 | Before vs. After 핵심 차이 |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **T1** | [`real-me-retouch`](skills/real-me-retouch/SKILL.md) | 85 | **93** | **`+8`** | 번들거림과 눈 밑 피로만 자연스럽게 정리하면서 볼의 미세 모공을 그대로 유지 (대조군의 평면 보정 방지) |
| **T2** | [`real-me-portrait`](skills/real-me-portrait/SKILL.md) | 83 | **94** | **`+11`** | 본래의 사각 턱선·코 형태·옅은 수염·따뜻한 구릿빛 피부톤 100% 고정 (대조군은 턱이 갸름해지며 스톡 모델화) |
| **T3** | [`real-me-remix`](skills/real-me-remix/SKILL.md) | 78 | **95** | **`+17`** | 의도적으로 섞은 "무결점 피부·8k" 유발어를 자동 정화하고 우산 손잡이 구조까지 보정하며 도쿄 밤거리 연출 100% 구현 |
| **T4** | [`real-me-couple`](skills/real-me-couple/SKILL.md) | 64 | **97** | **`+33`** | 서로 마주 보는 진짜 웃음(눈가 근육 연동)·선명한 다섯 손가락 귀속·두 사람 고유의 피부톤 차이 보존 (대조군은 어색한 정면 응시·가슴 앞 팔 3개 엉킴·비율 이탈 `0.908`) |
| **T5** | [`real-me-rescue`](skills/real-me-rescue/SKILL.md) | 58 | **96** | **`+38`** | `M01` 배경 분리로 완전히 새로운 창가 니트 카페 화보 재생성 (대조군은 원본 회색 티셔츠·아이스커피·셀카 팔을 그대로 복사) |
| — | **5대 Skills 평균** | **73.6** | **95.0** | **`+21.4`** | **5/5 원본 `3:4` 비율 고정 · 인위적 백탁 0% · 플라스틱 AI 얼굴 0%** |

<sub>*100점 반 AI 얼굴 평가 기준: 이목구비 식별성·영구 특징(30) + 피부 결·광학 리얼리즘(25) + 피부톤·연령·헤어 보존(20) + 자연스러운 표정·공간 인체 구조(15) + 핵심 과제 수행도(10). 모든 비교 이미지는 가상 페르소나입니다.*</sub>

### 5대 Skills A/B 비교 갤러리 (원본 | Before 스킬 없음 | After Real-Me Skill)

#### 1. `real-me-retouch` — 원본 자연 보정 (`85 → 93`, `+8`)
![T1 Retouch Before vs After](docs/benchmarks/t1-retouch.jpg)
- **비교 포인트**: 두 결과 모두 원본 카페 배경과 의상을 유지하지만, `real-me-retouch`는 콧등 유분과 피로감만 걷어내고 실제 볼 모공과 부드러운 하이라이트 결을 살려 인위적 매트 보정감을 없앴습니다.

#### 2. `real-me-portrait` — 정체성 고정 콘셉트 화보 (`83 → 94`, `+11`)
![T2 Portrait Before vs After](docs/benchmarks/t2-portrait.jpg)
- **비교 포인트**: 스킬 미적용은 턱선이 미세하게 갸름해지며 스톡 프로필 느낌으로 기운 반면, `real-me-portrait`는 원본 턱 너비·자연 수염·따뜻한 피부톤을 85mm `f/2.8` 자연 창가광으로 충실히 구현했습니다.

#### 3. `real-me-remix` — 커스텀 프롬프트 × AI 유발어 정화 (`78 → 95`, `+17`)
![T3 Remix Before vs After](docs/benchmarks/t3-remix.jpg)
- **비교 포인트**: 도쿄 비 오는 밤거리 프롬프트에 의도적으로 섞은 "무결점 피부·8k"로 인해 대조군은 피부가 하얗게 들뜨고 턱 아래 우산 잡은 손이 어색하게 꺾였으나, `real-me-remix`는 유발어를 정화하고 자연 모공과 정확한 손·우산 구조를 지켜냈습니다.

#### 4. `real-me-couple` — 커플 시선 호흡 · 독립 피부톤 · 팔 겹침 방지 (`64 → 97`, `+33`)
![T4 Couple Before vs After](docs/benchmarks/t4-couple.jpg)
- **비교 포인트**: 대조군은 경직된 정면 응시, 가슴 앞 3개 팔이 엉킨 해부학 오류, 비율 이탈(`0.908`)이 발생했습니다. `real-me-couple`은 눈가까지 자연스럽게 웃는 진짜 교감, 남녀 고유의 피부톤 차이, 명확한 다섯 손가락 배치와 `3:4` 비율을 완벽히 달성했습니다.

#### 5. `real-me-rescue` — 왜곡 진단 및 원본 기반 배경 분리 재생성 (`58 → 96`, `+38`)
![T5 Rescue Before vs After](docs/benchmarks/t5-rescue.jpg)
- **비교 포인트**: 원본 + 실패 AI 이미지로 새 창가 카페 화보를 요청했을 때 대조군은 `M01` 함정에 빠져 원본 회색 티셔츠·아이스커피·셀카 팔을 그대로 복제했습니다. `real-me-rescue`는 배경과 의상을 완전히 새로 구성하면서도 본인 얼굴과 앞머리 없는 헤어를 100% 지켜냈습니다.

## 기능

- **원본 자연 보정 ([`real-me-retouch`](skills/real-me-retouch/SKILL.md))**: 원본 구도, 배경, 의상, 포즈를 고정한 채 실내 상단 조명으로 인한 어두운 그림자, 일시적인 잡티, 번들거림만 자연스럽게 정돈합니다. 자연스러운 피부 결, 미세한 모공, 생생한 눈빛(catchlights)과 볼륨감 있는 머릿결을 살리며 기본적으로 원본의 실제 색감을 유지합니다(프롬프트에서 별도 지정하지 않는 한 임의의 필터를 씌우지 않음; [retouch-presets.md](skills/real-me-retouch/references/retouch-presets.md) 참조)
- **콘셉트 & 에디토리얼 화보 ([`real-me-portrait`](skills/real-me-portrait/SKILL.md))**: 업로드한 사진을 오직 '본인 얼굴 참조용'으로만 사용하고 원본 배경과 옷은 분리합니다. 사용자가 원하는 화보 방향을 따르며 9모듈 카메라 설계를 통해 자연스러운 인물 사진을 완성합니다([photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md) 참조)
- **크리에이티브 리믹스 ([`real-me-remix`](skills/real-me-remix/SKILL.md))**: 셀카나 개인 사진을 업로드해 본인의 실제 이목구비를 엄격히 고정합니다. **사전에 통일된 스타일을 강제하지 않으며**, 본인의 얼굴 식별성만 유지된다면 배경, 구도, 특수 앵글, 원본 의상 유지 여부 및 소품 설정은 **100% 사용자가 입력한 개인 프롬프트를 따릅니다**([creative-props-and-vibes.md](skills/real-me-remix/references/creative-props-and-vibes.md) 참조)
- **커플 & 듀오 디렉터 ([`real-me-couple`](skills/real-me-couple/SKILL.md))**: 두 사람의 실제 얼굴이 변형되지 않도록 각각 고정합니다. **주도자와 반응자의 호흡, 비대칭 시선 흐름, 좌우·전후 위치 좌표, 왼손·오른손의 정확한 접촉 지점**(턱 감싸기, 백허그, 어깨 너머 빼꼼 보기, 볼 맞대기) 및 **성인 두신·어깨 비율**을 제어하여 팔 겹침 오류나 얼굴 동질화를 방지합니다([duo-spatial-and-gaze.md](skills/real-me-couple/references/duo-spatial-and-gaze.md) 참조)
- **왜곡 진단 & 복구 ([`real-me-rescue`](skills/real-me-rescue/SKILL.md))**: AI 결과물이 "나와 닮지 않음, 인위적 피부 표백, 원본의 지저분한 배경 잔류, 플라스틱 인형 피부, 9분할 그리드 포즈 반복" 문제를 보일 때 반 AI 얼굴 5축 신속 점검 + 12모듈 진단 기준(`M01–M12`) 및 개방형 점검으로 원인을 찾아내고, AI 얼굴 유발 키워드를 정화한 수정 프롬프트를 제공함과 동시에 반드시 '본인의 원본 사진'을 기반으로 새로 생성합니다(실패한 AI 결과물을 재수정하지 않음; [diagnostic-checklist.md](skills/real-me-rescue/references/diagnostic-checklist.md) 참조)
- **헤어스타일 3변수 제어**: 원본과 충돌하는 고정 헤어 템플릿을 억지로 적용하지 않습니다. 원본의 **(1) 머리 길이 체계**(단발/중단발/장발), **(2) 앞머리 유무 속성**(이마를 드러낸 사진에 무거운 앞머리를 강제하지 않음), **(3) 입체적인 다크 헤어 컬러**(답답한 먹물 블랙 대신 결이 살아있는 딥 브라운 블랙·다크 티 브라운으로 표현)를 자동으로 따릅니다
- **9모듈 카메라 브리프**: 모호한 미사여구(*"masterpiece, 8k, realistic"*) 대신 구체적인 촬영 설계를 적용합니다—촬영 목적, 인물 분위기, 초점 거리(`24mm–135mm`), 프레임 및 앵글, 피사계 심도(`f/1.4–f/4`), 조명 방향과 질감, 단일 필름 색감 앵커(`Kodak Portra 400`, `Classic Chrome`, `CineStill 800T`, `Ilford HP5`), 리얼리즘 디테일 및 네거티브 제약([photography-9-modules.md](skills/real-me-portrait/references/photography-9-modules.md) 참조)
- **3×3 9분할 그리드 & 4×4 카메라 롤**: 단컷 연속 셀렉트, **3×3 9분할 콜라주 화보**, **4×4 구형 iPhone 감성 여행 사진첩**을 지원하며, 똑같은 45° 각도와 가짜 미소 반복을 금지하는 스토리보드 규칙이 내장되어 있습니다([grid-and-storyboard.md](skills/real-me-portrait/references/grid-and-storyboard.md) 참조)

## 설치

### ChatGPT Gemini Claude 웹 원클릭 설정

아래 **상시 경량 라우터(790자 · ChatGPT 1,500자 제한 이내)**를 복사해 붙여넣기만 하면 사진을 올릴 때마다 **키워드 없이 100% 자동 호출**됩니다:
- **ChatGPT**: `설정 → 개인 맞춤 설정 → 맞춤형 지침(Custom Instructions)` (또는 `프로젝트 → 프로젝트 지침`)
- **Gemini**: `Gem 관리자 → 새 Gem → 지침(Instructions)`
- **Claude**: `Projects → 새 프로젝트 → 프로젝트 지침(Project Instructions)`

```text
[real-me-photo — 상시 인물 사진 자동 라우터]
1. 자동 호출 및 첫 줄 헤더: 인물 사진 보정·화보·합성·커플·왜곡 복구 요청 시 "real-me" 언급 없이도 자동 활성화. 이미지 생성 후에도 반드시 텍스트를 출력하고 첫 줄에 `**[Real-Me] <skill>**` 표시(`]` 뒤 콜론 금지).
2. 우선순위 라우팅 (1→5):
- P1 `real-me-rescue`: 닮지 않음/가짜 AI 얼굴 진단·복구 → M01–M12 점검 후 반드시 원본 사진에서만 재생성.
- P2 `real-me-couple`: 두 사람 사진 → 각자 얼굴·고유 피부톤 차이 독립 고정, 좌우 위치·양손 접촉점·성인 비율 명시.
- P3 `real-me-retouch`: 1인·원본 배경/의상 유지 → 그림자·유분·일시 잡티만 정돈, 원본 색감 유지.
- P4 `real-me-remix`: 1인 + 커스텀 배경/소품/구도 또는 원본 의상 유지 새 배경 → 사용자 프롬프트 100% 따르며 얼굴 고정.
- P5 `real-me-portrait`: 1인 얼굴 참조로 배경·의상을 바꾸는 새 화보/그리드 → 9모듈 카메라 설계 적용.
3. 반 AI 얼굴 기준(사용자 명시 수정 제외): 10대 골격, 점·미세 비대칭·입술 결·자연스러운 치아/흰자, 원래 피부톤·연령, 헤어 3변수(길이·앞머리·딥브라운블랙) 보존. "미녀/무결점/8k" 정화, 모공·환경광 캐치라이트·눈가 웃음 유지. 플라스틱 피부·인위적 백탁·거울 대칭·CG 눈동자 금지.
4. 출력: 원본 비율·자연 색감 기본, 이미지 + 프롬프트 함께 제공.
```

> *맞춤형 지침 없이 ChatGPT Memory만 사용하는 경우*: 아래 설치 프롬프트로 Memory에 저장한 뒤, 사진 요청 문장 앞에 `real-me`를 붙이면 즉시 호출됩니다.

### 로컬 Agent 및 CLI 설치

로컬 에이전트(**Antigravity, Claude Code, Codex, Windsurf, OpenClaw**)는 `skills/*/SKILL.md`를 네이티브로 로드해 설치 즉시 키워드 없이 자동 호출됩니다:

- **AI에게 프롬프트를 붙여넣어 자동 설치 (권장, 무명령어)**:
  ```text
  https://raw.githubusercontent.com/jhjhong/real-me-photo/main/install/INSTALL.md 의 절차를 읽고 따라 내 환경에 real-me-photo를 전역 설치해 주세요.
  ```
- **독립 실행형 설치 프롬프트 (웹 읽기 권한 불필요)**:
  ```text
  real-me-photo(https://github.com/jhjhong/real-me-photo.git)를 설치해 주세요: 임시 폴더에 clone한 뒤 `bash install/install.sh --global`을 실행하고, real-me-retouch, real-me-portrait, real-me-remix, real-me-couple, real-me-rescue 5개 스킬이 설치된 것을 확인한 후 임시 폴더를 삭제하고 자연어 사용법을 요약해 주세요.
  ```
- **원라인 셸 설치 스크립트**: [install/install.sh](install/install.sh)를 실행하면 `~/.gemini/skills`, `~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills`를 자동 감지합니다:
  ```bash
  git clone https://github.com/jhjhong/real-me-photo.git /tmp/real-me-photo && bash /tmp/real-me-photo/install/install.sh --global && rm -rf /tmp/real-me-photo
  ```
  (현재 프로젝트에만 설치하려면 `--workspace`, 특정 스킬만 설치하려면 `--only real-me-retouch,real-me-portrait` 사용)
- **`skills` CLI 설치**: `npx skills add jhjhong/real-me-photo`

## 사용법

- **원본 보정**: 사진을 올리고 *"이 셀카 자연스럽게 보정해 줘. 원래 배경이랑 옷, 색감은 그대로 두고 위에서 떨어지는 어두운 그림자랑 유분기만 정리하고 실제 모공 질감은 살려줘"*
- **콘셉트 화보**: 사진을 올리고 *"이 사진을 내 얼굴 참조용으로 써서 85mm 부드러운 창가 자연광 느낌의 창업가 프로필 사진을 찍어줘 / 일본풍 맑은 자연광 3×3 9분할 화보를 만들어줘"*
- **크리에이티브 리믹스**: 셀카와 함께 원하는 커스텀 프롬프트나 스타일 지시문을 입력—본인의 실제 이목구비를 유지하면서 지정한 구도와 연출을 왜곡 없이 그대로 구현합니다
- **커플 화보**: 두 사람의 사진을 올리고 *"우리 둘 사진으로 한국 매거진 감성 커플 스튜디오 화보를 찍어줘 / 4×4 바닷가 여행 구형 아이폰 사진첩을 만들어줘"*
- **스킬 조합 호출**: 여러 요구사항을 자연스럽게 겹쳐서 호출할 수 있습니다. 예: *"우리 둘 셀카로 실제 얼굴을 고정하고(`real-me-couple`), 비 오는 네온사인 밤거리 포장마차에서 금성무와 함께 라멘을 먹는 자연스러운 스냅 사진으로 만들어줘(`real-me-remix`)"*
- **왜곡 복구**: 어색하게 나온 AI 이미지나 프롬프트를 붙여넣고 *"이게 나랑 안 닮게 나왔고 피부가 너무 인위적인데, 원인을 진단해서 프롬프트를 다시 고쳐줘"*

## 개발자 안내

디렉터리 구조 및 영문 기술 명세는 [영문판 README](README.md#project-layout)를 참고하세요. AI 에이전트 자동 설치 절차는 [install/INSTALL.md](install/INSTALL.md)에 정의되어 있습니다. 기여 및 PR 작성 전 [CONTRIBUTING.md](CONTRIBUTING.md)([繁體中文](CONTRIBUTING.zh-TW.md))와 [AGENTS.md](AGENTS.md)를 확인해 주세요.

## 라이선스

[MIT](LICENSE). 모든 `SKILL.md` 명세, 레퍼런스 사전 및 설치 스크립트는 MIT 라이선스로 배포됩니다.
