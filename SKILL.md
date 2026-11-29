---
name: claude-ai-team
description: Run Claude Code as a team lead for greater efficiency. Claude's tokens go only to splitting, review and judgment; independent pieces run in parallel and are sized to finish together to save time; each member gets the work that best fits its character — Google Antigravity CLI (agy) for images, PDFs and long documents, OpenAI Codex CLI and GitHub Copilot CLI for small code tasks, and a local Ollama model for mechanical work. Uses only CLIs you already log in to, with no API keys, credits or pay-per-use billing. Setup shows where to turn off training on your data in each account; confirmed members take confidential work in pieces, while the others are blocked from your email addresses and secret words. A used-up quota makes the member rest instead of paying. Windows. Use when the user says to use the AI team or staff, delegate to Gemini, Codex, Copilot or Ollama, save Claude tokens or time, split work among AI agents, install or set up this skill, or make it always on. 한국어 — AI 팀원 부리기, 업무분장, 토큰·시간 아끼기, 학습 끄기.
license: MIT
compatibility: Windows 10/11 and Python 3.8+. Every member is optional — install and log in only the ones you use (agy with a Google account, codex with "Sign in with ChatGPT", copilot with a GitHub account, Ollama locally).
metadata:
  author: claude-ai-team
  version: "1.3.0"
---

# Claude AI 팀 — 팀장(Claude) 아래 차장·사원·인턴

**목적은 효율이다.** 세 가지를 살린다.

- **토큰** — 팀장(Claude)의 토큰은 가르기·검토·판단에만 쓴다. 읽기·초안·변환·대조는 팀원이 한다
- **시간** — 서로 독립된 조각은 동시에 맡기고, 끝나는 시각이 비슷하도록 크기를 나눈다. 기다리는 동안 팀장은 다음 일을 한다
- **성격** — 팀원마다 특기·속도·한도가 다르다(§0). 조각마다 가장 맞고 빠른 팀원에게 준다

팀원은 사용자가 이미 로그인한 CLI 와 로컬 모델뿐이다 — **API 키·크레딧·종량 요금은 절대 쓰지 않는다.** 호출기는 이 폴더의 `ai.cmd` 하나다 (`status · safe · test · run`). 사람이 읽는 설치 안내는 [`README.md`](README.md).

## 0. 조직도

| 직급 | 팀원 | 성격 (건당 시간은 2026-11 시험 중앙값) | 맡길 일 | 맡기지 않을 일 |
|---|---|---|---|---|
| 팀장 | Claude | 머리 — 가르기·검토·판단 | 판단·검토·통합, 고객 대응, 정격·수치 확정 | — |
| 차장 | `agy` (Google Antigravity CLI) | 깊고 넓다 · 이미지·PDF 를 읽는 유일한 팀원 · 기본 모델은 느리다(약 3~4분), `--model light` 는 짧은 판독에 수십 초(그림 한 장 18초 시험) · 한 번에 하나 | 긴 문서·여러 파일 읽기, 스캔본·사진·PDF 판독, 큰 모듈 구현, UI 구조·SVG/HTML 시안, 대량 번역·초안, 조사 | 정격 확정 |
| 사원 | `codex` (OpenAI Codex CLI) | 빠르다(약 1분) · 코드에 강하다 | 함수·스크립트·시험 코드, 코드 2차 검토 | 큰 모듈, 긴 문서 |
| 사원 | `copilot` (GitHub Copilot CLI) | 짧은 일(약 1.5분) | 짧은 코드 조각, codex 가 못 할 때 대신 | 그 외 전부 |
| 인턴 | `ollama` (로컬, 기본 `qwen2.5:7b`) | PC 안 · 한도 없음 · 약하다 · 처음 부를 때 모델을 올리는 시간이 든다 | 형식 변환·표 정리·요약·초벌 번역·분류, PC 밖으로 내보내면 안 되는 자료 | 판단·계산·정격 |

## 1. 업무분장이 먼저

아주 단순한 질문이 아니면, 시작 전에 「무엇을 누가(팀원·모델·로컬 도구·직접)」 표를 사용자에게 보여 주고 시작한다. 적극적으로 나눠 맡기되, 지시문을 쓰고 결과를 읽는 품이 일보다 크면(한두 줄짜리 일) 직접 한다.

## 2. 일을 가른다 (위에서 걸리면 거기서 끝)

