# CHANGES-celan: upstream 대비 바뀐 점

기준: upstream `juliobsz/skills` 커밋 `65131d3`. 이 fork는 /jury·/awwwards를 청년 포트폴리오 수업과 그 시연 판정에 쓰기 위해 본문을 정리했다. 스크립트(`jury/scripts`, `awwwards/scripts`)와 `tests/_gen`은 고치지 않았다.

## 바꾼 파일

| 파일 | 바뀐 것 |
|---|---|
| `jury/references/quality-bar.md` | 점수 rubric을 바닥 표(통과/미통과/판정 불가), Generic tells, 천장 눈금(숫자 없음), 새 critic brief로 바꿈 |
| `awwwards/references/quality-bar.md` | 위 파일의 사본. `python3 tests/_gen/build.py`로 다시 만듦 |
| `jury/references/calibration.md` | 지움 |
| `jury/SKILL.md` | frontmatter description, 4·5단계(비평가 실행, card), 다시 보기, Rules |
| `awwwards/SKILL.md` | description, 첫 문단, The bar, Stack, Phase 0, Phase 3의 idle·연속 장면·이미지, Phase 4 QA 종료 조건, 마지막 메시지, Reference map 두 줄 |
| `awwwards/references/quality.md` | 수상작 점수 수치 문장, QA 체크리스트를 바닥/천장으로 나눔 |
| `awwwards/references/content.md` | "Honest placeholders"를 "Blanks, not invented facts"로 바꿈, 10% 문장 |
| `awwwards/references/ship.md` | Hand-off 한 문장(placeholder → blank) |
| `awwwards/references/typography.md` | 첫 문장의 "Design score" |
| `README.md` | Quick start의 /jury 문장, Why, Usage, How it works의 Brief·QA 행, Limits, /jury 절, Standalone scripts 표 한 줄, Repository layout |

## 결정

### 1. 언어: 본문은 영어로 둔다
- upstream과 diff로 비교할 수 있어야 한다. 한국어로 옮기면 모든 줄이 diff가 되어 실제로 바뀐 규칙이 묻힌다.
- 생성·복사 파일(`tests/_gen/*.tpl.md`, `engine_head.md`)과 나머지 references가 영어다. 일부만 한국어면 한 스킬 안에서 언어가 섞인다.
- 결과물의 언어는 따로 정했다. critic brief는 card를 사용자가 쓰는 언어로 쓰게 한다. 한국어 수업에서는 한국어 card가 나온다.
- `name`은 폴더명 그대로(`jury`, `awwwards`). description은 jury 766자, awwwards 807자(1024자 이하). 트리거 낱말은 jury에 review, critique, rate, score, roast를 남겼다. 점수는 주지 않지만 "score my site"라고 묻는 사람을 놓치지 않으려는 것이다.

### 2. 바닥을 느슨하게: 통과/미통과 하한선 10줄
`jury/references/quality-bar.md` "The floor". 각 줄에 판정 증거(캡처 파일 또는 `report.json`·`summary.json`·`audit.txt` 필드)를 붙였다.

| # | 바닥 | 판정 증거 |
|---|---|---|
| 1 | 4단 구성(첫 화면 → 작업과 Who am I → 경력(선택) → 연락 footer) | `d-01-hero`, `d-*-scroll`, `m-*-scroll` |
| 2 | 첫 화면 연락 수단 | `d-01-hero`, `m-01-hero` |
| 3 | 가로 넘침 0 | `mobile.overflowX`, `desktop.overflowX`, `offenders`, summary `overflow` |
| 4 | 누름 영역 24px | `mobile.smallTargets`, summary `smallTargets` |
| 5 | 이미지 alt | audit `img without alt` FAIL, axe `image-alt` |
| 6 | 초점 표시 | `keyboard.noVisibleFocus`, `keyboard.invisibleFocus`, `k-01`..`k-04` |
| 7 | 동작 줄이기 | `reduced.moving`, `reduced.hiddenText`, `r-01-hero`, `r-02-mid` |
| 8 | 자리표시 글 없음 | audit `placeholder content` FAIL, 모든 캡처 |
| 9 | 사실 규칙 | card의 "Claims to check" 목록 → 띄운 쪽이 본인 자료와 대조 |
| 10 | 대표작 1개를 다른 방식으로 | `d-*-scroll`, `m-*-scroll` |

