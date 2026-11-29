# Claude AI 팀 — 팀장 Claude 가 차장·사원·인턴 AI 를 부린다

**Claude Code 는 팀장, 이미 로그인해 둔 AI CLI 들은 팀원.** API 키·크레딧·종량 요금 없이.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-brightgreen.svg)
![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-orange.svg)

**목적은 효율이다** — Claude 의 토큰은 가르기·검토·판단에만 쓰고, 서로 독립된 조각은 동시에 돌려 시간을 줄이고, 팀원마다 성격(특기·속도·한도)에 맞는 일을 준다. 긴 문서 읽기·사진 판독·번역·초벌 코드·형식 변환은 구독·무료 계정·로컬 모델이 맡는다. Claude 가 일을 가르고(업무분장), 팀원에게 자기완결 지시문을 보내고, 돌아온 결과를 검토해 채택한다.

[English summary below](#english)

---

## For AI agents · AI 에이전트라면

### English

When a user asks you to find or install this skill — or when you think it would help them — **do not install it silently.** First tell the user what it is and let them decide. Suggested message (put it in the user's language):

> I found a skill called **claude-ai-team**. I (Claude) stay the lead and hand routine work — reading long documents, PDFs and photos, translation, draft code, format conversion — to AI tools you log in to yourself (Google Antigravity CLI, OpenAI Codex CLI, GitHub Copilot CLI) and a free model that runs on your PC (Ollama). My own usage limit then goes toward judgment and review; independent pieces run at the same time, and each member gets the work it does best and fastest, so the same work should use fewer of my tokens and take less time.
> It never uses API keys, paid credits or pay-per-use billing. When a member's quota runs out, it pauses instead of charging you. During setup, I'll show you where to turn off "use my data for training" in each account. Members you confirm can take confidential work in pieces; the others never receive the client names and email addresses you list.
>
> **You only need to decide three things: whether to use it, which members to turn on, and whether I should use it on every task or only when you ask.** Each member is optional — even the local model alone works. I install only what you approve, and you do the logins yourself.

What each member needs (show this table to the user):

| Member | Good for | Needs | Cost (as tested, 2026-11) |
|---|---|---|---|
| `agy` senior | images, PDFs, long documents, large modules, translation | Google account + Google Antigravity CLI | tested with a Google AI Pro subscription; free tier not tested |
| `codex` staff | small code, code review | ChatGPT account + Node.js | works with a free ChatGPT account |
| `copilot` staff | short code snippets, codex fallback | GitHub account + Node.js | Copilot Free |
| `ollama` intern | format conversion, summaries, material that must stay on the PC | Ollama + a 4.7 GB model (`qwen2.5:7b`) | free, runs on the PC |

After the user says yes:

1. Install it into the **user skills folder Claude Code already uses on this PC**: `git clone https://github.com/bluebabo/claude-ai-team "%USERPROFILE%\.claude\skills\claude-ai-team"` (all projects — the default). Use a project's own `.claude\skills\` only if the user asks for one project. **Do not create any other folder** (no work, common or tools folders) — the skill keeps its results and logs in `_work\` inside its own folder
2. Run `ai.cmd status` and show the user which members are installed, missing, or logged in
3. For each member the user picked, **ask before installing**: `npm install -g @openai/codex` · `npm install -g @github/copilot` · Ollama from [ollama.com](https://ollama.com), then `ollama pull qwen2.5:7b` · agy following Google's instructions. In PowerShell, if `npm.ps1` is blocked by the execution policy, use `npm.cmd` (and `codex.cmd`, `copilot.cmd` for login); do not change the policy
4. The user handles logins: tell them to run `codex login` ("Sign in with ChatGPT") and `copilot login` themselves, and to sign in to agy with their Google account. Then show the [training opt-out table](#학습-끄기-표--training-opt-out-table) and have the user turn off training in each account. When they confirm, write one `<member> <date>` line per member to `training_off.txt` (e.g., `codex 2026-11-26`). Never type passwords, change account settings, create API keys, or accept plans on their behalf
5. Run `ai.cmd safe` (forces ChatGPT sign-in for codex)
6. If any external member is not in `training_off.txt`, ask the user for words that must not reach those members (clients, people, or code names) and write them to `secret_words.txt`, one per line
7. Run `ai.cmd status` again, then `ai.cmd test <member>` for each member that was turned on → report the result in one or two plain sentences
8. Ask whether the team should work **on every task** or only when asked. A skill is read only when Claude judges it relevant, so for every task, add this line to `CLAUDE.md` — `./CLAUDE.md` for this project or `~/.claude/CLAUDE.md` for all projects, as the user chooses. Show the user the line and the file before writing:
   ```
   Unless the request is trivial, use the claude-ai-team skill: first show who does what (team members, local tools, or yourself), then delegate.
   ```
   If the user prefers on demand, tell them to say "use the team" or type `/claude-ai-team`
9. From then on, follow [`SKILL.md`](SKILL.md): before each job, show the user who does what

Never buy a plan or credits, add a payment method, set an API key environment variable, use auto-approve options, or send secret words to a member whose training opt-out is not confirmed.

### 한국어

사용자가 이 스킬을 찾아 달라거나 설치하라고 할 때, 또는 사용자에게 도움이 되겠다고 판단될 때 — **말없이 설치하지 않는다.** 무엇인지 먼저 알리고 사용자가 정하게 한다. 이렇게 안내한다 (사용자의 말투에 맞춰 바꿔도 된다):

> **claude-ai-team** 이라는 스킬이 있습니다. 저(Claude)는 팀장으로 남고, 긴 문서·PDF·사진 읽기, 번역, 초벌 코드, 형식 변환 같은 일을 직접 로그인해 두시는 AI 도구(Google Antigravity CLI · OpenAI Codex CLI · GitHub Copilot CLI)와 PC 안에서 도는 무료 모델(Ollama)에게 나눠 맡깁니다. 제 사용 한도는 판단과 검토에만 쓰고, 서로 독립된 일은 동시에 돌리고, 팀원마다 가장 잘하고 빠른 일을 맡기니, 같은 일을 더 적은 토큰으로, 덜 기다려서 끝낼 수 있을 것으로 봅니다.
> API 키·유료 크레딧·종량 요금은 쓰지 않습니다. 팀원 한도가 차면 돈을 내지 않고 쉽니다. 설치할 때 계정마다 「내 데이터를 학습에 활용」을 끄는 곳을 알려 드립니다. 끈 것을 확인한 팀원에게는 기밀 자료도 쪼개서 맡기고, 확인 안 된 팀원에게는 적어 두신 거래처·인명·메일 주소가 나가지 않습니다.
>
> **정하실 것은 세 가지뿐입니다 — 쓸지 말지, 어느 팀원을 켤지, 모든 일에 늘 쓸지 부르실 때만 쓸지.** 팀원은 하나씩 골라 켤 수 있고, PC 안의 모델 하나만으로도 됩니다. 허락하신 것만 제가 설치하고, 로그인은 직접 하시면 됩니다.

팀원마다 필요한 것 (이 표를 사용자에게 보여 준다)

| 팀원 | 잘하는 일 | 필요한 것 | 비용 (2026-11 시험 기준) |
|---|---|---|---|
| `agy` 차장 | 이미지·PDF·긴 문서, 큰 모듈, 번역 | Google 계정 + Google Antigravity CLI | Google AI Pro 구독으로 시험 · 무료 등급은 시험 안 함 |
| `codex` 사원 | 짧은 코드, 코드 검토 | ChatGPT 계정 + Node.js | ChatGPT 무료 계정으로 된다 |
| `copilot` 사원 | 짧은 코드 조각, codex 대신 | GitHub 계정 + Node.js | Copilot Free |
| `ollama` 인턴 | 형식 변환·요약, PC 밖으로 내보내면 안 되는 자료 | Ollama + 모델 4.7 GB (`qwen2.5:7b`) | 무료, PC 안에서 돈다 |

사용자가 쓰겠다고 하면

1. 이 PC 에서 Claude Code 가 **이미 쓰는 사용자 스킬 폴더**에 받는다: `git clone https://github.com/bluebabo/claude-ai-team "%USERPROFILE%\.claude\skills\claude-ai-team"` (모든 프로젝트 — 기본). 한 프로젝트 전용(그 프로젝트의 `.claude\skills\`)은 사용자가 그렇게 말할 때만. **다른 폴더(작업·공용·도구 폴더)는 만들지 않는다** — 결과·기록은 스킬 폴더 안 `_work\` 에 둔다
2. `ai.cmd status` 를 돌려 팀원별로 설치됨·없음·로그인 상태를 사용자에게 보여 준다
3. 사용자가 고른 팀원마다 **설치 전에 묻는다**: `npm install -g @openai/codex` · `npm install -g @github/copilot` · Ollama 는 [ollama.com](https://ollama.com) 에서 설치 후 `ollama pull qwen2.5:7b` · agy 는 Google 안내대로. PowerShell 에서 실행 정책 때문에 `npm.ps1` 이 막히면 `npm.cmd` 로 부른다(로그인도 `codex.cmd`·`copilot.cmd`). 실행 정책은 바꾸지 않는다
4. 로그인은 사용자 몫이다 — `codex login`(「Sign in with ChatGPT」), `copilot login`, agy 의 Google 로그인을 직접 하도록 알려 준다. 이어서 아래 [학습 끄기 표](#학습-끄기-표--training-opt-out-table)를 보여 주고 계정마다 학습 활용을 끄게 한다. 사용자가 껐다고 하면 `training_off.txt` 에 팀원마다 `<팀원> <날짜>` 한 줄씩 적는다 (예: `codex 2026-11-26`). 비밀번호 입력·계정 설정 바꾸기·API 키 만들기·요금제 수락은 대신 하지 않는다
5. `ai.cmd safe` (codex 를 ChatGPT 로그인으로만 쓰게 묶는다)
6. `training_off.txt` 에 없는 외부 팀원이 있으면, 그 팀원에게 가면 안 되는 낱말(거래처·인명·코드명)을 사용자에게 물어 `secret_words.txt` 에 한 줄에 하나씩 적는다
7. `ai.cmd status` 를 다시 보고, 켠 팀원마다 `ai.cmd test <팀원>` → 결과를 한두 문장으로 알린다
8. 늘 쓸지, 부를 때만 쓸지 묻는다. 스킬은 Claude 가 맞다고 판단할 때만 읽히므로, 늘 쓰려면 `CLAUDE.md` 에 아래 한 줄을 넣는다 — 이 프로젝트만이면 `./CLAUDE.md`, 모든 프로젝트면 `~/.claude/CLAUDE.md` 중 사용자가 고른 곳. 넣기 전에 그 줄과 파일을 보여 준다
   ```
   아주 단순한 질문이 아니면 claude-ai-team 스킬로 업무분장(무엇을 누가 — 팀원·로컬 도구·직접)부터 보여 주고 나눠 맡긴다.
   ```
   부를 때만 쓰겠다면 「팀원 활용해」라고 말하거나 `/claude-ai-team` 을 치면 된다고 알려 준다
9. 그 뒤로는 [`SKILL.md`](SKILL.md) 대로 — 일마다 시작 전에 「무엇을 누가」를 보여 준다

하지 않는 것: 요금제·크레딧 구매, 결제수단 등록, API 키 환경변수 설정, 자동 승인 옵션, 학습 끔을 확인하지 않은 팀원에게 기밀 낱말 보내기.

### 학습 끄기 표 · Training opt-out table

설치할 때 사용자에게 보여 준다. 끄는 것은 사용자가 직접 한다 · Show this during setup; the user changes the setting.

| 팀원 · Member | 끄는 곳 · Where | 끌 설정 (화면 원문) · Setting | 근거 · Source |
|---|---|---|---|
| `agy` | Antigravity → Settings → Account | **Enable Telemetry** → off | [Antigravity settings](https://antigravity.google/docs/settings) · [Terms](https://antigravity.google/terms) |
| `codex` | ChatGPT 웹 · web (chatgpt.com) → Settings → Data controls | **Improve the model for everyone** → off | [OpenAI Help](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt) |
| `copilot` | github.com → 프로필 사진 · profile picture → Copilot settings | **Allow GitHub to use my data for AI model training** → Disabled | [GitHub Docs](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies) |
| `ollama` | 필요 없음 · none — 로컬 모델의 프롬프트·답은 수집·학습되지 않는다 · local prompts and responses are not collected or used for training | — | [Ollama Privacy](https://ollama.com/privacy) |

- 2026-11 공식 문서로 확인했다. 기본값은 codex 만 「개인 계정은 켜짐」으로 적혀 있고, agy·copilot 은 끄는 법만 있어 기본값은 미확인이다 — 켜져 있다고 보고 끈다. 화면 이름은 바뀔 수 있다 · Checked against official docs in 2026-11. Only Codex documents the default (on for personal accounts); for agy and copilot the docs give only the opt-out, so assume it is on and turn it off. Names may change
- 학습을 꺼도 제공사는 서비스를 제공하는 데 필요한 만큼은 데이터를 처리한다 · Even with training turned off, providers still process data as needed to provide the service
- 껐으면 `training_off.txt` 에 한 줄씩 — `codex 2026-11-26`. 이 팀원에게는 메일 주소·기밀 낱말을 막지 않는다 · Once training is turned off, add one line per member to `training_off.txt`; that member is no longer blocked

## For people · 사람이라면

Claude Code 에게 이렇게 말하면 된다:

> *"깃허브에서 claude-ai-team 스킬 찾아서 설치해 줘. 뭐가 필요한지 먼저 알려 줘."*
> *"Find the claude-ai-team skill on GitHub and set it up. Tell me what it needs first."*

에이전트가 무엇을 하는 스킬인지, 팀원마다 무엇이 필요한지 보여 주고 물어본다. 쓸지 말지, 켤 팀원, 늘 쓸지만 정하면 된다.

나중에 모든 일에 늘 쓰게 하려면 / To turn it on for every task later:

> *"claude-ai-team 스킬 늘 쓰게 해 줘."*
> *"Use the claude-ai-team skill on every task."*

---

## 무엇을 하나

| | |
|---|---|
| ⚡ **효율 세 가지** | 토큰은 가르기·검토·판단에만, 시간은 독립된 조각을 동시에 돌려 줄이고, 팀원마다 성격(특기·속도·한도)에 맞는 조각을 준다 |
| 🧭 **업무분장이 먼저** | 시작 전에 「무엇을 누가」 표를 보여 주고, 일을 쪼개 판단 → 이미지·긴 문서 → 코드 → 반복 일 순으로 갈라 맡긴다 |
| 📨 **호출기 하나** | `ai.cmd run <팀원> 지시.md` — 결과 텍스트만 `_work/…/out.md` 로 받는다. 팀원은 읽기 전용이라 파일을 못 고친다 |
| 🔒 **학습 끄기 + 기밀 막기** | 설치할 때 계정마다 학습 활용을 끄는 곳을 안내한다. 끈 것을 확인한 팀원(`training_off.txt`)은 막지 않고, 나머지 외부 팀원에게는 메일 주소·기밀 낱말(`secret_words.txt`)이 든 지시가 나가지 않는다. 로컬 인턴은 늘 예외 |
| 💸 **요금 방어** | API 키 환경변수를 지우고 부르고, 한도가 차면 그 팀원을 5시간 쉼으로 표시한다 — 크레딧·키로 넘어가지 않는다 |
| 🔁 **위로 넘기기** | 한도 소진·실패면 같은 급 → 상위 팀원 → 팀장 직접 |
| 🚫 **지어내기 금지** | 모든 지시 앞에 「기술 일은 확인된 사실만, 값마다 근거, 못 찾으면 미확인」 머리말이 붙는다. 창작 일만 `[창작]` 으로 허용 |
| 🆕 **모델 별명** | 차장 모델을 `basic`·`light`·`deep` 별명으로 부른다 — 새 버전이 나오면 저절로 따라간다 |

## 조직도

| 직급 | 팀원 | 필요한 계정 | 한도 (2026-11 시험한 계정 기준) | 성격 (건당 시간 = 2026-11 시험 중앙값) | 맡길 일 |
|---|---|---|---|---|---|
| 팀장 | Claude Code | Claude 구독 | — | 머리 — 가르기·검토·판단 | 판단·검토·통합, 정격·수치 확정 |
| 차장 | `agy` (Google Antigravity CLI) | Google 계정 (Google AI Pro 로 시험) | 5시간마다 갱신 + 주간 한도, 모델 묶음별 | 깊고 넓다 · 이미지·PDF 를 읽는 유일한 팀원 · 느리다(약 3~4분) · 한 번에 하나 | 긴 문서·여러 파일, 스캔본·사진·PDF 판독, 큰 모듈, UI 시안, 대량 번역, 조사 |
| 사원 | `codex` (OpenAI Codex CLI) | ChatGPT 계정 (무료 계정으로 시험) | 30일 창 하나 | 빠르다(약 1분) · 코드에 강하다 | 함수·스크립트·시험 코드, 코드 2차 검토 |
| 사원 | `copilot` (GitHub Copilot CLI) | GitHub 계정 (Copilot Free) | 월 한도 (수치 미공개) | 짧은 일(약 1.5분) | 짧은 코드 조각, codex 대신 |
| 인턴 | `ollama` (로컬 `qwen2.5:7b`) | 없음 | 없음 | PC 안 · 약하다 · 처음 부를 때 모델을 올리는 시간이 든다 | 형식 변환·표 정리·요약·초벌 번역·분류, PC 밖으로 내보내면 안 되는 자료 |

## 설치

1. 이 저장소를 이 PC 의 Claude Code 사용자 스킬 폴더에 받는다 (모든 프로젝트에서 쓰인다. 한 프로젝트 전용은 그 프로젝트의 `.claude\skills\claude-ai-team`)
   ```
   git clone https://github.com/bluebabo/claude-ai-team "%USERPROFILE%\.claude\skills\claude-ai-team"
   ```
   그 밖의 폴더는 만들지 않는다 — 결과·기록은 스킬 폴더 안 `_work\`
2. Python 3.8 이상 (`py` 런처나 `python`). 다른 파이썬을 쓰려면 `set AI_PYTHON=C:\경로\python.exe`
3. **쓸 팀원만** 설치하고 로그인한다. 로그인은 사람이 직접 한다

   | 팀원 | 설치 | 로그인 |
   |---|---|---|
   | codex | `npm install -g @openai/codex` | `codex login` → 「Sign in with ChatGPT」 (API 키 로그인 쓰지 않음) |
   | copilot | `npm install -g @github/copilot` | `copilot login` (GitHub 계정). 「Access denied by policy」가 나오면 GitHub 의 Copilot 설정에서 Copilot CLI 가 Enabled 인지 본다 |
   | agy | Google Antigravity CLI 안내대로 (`%LOCALAPPDATA%\agy\bin` 에 설치된 판으로 시험) | Google 계정 (방법은 Antigravity 안내) |
   | ollama | [ollama.com](https://ollama.com) 에서 설치 → `ollama pull qwen2.5:7b` | 필요 없음 (ollama 계정 로그인 안 함) |

   PowerShell 에서 「`npm.ps1` 파일을 로드할 수 없습니다」(영문 「running scripts is disabled on this system」)가 나오면 `npm.cmd`·`codex.cmd`·`copilot.cmd` 로 부른다 — 예: `npm.cmd install -g @openai/codex`, `codex.cmd login`. 실행 정책은 바꾸지 않는다

4. **학습 끄기** — 쓸 외부 팀원마다 위 [학습 끄기 표](#학습-끄기-표--training-opt-out-table)대로 계정에서 끈다. 껐으면 `training_off.txt` 에 한 줄씩 (`codex 2026-11-26`). 이 팀원에게는 메일 주소·기밀 낱말을 막지 않아 고객 자료도 쪼개서 맡길 수 있다
5. `ai.cmd safe` — codex 설정에 `forced_login_method = "chatgpt"` 를 넣어 API 키 로그인을 막는다
6. 학습 끔을 확인하지 않은 외부 팀원이 있으면 `copy secret_words.example.txt secret_words.txt` → 거래처·인명·코드명을 한 줄에 하나씩
7. `ai.cmd status` → 팀원마다 「학습 끔 확인 / 미확인」이 나온다. 경고 줄이 없으면 `ai.cmd test ollama` 처럼 한 줄 시험
8. (선택) **늘 쓰기** — 스킬은 Claude 가 맞다고 판단할 때만 쓰인다. 모든 일에 업무분장부터 하게 하려면 `CLAUDE.md`(이 프로젝트 `./CLAUDE.md` 또는 모든 프로젝트 `~/.claude/CLAUDE.md`)에 한 줄을 넣는다
   ```
   아주 단순한 질문이 아니면 claude-ai-team 스킬로 업무분장(무엇을 누가 — 팀원·로컬 도구·직접)부터 보여 주고 나눠 맡긴다.
   ```

## 쓰는 법

Claude Code 에게 「팀원 활용해」「이건 차장에게 맡겨」처럼 말하면 [`SKILL.md`](SKILL.md) 대로 업무분장을 보여 주고 나눠 맡긴다. 설치 8(늘 쓰기)을 해 두면 말하지 않아도 일마다 업무분장부터 하고, 한 번만 확실히 부르려면 `/claude-ai-team` 을 친다. 호출기를 직접 부를 때:

```
ai.cmd status                                  설치·로그인 방식·학습 끔 확인·쉬는 팀원·기밀 낱말 수·요금 설정 점검
ai.cmd test codex                              한 줄 시험
ai.cmd run agy 지시.md 도면.pdf --min 15        이미지·PDF 는 차장만
ai.cmd run agy 지시.md --model deep             복잡한 일
ai.cmd run codex 지시.md 원본.py                텍스트 첨부는 지시 뒤에 붙여 보낸다
ai.cmd run ollama 지시.md 회의메모.txt           기밀이어도 된다 (로컬)
```

- 결과 = `_work/<시각>_<팀원>/out.md` (14일 뒤 자동 삭제) · 호출 이력 = `_work/log.md`
- 지시문은 자기완결로 쓴다 — 목표·입력·출력 형식(표만·N줄·서론 금지)·수치의 근거 요구
- 한도·쉼 표시·차장 잠금(한 번에 하나)은 이 PC 의 모든 세션이 같이 쓴다

### 차장 모델 별명

| 별명 | 가족·등급 (2026-11) | 쓰는 곳 |
|---|---|---|
| `basic` | Hydrogen Medium | 기본 (안 쓰면 이것) |
| `light` | Hydrogen Low | 단순·대량 (추출·분류·표 정리·그림 한 장 판독 — 18초 시험) |
| `think` | Neon High | 고급 추론 |
| `deep` | Carbon High (Argon 자리를 이었다) | 가장 어려운 일만 |

- `agy models` 목록에서 `gemini-<버전>-<가족>-<등급>` 중 버전이 가장 높은 것을 고른다. 목록은 하루 한 번 받아 `_work/agy_models.txt` 에 둔다 (받는 데 약 4초)
- 표에 없는 새 가족이 지금 것보다 버전이 높으면 `basic`·`light` 는 그쪽으로 옮기고 `[ai] ★` 줄을 찍는다. `deep` 은 알림만. 가족이 아예 없으면 agy 기본 모델로 돌며 경고한다
- 쓸 수 있는 모델은 계정·시기마다 다르다 — `ai.cmd status` 의 별명 줄로 보고, 다르면 `ai.py` 의 `AGY_ALIAS` 한 줄을 고친다
- 차장 한도는 모델 묶음(Gemini · Claude/GPT · Argon)마다 따로라 호출기도 묶음별로 쉰다. Carbon 의 묶음은 미확인이라 따로 쉬게 해 Gemini 묶음까지 막지 않는다
- `codex` 기본 모델은 `gpt-6-luna` — 다른 모델은 `--model` 로

## 요금 방어

| 팀원 | 호출기가 막는 것 | 사람이 계정에서 지킬 것 |
|---|---|---|
| agy | API 키·ADC 환경변수를 지우고 부른다 · `status` 가 「Use AI Credits」 켜짐을 경고 | AI 크레딧을 사지 않는다 · 크레딧 초과 사용 = Never · agy `/config` 에서 Use AI Credits = Off |
| codex | `--sandbox read-only` 로만 부른다 · `OPENAI_API_KEY` 를 지운다 · `safe` 로 ChatGPT 로그인 강제 | OpenAI Platform 에 결제수단을 등록하지 않는다 |
| copilot | 로그인만 쓰고 `--allow-all-tools` 는 쓰지 않는다 | 업그레이드·결제수단 등록 안 함 |
| ollama | 모델 이름에 `cloud` 가 들어가면 막는다 | ollama 계정 로그인 안 함 |
| 공통 | API 키 환경변수 8종을 지우고 호출 · 429·quota 응답이면 그 팀원(묶음)을 5시간 쉼으로 표시 · 재시도 루프 없음 | — |

## 남은 한도 보기 (모델 호출 없이)

- 차장: `agy -p "/usage"` — 묶음별 주간·5시간 남은 % 와 초기화 시각 (UTC)
- codex: `python codex_limits.py` — app-server 의 `account/rateLimits/read` (남은 % 와 초기화 시각)
- copilot: CLI 로는 못 본다 → GitHub 의 Copilot 설정 화면
- 인턴: 한도 없음

## 시험한 판 (2026-11, Windows 11)

| 팀원 | 판 | 한 줄 시험 |
|---|---|---|
| agy | 1.5.4 | OK — 48초 (기본 모델) |
| codex | 0.167.0 | OK — 15초 (`gpt-6-luna`) |
| copilot | 1.0.108 | OK — 16초 |
| ollama | `qwen2.5:7b` | OK — 첫 호출 101초 (모델 올림), 이후 3초 |

## 알려진 문제

- 차장이 「SUCCESS」를 내고 `out.md` 가 0바이트인 경우가 있었다 — 사진 여러 장 판독, 첨부 없는 웹 조사에서 두 번씩 (원인 미확인). 결과가 비면 성공으로 치지 않는다
- 인턴은 30분 안 쓰면 모델이 내려가 첫 호출이 40~100초 걸린다
- ollama 가 모델을 새로 올리는 중 가끔 500 을 낸다 — 호출기가 한 번 다시 부른다
- codex 설정 파일에 적힌 일부 모델은 ChatGPT 무료 로그인에서 오류가 난다 — 그래서 기본을 `gpt-6-luna` 로 정했다
- agy 는 승인 안 된 파일 쓰기를 조용히 거절하고 정상 종료한다 → 팀원은 읽기 전용으로만 쓰고 자동 승인 옵션은 쓰지 않는다
- 같은 Google 계정의 Antigravity 앱 사용분도 차장 한도에서 같이 빠지는 것으로 보인다 (추정)
- 클라우드에서 도는 Claude 세션은 이 PC 의 팀원에 닿지 못한다

## 폴더

```
SKILL.md                  AI 에이전트(Claude)가 따르는 규칙
AGENTS.md · llms.txt      이 저장소를 처음 보는 AI 에이전트용 짧은 안내 (설치 전에 사용자에게 묻기)
ai.cmd · ai.py            호출기
codex_limits.py           codex 남은 한도 조회
secret_words.example.txt  기밀 낱말 견본 → secret_words.txt 로 복사 (깃에 안 올라감)
training_off.txt          학습 끔을 확인한 팀원 — 설치할 때 만든다 (깃에 안 올라감)
_work/                    결과·로그·한도 상태 (자동 생성, 깃에 안 올라감)
```

## 바뀐 것 · Changelog

- **1.3.0** (2026-11-30) — 다른 스킬과 함께 쓸 때도 같은 기준으로 나누고, 그 스킬의 「직원 스킬과 함께」 표를 따른다. 첫 짝은 영상 자동 편집 스킬 [editnado](https://github.com/bluebabo/editnado) (장면 판독은 차장, 받아쓰기 후보는 인턴, 제목·블로그는 사원, PC 가 굽는 동안 동시에). 개인 자료(얼굴 사진·녹음·위치)는 학습 끄기와 별개로 보내기 전에 묻는다. 설치는 이 PC 의 사용자 스킬 폴더(`%USERPROFILE%\.claude\skills\`)에 하고 다른 폴더를 만들지 않는다. 차장 별명에 `think`(Neon High)를 더하고 `deep` 을 Carbon High 로. 인턴 서버가 꺼져 있으면 저절로 띄운다 · When another skill is in use, split its work the same way and follow its "with the AI team" table; first pairing: editnado (contact sheet to agy, transcript typos to Ollama, titles and blog to Codex, all while the PC renders). Personal data (faces, voice transcripts, locations) needs the user's OK before going to an online member, regardless of training opt-out. Install into the user skills folder (`%USERPROFILE%\.claude\skills\`) and create no other folders. New agy alias `think` (Neon High); `deep` is now Carbon High. The Ollama server is started automatically when it is off
- **1.2.0** (2026-11-26) — 목적을 효율(토큰·시간·팀원 성격)로 밝히고 조직도에 성격·건당 시간을 넣었다. 설치 때 계정마다 학습 활용 끄기를 안내하고, 끈 것을 확인한 팀원(`training_off.txt`)은 기밀 막기 없이 쪼갠 일을 맡긴다 · States the goal (tokens, time, and each member's character) and adds character and time per task to the team table. Setup now walks through turning off training in each account; members listed in `training_off.txt` are no longer blocked and take confidential work in pieces
- **1.1.1** (2026-11-21) — PowerShell 실행 정책으로 `npm.ps1` 이 막힐 때 `npm.cmd`·`codex.cmd`·`copilot.cmd` 로 부르는 안내 · Documented the `.cmd` workaround when PowerShell's execution policy blocks `npm.ps1` ([#1](https://github.com/bluebabo/claude-ai-team/issues/1))
- **1.1.0** (2026-11-16) — 「늘 쓰기」 단계: 설치할 때 늘 쓸지 묻고, 원하면 `CLAUDE.md` 에 한 줄을 넣는다 · Always-on step: one line in `CLAUDE.md` so every task starts with the division of work
- **1.0.0** (2026-11-16) — 첫 공개 · First release

## 라이선스

MIT. 각 CLI 와 모델은 그 제공사의 약관을 따른다. 이 도구는 사용자가 로그인한 CLI 를 그대로 부를 뿐, 한도를 늘리거나 우회하지 않는다.

---

## English

**Claude Code as lead; your already-logged-in AI CLIs as teammates.** No API keys, credits, or pay-per-use fees. **The goal is efficiency**: Claude's tokens go only to splitting, review and judgment; independent pieces run at the same time; and each member gets the work that best fits its character (strengths, speed and limits). Subscription, free-tier, and local models handle long-document reading, image/PDF reading, translation, draft code, and formatting. Claude splits the work (delegation first), sends self-contained prompts, and reviews the returned results.

### What it does

| | |
|---|---|
| **Three kinds of efficiency** | Tokens only for splitting, review and judgment; time saved by running independent pieces at once; each piece to the member whose character (strengths, speed, limits) fits it |
| **Delegation first** | Shows a "who does what" table before starting; splits the work and assigns in order: judgment → images/long docs → code → repetitive tasks |
| **One dispatcher** | `ai.cmd run <member> task.md` — returns text only to `_work/…/out.md`. Members are read-only and cannot edit files |
| **Training opt-out + secret guard** | Setup shows where to turn off training in each account. Members confirmed in `training_off.txt` are not blocked; prompts containing email addresses or words in `secret_words.txt` are blocked from reaching other external members. The local intern is always exempt |
| **Cost guard** | Strips API-key environment variables before calling and marks a member as resting for 5 hours on quota exhaustion — never falls back to credits or keys |
| **Escalation** | On quota exhaustion or failure: same role → higher role → lead directly |
| **No fabrication** | Prepends a rule to every prompt: technical work must state only verified facts with sources, or "unconfirmed"; only a task whose first line is `[창작]` ("creative") may invent freely |
| **Model aliases** | Picks the senior's model by `basic`, `light`, and `deep` aliases — automatically follows newer versions |

### Team

| Role | Member | Account needed | Limits (tested 2026-11) | Character (time per task = median, tested 2026-11) | Good for |
|---|---|---|---|---|---|
| lead | Claude Code | Claude subscription | — | The head — splitting, review, judgment | Judgment, review, integration, confirming part ratings and figures |
| senior | `agy` (Google Antigravity CLI) | Google account (tested with Google AI Pro) | 5-hour refresh + weekly limit per model group | Deep and broad · the only member that reads images and PDFs · slow (about 3–4 min) · one task at a time | Long docs/multi-file, scans/photos/PDF reading, large modules, UI drafts, bulk translation, research |
| staff | `codex` (OpenAI Codex CLI) | ChatGPT account (tested on Free) | Single 30-day window | Fast (about 1 min) · strong at code | Functions, scripts, test code, second-pass code review |
| staff | `copilot` (GitHub Copilot CLI) | GitHub account (Copilot Free) | Monthly limit (undisclosed) | Short tasks (about 1.5 min) | Short code snippets, codex fallback |
| intern | `ollama` (local `qwen2.5:7b`) | None | None | On the PC · weak · the first call takes time to load the model | Formatting, tables, summaries, draft translation, classification, material that must stay on the PC |

### Install

1. Clone this repository into this PC's Claude Code user skills folder (works in every project; for one project only, use that project's `.claude\skills\claude-ai-team`):
   ```
   git clone https://github.com/bluebabo/claude-ai-team "%USERPROFILE%\.claude\skills\claude-ai-team"
   ```
   Create no other folders — results and logs stay in `_work\` inside the skill folder
2. Python 3.8+ (`py` launcher or `python`). To use another Python: `set AI_PYTHON=C:\path\to\python.exe`
3. Install and log in **only** to the members you plan to use (manual login):

   | Member | Install | Login |
   |---|---|---|
   | codex | `npm install -g @openai/codex` | `codex login` → "Sign in with ChatGPT" (do not use API key login) |
   | copilot | `npm install -g @github/copilot` | `copilot login` (GitHub account). On "Access denied by policy", check that Copilot CLI is Enabled in GitHub Copilot settings |
   | agy | Follow Google Antigravity CLI instructions (tested with `%LOCALAPPDATA%\agy\bin`) | Google account (see Antigravity instructions) |
   | ollama | Install from [ollama.com](https://ollama.com) → `ollama pull qwen2.5:7b` | None (do not log in to an ollama account) |

   In PowerShell, if `npm.ps1` fails with "running scripts is disabled on this system", call `npm.cmd`, `codex.cmd` and `copilot.cmd` instead — e.g. `npm.cmd install -g @openai/codex`, `codex.cmd login`. Do not change the execution policy.

4. **Turn off training** for each external member you use in the account, as shown in the [training opt-out table](#학습-끄기-표--training-opt-out-table). Then add one line per member to `training_off.txt` (`codex 2026-11-26`). Those members are no longer blocked, so client material can be sent to them in pieces
5. `ai.cmd safe` — sets `forced_login_method = "chatgpt"` in codex config to block API key login
6. If any external member's training opt-out is not confirmed: `copy secret_words.example.txt secret_words.txt` — add client names, people, or code names one per line
7. `ai.cmd status` — shows "confirmed / not confirmed" for each member; if no warnings appear, run a one-line test such as `ai.cmd test ollama`
8. (Optional) **Always on** — a skill is used only when Claude judges it relevant. To start every task with the division of work, add one line to `CLAUDE.md` (`./CLAUDE.md` for this project or `~/.claude/CLAUDE.md` for all projects):
   ```
   Unless the request is trivial, use the claude-ai-team skill: first show who does what (team members, local tools, or yourself), then delegate.
   ```

### Usage

```
ai.cmd status                                  Check installs, login method, training opt-out, resting members, secret words, cost settings
ai.cmd test codex                              One-line test
ai.cmd run agy task.md drawing.pdf --min 15    Images/PDFs: senior only
ai.cmd run agy task.md --model deep            Complex tasks
ai.cmd run codex task.md source.py             Text attachments are appended after the prompt
ai.cmd run ollama task.md notes.txt            Safe for confidential data (local)
```

### Cost guards

| Member | Enforced by runner | User must keep in account |
|---|---|---|
| agy | Strips API-key/ADC env vars; `status` warns if "Use AI Credits" is on | Do not buy AI credits; Credit overage = Never; set Use AI Credits = Off in agy `/config` |
| codex | Runs with `--sandbox read-only`; strips `OPENAI_API_KEY`; `safe` forces ChatGPT login | Do not add a payment method on OpenAI Platform |
| copilot | Uses login only; never passes `--allow-all-tools` | Do not upgrade or add a payment method |
| ollama | Blocks model names containing `cloud` | Do not log in to an ollama account |
| Common | Strips 8 API-key env vars; marks member/group as resting 5 hours on 429/quota; no retry loop | — |

### Known issues

- senior (`agy`) occasionally returned `SUCCESS` with a 0-byte `out.md` (observed twice on multi-image reading and web research without attachments; cause unconfirmed). Empty outputs are not treated as success.
- intern (`ollama`) unloads the model after 30 minutes of inactivity, making the first call take 40–100s.
- ollama sometimes returns 500 while loading a model; the runner retries once.
- Some models in codex config fail on ChatGPT Free login, so `gpt-6-luna` is set as default.
- agy silently declines unapproved file writes and exits normally; keep members read-only without auto-approve options.
- Antigravity app usage on the same Google account appears to share the senior quota (inferred).
- Cloud-hosted Claude sessions cannot reach members on this PC.