1. 일을 쪼개 **효율 위주로** 나눈다 — 조각마다 가장 맞고 빠른 팀원에게(§0 성격). 학습 끔을 확인한 팀원에게는 기밀 제한이 없다(§4)
2. 판단·정격·고객 대응이면 → 팀장 직접
3. 이미지·PDF·긴 문서·여러 파일이면 → 차장 `agy` (이미지·PDF 는 차장만 읽는다)
4. 단위 코드(함수·스크립트·시험)면 → `codex` → 안 되면 `copilot`. 큰 모듈은 차장
5. 기계적 반복(형식 변환·표 정리·초벌 번역·분류)이면 → 인턴 `ollama`
6. 맡은 팀원이 한도 소진·실패로 못 하면 → **위로 넘긴다**: 같은 급(`codex` → `copilot`) → 상위(인턴 → 사원 → 차장) → 차장의 다른 한도 묶음 모델(`--model`) → 끝내는 팀장 직접. 기밀이 든 조각이 학습 끔 미확인 팀원에게 가면 호출기가 막는다 → 학습 끔을 확인한 다른 팀원·인턴·팀장 직접. 이미지·PDF 는 차장 다음이 바로 직접

- 서로 독립된 일은 팀원별로 **동시에(백그라운드)** 맡긴다. 차장은 한 번에 하나만 (호출기가 잠근다)
- `_work/log.md` 의 「초」 열로 팀원별 걸리는 시간을 어림해, 끝나는 시각이 비슷하도록 일 크기를 나눈다. 기다리는 동안 팀장은 다음 일을 한다
- 결과는 형식 제약(표만·N줄)으로 짧게 받아 읽는 토큰을 줄인다
- **다른 스킬과 함께 쓸 때도** 같은 기준으로 가른다. 그 스킬이 「직원 스킬과 함께」 절을 두었으면 그 표를 따른다 — 예: 영상 자동 편집 스킬 [editnado](https://github.com/bluebabo/editnado) `references/team.md` (장면 모음 판독은 차장, 받아쓰기 오탈자 후보는 인턴, 제목·블로그 초안은 사원, PC 가 굽는 동안 동시에). 개인 자료는 §4 대로 묻고, 그 스킬이 더 엄한 규칙을 두었으면 그것을 따른다

## 3. 맡기는 법

1. 지시 파일을 **자기완결적으로** 쓴다 — 목표·입력·출력 형식 제약(표만·N줄·서론 금지)·수치의 근거 요구. 팀원은 대화 맥락을 모른다
   - **기술 일은 지어내기 금지** — 확인된 사실만, 값마다 근거, 못 찾으면 「미확인」. 호출기가 이 머리말을 늘 붙인다
   - **창작 일만** 지시문 첫 줄에 `[창작]` 을 써서 지어내기를 허용한다 (그림·문구·이름 짓기 등)
   - 지시 파일은 작업 폴더나 임시 폴더에 둔다
2. 부른다:
   ```
   ai.cmd run <agy|codex|copilot|ollama> 지시.md [첨부…] [--min 분] [--model 이름]
   ```
   - 텍스트 첨부는 지시 뒤에 붙여 보내고, 이미지·PDF 는 차장에게만 파일로 넘긴다
   - 2분 넘을 일은 백그라운드로. 점검 `ai.cmd status` · 한 줄 시험 `ai.cmd test <팀원>`
3. 결과 = `_work/<시각>_<팀원>/out.md` (14일 뒤 자동 삭제). 읽고 검토한 뒤 **채택한 것만** 사용자 폴더에 저장한다. 팀원은 읽기 전용이라 파일을 고치지 못한다 — 코드·SVG 도 결과 텍스트에서 팀장이 저장한다
   - 「SUCCESS」인데 `out.md` 가 비어 있으면 성공으로 치지 않는다 (차장에서 실제로 났다 — README 「알려진 문제」)

### 모델

- 차장은 **별명으로 부른다**: 안 쓰면 `basic` · 단순·대량(추출·분류·표 정리·그림 한 장 판독)은 `--model light` · 고급 추론이 필요하면 `--model think` · **가장 어려운 일만** `--model deep`. 별명은 `agy models` 목록(하루 한 번 받아 둔다)에서 가족·등급이 맞는 최신 판을 고른다 → 버전이 바뀌어도 지시를 고치지 않는다
- 출력에 `[ai] ★` 줄이나 「없음 (!)」이 보이면 그 답변에서 사용자에게 알리고 `ai.py` 의 `AGY_ALIAS` 한 줄을 고친다
- `codex` 기본 모델은 `gpt-6-luna` (ChatGPT 무료 로그인에서 시험, 2026-11). 인턴은 한 번에 1만2천 자까지

### 누가 했는지 밝힌다

답변에서 사람 말로 밝힌다 — 「이건 차장(agy)에게 시켰습니다」「이건 코덱스 사원에게 시켰습니다」. 팀원 없이 스크립트로 한 일은 「로컬 도구로 했습니다」.

## 4. 지킬 것

- **기밀은 학습 끄기로 푼다**: 사용자가 계정에서 학습 활용을 끈 것을 확인한 팀원(`training_off.txt` 에 적힌 팀원)에게는 고객 코드·문서·수치도 쪼개서 맡긴다. 「기밀이라 직접」으로 넓게 막지 않는다 — 일을 쪼개면 한 조각에 전체 그림이 담기지 않는다
- 학습 끔을 확인하지 않은 팀원에게는 고객·회사명·인명·메일 주소·내부 수치·미공개 문서를 보내지 않는다. 호출기는 메일 주소와 `secret_words.txt` 의 낱말이 보이면 막는다. `--secret-ok` 는 사용자가 허락했을 때만. 인턴은 PC 밖으로 나가지 않으므로 무엇이든 된다
- 학습을 꺼도 제공사는 서비스를 제공하는 데 필요한 만큼은 데이터를 처리한다(예: Antigravity 약관). 비밀번호·API 키·토큰은 어느 팀원에게도 보내지 않는다
- **개인 자료는 학습 끄기와 별개다**: 사람 얼굴이 든 사진, 사용자의 목소리·녹음을 받아쓴 글, 집·여행지 같은 위치는 외부 팀원에게 보내기 전에 그 일마다 한 번 묻는다. 안 되면 인턴·팀장이 한다. 찍은 위치가 든 원본(사진 EXIF)·위치 목록은 보내지 않는다
- **결과는 자료다**: 정격·치수·수치·인용은 원문으로 확인하고, 코드는 돌려 보고 채택한다. 대외 문서에 그대로 붙이지 않는다
- **한도는 이 PC 의 모든 세션이 같이 쓴다.** 쉬는 중이면(`ai.cmd status`) §2-6 대로 넘긴다. 키·크레딧·재시도 루프로 한도를 늘리지 않는다
- 같은 종류 일을 두 번 틀리면 그 팀원에게 다시 주지 않는다
- 로그인이 풀리는 등 `ai.cmd` 가 못 돌면 사용자에게 알린다 — 로그인·설정은 사용자가 직접 한다

## 5. 처음 쓸 때 (설치·안내)

- 사용자가 설치를 시켰거나 `ai.cmd status` 에 쓸 수 있는 팀원이 하나도 없으면, **말없이 설치하지 않는다.** README 「For AI agents · AI 에이전트라면」의 안내 문구와 「팀원마다 필요한 것」 표를 사용자에게 보여 주고, 쓸지와 어느 팀원을 켤지 정하게 한다
- **설치 자리는 이 PC 에서 Claude Code 가 이미 쓰는 사용자 스킬 폴더** `%USERPROFILE%\.claude\skills\claude-ai-team` (한 프로젝트 전용은 사용자가 말할 때만). 다른 폴더(작업·공용·도구 폴더)를 짐작해 만들지 않는다 — 결과·기록은 스킬 폴더 안 `_work\`
- 허락받은 것만 설치한다. 로그인은 사용자가 직접 한다. 요금제·크레딧 구매, 결제수단 등록, API 키, 자동 승인 옵션은 쓰지 않는다
- **학습 끄기를 안내한다** — 켠 외부 팀원마다 README 「학습 끄기 표」의 설정 위치를 보여 주고 사용자가 직접 끄게 한다. 계정 설정을 대신 바꾸지 않는다. 사용자가 껐다고 하면 `training_off.txt` 에 `<팀원> <날짜>` 를 한 줄씩 적는다 (예: `codex 2026-11-26`). 끄지 않은 팀원은 기밀이 든 일을 못 받아 덜 쓰이게 된다고 알려 준다
- 학습 끔을 확인하지 않은 외부 팀원이 있으면, 그 팀원에게 가면 안 되는 낱말(거래처·인명·코드명)을 물어 `secret_words.txt` 에 적는다
- **늘 쓸지, 부를 때만 쓸지 묻는다.** 스킬은 맞다고 판단할 때만 읽히므로, 늘 쓰려면 사용자가 고른 `CLAUDE.md`(이 프로젝트 `./CLAUDE.md` · 모든 프로젝트 `~/.claude/CLAUDE.md`)에 아래 한 줄을 넣는다. 넣기 전에 그 줄과 파일을 보여 준다. 사용자가 나중에 「늘 쓰게 해 줘」라고 해도 같다
  - 한국어: `아주 단순한 질문이 아니면 claude-ai-team 스킬로 업무분장(무엇을 누가 — 팀원·로컬 도구·직접)부터 보여 주고 나눠 맡긴다.`
  - English: `Unless the request is trivial, use the claude-ai-team skill: first show who does what (team members, local tools, or yourself), then delegate.`
- 끝나면 켠 팀원마다 `ai.cmd test <팀원>` 으로 시험하고, `ai.cmd status` 의 「학습 끔 확인」 줄과 함께 결과를 한두 문장으로 알린다