- 1, 2, 9, 10번은 개인 포트폴리오용이다. 다른 사이트에서는 "not applicable"로 적는다. jury를 포트폴리오가 아닌 사이트에도 계속 쓸 수 있게 하려는 것이다.
- "판정 불가(can't tell)"를 판정의 하나로 두었다. 메뉴 안에 숨은 연락 링크처럼 캡처로 보이지 않는 것은 짐작하지 않는다.
- **누름 영역 기준값: 바닥 24px, 천장 44px.** shoot.mjs가 `a, button, [role=button]` 중 가로나 세로가 24px 미만인 것을 `mobile.smallTargets`에 넣는다. 바닥 문구를 측정값과 맞춰야 캡처·필드만 보고 판정할 수 있다. 24px는 WCAG 2.2 AA(2.5.8)의 최소값이다. 44px는 AAA(2.5.5)와 휴대폰 지침 쪽 값이라 천장(Responsive Top mark)으로 옮겼다. 리허설에서 쓴 44px 바닥은 1px 차이로 대충 한 쪽이 떨어진 적이 있다(43×44).
- **측정 폭이 다르다.** 바닥 출발점은 375·1280이지만 shoot.mjs는 휴대폰 390×844, 데스크톱 1440×900만 잰다. 바닥은 390·1440에서 판정하고, 이 차이를 rubric 본문에 적었다. 375에서만 생기는 넘침이나 1280에서만 생기는 겹침은 잡지 못한다. 375가 꼭 필요하면 별도 도구로 재야 한다(스크립트는 고치지 않았다).
- `smallTargets`는 앞의 8개만 적고, 휴대폰에서만 재며, 문장 안의 글자 링크도 센다. 바닥 문구에서 문장 안 링크는 빼라고 적었다.
- `noVisibleFocus`·`invisibleFocus`는 추정 규칙이라, 미통과로 판정하기 전에 `k-*` 캡처를 열게 했다. `k-*`는 앞의 4개 초점만 찍는다.
- 사실 규칙은 블라인드 비평가가 판정할 수 없다(본인 자료를 보면 블라인드가 아니다). 비평가는 화면의 수치·수상·고객·회사·자기 칭찬 문장을 목록으로 내고, 띄운 쪽이 대조한다.
- 빌드 성공, audit FAIL 0, 콘솔 오류 0은 awwwards QA 종료 조건에 남겼다(jury 바닥 표에는 넣지 않음).

### 3. 천장의 참고 눈금으로 옮긴 것(지우지 않음)
- 0–10 점수 칸의 설명은 숫자 없는 눈금으로 옮겼다. 예: Design *template → system → composed → inevitable*.
- 개발 6영역의 "An 8 needs" 칸은 "Top mark" 칸이 됐다. 내용은 그대로 두고, Accessibility에 대비(axe)와 `skipLinkFirst`, WPO에 60 fps, Responsive에 44px, Animations에 가만히 있을 때의 움직임을 더했다.
- awwwards QA 종료 조건에서 천장으로 옮김: serious·critical axe 0, skip link, 모든 초점 표시, `noHoverChange` 비우기, `idleMotion`, LCP 2.5 s·CLS 0.05, 60 fps, 44px, 비평가 관찰의 눈금.
- quality.md 체크리스트도 "Floor"와 "Ceiling"으로 나눴다. FPS ≥ 55, LCP·loader, axe, keyboard, hover, idleMotion은 천장 쪽이다.
- SKILL.md Hard rules(AA 대비, skip link, loader 2.6 s 등)는 만들 때의 지침으로 그대로 두었다. 종료 조건이 아니다.

### 4. Generic tells(Orchestrator 요청으로 추가)
- art-direction.md "Defaults to avoid" 중 캡처로 셀 수 있는 것 8개를 rubric "Generic tells"에 넣었다(같은 모양 상자 3개 이상, SaaS 카드 묶음, 제목마다 eyebrow, 순서가 아닌 01/02/03, "A · B · C"·화살표, 보라·파랑 그라데이션·유리 패널, 흐릿한 원 위 가운데 Hero, 제목 한 낱말만 강조).
- 바닥이 아니다. Design·Creativity 관찰에 쓰고, 콘셉트가 분명히 요구하면 적되 깎지 않는다. card에 "Generic tells seen" 줄을 두었다.

### 5. 비평가 점수 빼기: 숫자 없는 4기준 관찰
뺀 것: 0–10 점수, 가중치(40·30·20·10)와 가중 overall, "jury 추정 = critic + 1.1", Honorable Mention·Site of the Day 구간, 6점에서 시작하는 규칙, `calibration.md`와 그 사용.

남긴 것: 4기준과 개발 6영역(제목으로만, 각 칸은 잘 된 점·부족한 점·닿은 눈금을 증거와 함께), 블라인드 원칙, 증거 없으면 판정 없음, 비평가의 한 문장 아이디어와 콘셉트 대조, 고칠 목록(바닥 미통과 먼저, 그다음 천장을 가장 많이 올리는 순).

card의 첫 표는 바닥 통과표다. 파일 이름은 `scorecard.md`에서 `card.md`로, 다시 볼 때는 `card-<n>.md`로 바꿨다.

이유:
- 점수는 실제 Site of the Day 평균(7.2–7.6)보다 높은 8점을 모든 항목에 요구했다. 같은 비평가는 수상작 2곳에도 6.1–6.15를 줬다. 수상작도 떨어지는 자로는 수강생 사이트를 판정할 수 없다.
- 보정값(+1.1)은 수상작 2곳에서만 쟀고, 더 약한 사이트에서의 차이는 재지 않았다. 숫자를 남기면 같은 자로 믿게 된다.
- 4기준 틀은 6차시 자가 평가표와 7차시 짝 피드백에 그대로 쓰이고, 사이트끼리 비교 관찰할 때의 칸이 된다. 그래서 틀은 남기고 숫자만 뺐다.

`jury/references/calibration.md`는 쓸 곳이 없어져 지웠다. 원본: upstream `65131d3`의 `jury/references/calibration.md` (`git show 65131d3:jury/references/calibration.md`).

### 6. 비평가 실행
- Antigravity `invoke_subagent`, Claude `Agent`/`Task`, Codex 위임 문장을 지웠다. 대신 "만든 쪽과 분리된 새 세션, 사용자가 볼 수 있는 독립 대화"로 띄운다.
- critic brief는 읽기 전용 세션에서도 돌아가게 썼다. 비평가는 파일을 쓰지 않고 card를 답변으로 낸다. 저장은 띄운 쪽이 한다.
- 따로 세션을 띄울 수 없을 때만 직접 보고, card에 self-review라고 적는다.
- 한 페이지 사이트는 `--crawl` 없이 찍는다. brief는 페이지 폴더 없이 맨 위에 `report.json`만 있으면 한 페이지 기준이라고 card에 적게 한다.
- brief의 캡처 경로는 `<absolute path to the shots folder>`로 바꿨다. 같은 파일이 jury(`.jury/<host>/shots/`)와 awwwards(`.shots/`)에 복사되기 때문이다.

### 7. awwwards Phase 0: 인터뷰 우선
- "질문 없이 가정" 대신 Brief 항목(누구인가, 누가 보는가, 사이트의 일, 가진 자료, 제약)을 인터뷰 질문의 뼈대로 쓴다.
- 인터뷰 뒤에 "What I guessed" 목록을 따로 보여 주고 맞다/아니다를 확인받는다. 확인된 것만 사이트에 들어간다.
- 지어낸 수치·수상·고객·회사·프로젝트·자기 칭찬 금지. 빠진 것은 빈칸으로 두고 `placeholder: true`로 표시하며 목록으로 남긴다. 공개 전에 채우거나 그 구간을 뺀다. content.md의 가짜 프로젝트 만들기 안내와 이름만 있을 때의 직무 기본값("independent designer & creative developer")을 지웠다.
- 필드 이름 `placeholder`는 ship.md·photos.mjs와 맞추려고 그대로 두고 뜻만 "채워야 할 빈칸"으로 바꿨다.
- 이미지가 작업물인 직군에서 무료 사진을 쓰는 흐름은 소유자 동의를 먼저 받게 했고, 본인 작업물처럼 보이게 쓰지 않는다고 적었다.

### 8. 움직임 스택
- GSAP·Lenis·WebGL·로더·전환은 그대로 다룬다. 기본은 준비된 키트(`references/engine.md`)이고, 처음부터 만들지 않는다고 Stack 절에 적었다.
- 동작 줄이기에서는 engine이 부드러운 스크롤·GL·로더를 끈다(기존 Hard rule 유지).
- 로더·WebGL·페이지 전환, 가만히 있을 때의 움직임은 천장의 선택으로 바꿨다("Scale the theatre", Phase 3의 5·6번).

## 일부러 남긴 흔적
- `art-direction.md`, `typography.md`, `webgl.md`(생성 파일, 원본 `tests/_gen/webgl.tpl.md`)의 "SOTD", "Site of the Day"는 패턴을 어디서 관찰했는지 밝히는 출처다. 점수나 구간이 아니라서 두었다.
- Phase 1 콘셉트 고르기의 1–5점(`awwwards/SKILL.md`, `concepts.md`)은 만드는 쪽이 후보 셋 중 하나를 고르는 도구라 두었다. 비평가 점수와 무관하다.
- Orchestrator가 고친 것(skill-manage 범위 밖):
  - `.claude-plugin/marketplace.json`의 jury description을 "Review any website … No scores."로 바꿨다.
  - `.github/ISSUE_TEMPLATE/bug_report.yml`의 "/jury output (the score card)"를 "(the card)"로 바꿨다.
  - `.gitignore`에 `!/CHANGES-celan.md`를 더했다. `/*`가 루트의 새 파일을 모두 무시하기 때문이다.
- README의 설치 명령, plugin marketplace 주소, CI 배지, 이슈 링크를 fork(`ValseLee/awwwards-skills`)로 바꿨다. 첫 화면에 fork라는 안내와 이 파일 링크를 더했다. marketplace.json의 homepage·repository도 fork로 바꿨다.
- 그대로 둔 것: marketplace 이름 `juliobsz`(그래서 plugin 이름은 `awwwards@juliobsz`, `jury@juliobsz` 그대로다), author, LICENSE의 저작권 표기.

## 검증 (2026-11-30)
| 명령 | 결과 |
|---|---|
| `python3 tests/_gen/build.py` | 생성 4개와 사본 5개를 다시 씀. 내용이 바뀐 것은 `awwwards/references/quality-bar.md`뿐 |
| `python3 tests/_gen/build.py --check` | ok: references match the fixtures, and every copy matches its source |
| `for f in */scripts/*.mjs; do node --check "$f"; done` | 11개 모두 ok |
| `node tests/audit/check.mjs` | ok (15 findings as expected) |
| CI "Validate SKILL.md frontmatter"(로컬 `node -e`) | ok awwwards, ok jury |
| CI "Validate plugin marketplace"(로컬 `node -e`) | ok awwwards, ok jury |
| `rg -n "calibration\|\+ ?1\.1\|Honorable\|Site of the Day\|SOTD\|invoke_subagent\|8 or above" jury awwwards README.md` | art-direction.md 3줄, webgl.md 1줄, typography.md 1줄(모두 위 "일부러 남긴 흔적"의 출처 표기) |

돌리지 않은 것:
- `tests/smoke.mjs`: fixture 빌드가 필요하고, 이번 변경은 문서만 바꿨다.
- CI "skills CLI finds every skill"(`npx skills add . --list`): 외부 패키지를 받아야 해서 돌리지 않았다. 폴더와 frontmatter `name`은 바꾸지 않았다.
- 바꾼 brief로 실제 비평가 세션을 띄운 판정: 2026-11-30 시연 포트폴리오 11곳에 사이트당 새 세션 1석으로 돌렸다. 11장 모두 card 형식대로 나왔다(바닥 표, Claims to check, Generic tells seen, 4기준·개발 6영역 관찰, 고칠 목록). 결과는 이 저장소 밖의 수업 자료 폴더에 있다.
