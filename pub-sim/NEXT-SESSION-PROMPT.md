# 다음 세션 프롬프트 — 홀덤펍 점장 1.9 「차분하게」 뒤

> 이 파일을 새 세션에 그대로 붙여 넣는다. 매번 **새로 쓴다** — 지난 지시 위에 덧붙이지 않는다.

---

## 0. 먼저 할 것 — 지난 세션이 남긴 일

1. **1.9 를 마무리하고 게시한다** — 코드는 커밋 · 푸시돼 있지만(`VERSION = '1.9'`) **아직 게시하지 않았다**(폰 링크는 1.8, Version 27).
   - 회귀 점검 17개는 통과했다. **`tools/watch.js` 하나가 실패** — 66줄 `document.querySelector('#watch [data-wcall]').click()` 이 null. 플레이 보기 중에 `G.__case(0)` 로 그 테이블에 호출을 만든 뒤 400ms 안에 「🚨 판정하러 가기」 버튼이 안 보였다.
   - 의심: 1.9 에서 넣은 것 — `renderWatch` 의 「할 일 N」 배지(`G.tasks.length && !t.call`) 근처, `body.watching` CSS, 또는 200ms 다시 그리기 간격. 그 테이블이 재편으로 닫혔을 가능성도(1.8 때도 한 번 그랬다). `node tools/watch.js` 로 다시 보고, 고칠 게 게임이면 고치고 테스트면 기다림을 늘린다
   - 이벤트 점검 · `autoplay.js 2 human` 은 지난 세션에 이미 통과(오류 0 · 두 날 우승자). **남은 건 watch.js 하나** → 고치면 게시 → `DESIGN.md` §35 에 결과
2. **사용자에게 1.9 소감을 받는다** — 사용자는 「복잡하다」(1.7) → 「정신없다」(1.9)고 했다. **새 기능보다 차분함 · 깔끔함이 먼저**. 질문은 `DESIGN.md` §35 끝.
   - 「새로운것들」이면 §30 기획안의 남은 후보(E 2층 확장 · G 손님 사연)에서 `AskUserQuestion` 으로 고르게 한다. 단, 화면에 한 번에 보이는 것을 늘리지 않는 방식으로
3. **ECC** 로 진행한다 — `.claude/` 에 설치(사용법 `.claude/ECC-사용법.md`).
   - 흐름: **계획 → 구현 → `tools/` 자동 점검 → code-reviewer 에이전트(백그라운드) → 지적 반영 → 커밋 · 푸시 → 게시**
   - GateGuard: 첫 Bash · 파일 첫 수정 · 새 파일 전에 「사실(쓰는 곳 · 바뀌는 것 · 데이터 꼴 · 사용자 지시 원문)」을 밝히라고 막는다. 「검색」은 **Grep/Glob 도구**로 해야 인정되고, 같은 묶음으로 보낸 검색은 안 친다(먼저 검색, 다음에 편집). 밝힌 뒤 같은 명령을 그대로 다시 보낸다. 여러 편집을 한 번에 보내면 첫 편집만 막히고 나머지는 들어가기도 한다 — 결과를 확인
   - `sed`/스크립트로 고친 파일을 편집 도구로 다시 고치려면 그 줄을 `Read` 로 다시 읽는다

## 1. 프로젝트 · 브랜치

- 레포 `snosnosno/dealer-master`. 게임은 **`pub-sim/`** — 딜러마스터와 **별도 게임**, 빌드 없음
  - `index.html` · `game.js`(약 4,800줄, ES5 IIFE) · `vendor/three.min.js`(r149, MIT)
  - `DESIGN.md` — 설계 정본(§9~§35). 실행 · 배포는 `README.md`
  - `tools/` — `build-artifact.py` · `autoplay.js`(perfect · **human** · random, `AP_LOG` · `AP_RIVAL` · `AP_SPEED`) · `watch.js` · `ach.js` · `spot.js` · `rival.js` · `story.js` · `cases.js` · `drill.js` · `events.js` · `staff.js` · `growth.js` · `week.js` · `release.js` · `decor.js` · `table.js` · `av.js` · `weekend.js` · `noshow.js`
- **브랜치**: `claude/wizardly-turing-61nkca`(1.4.1~1.9). 새 세션이 다른 브랜치로 열리면 그 브랜치에 이 브랜치를 병합하고 거기서 일한다
- 폰 링크(비공개 Artifact): **https://claude.ai/artifact/K1UXZgBs2dT8LTZvX9X9BP** — 지금 게시된 것은 **1.8**(Version 27)

## 2. 지금 게임 (1.9 까지 — 다시 만들지 마라)

- 3D 홀덤펍. 점장을 탭 · WASD 로 걸려 플로어 판정 · 아나운스 · 밸런싱 · 청소. 판정 중 시간 정지
- 하루: 오픈 준비 → 영업 18:00~02:00 → 레지 정산 → 보고서. 주간 캠페인 · 8주 시즌(평판 85 + 자금 1,500만) · 단골 12명 · 예약
- 8~14판: 돌발 7종 · 직원 깊이 · 꾸미기 · 테이블(족보 · PLO8) · 그래픽 · 사운드 · 성장 · 난이도 곡선 · 주간 도전 · 쇼다운 연출
- 1.0~1.4: 설정 · 일시정지 · 도움말 · 기록 · 리디자인 · 케이스 판정 27종 · 도감 · ⚡ 막대 · 연습실 / 1.4.1 선택지 길이 · 1.4.2 작은 폰 · 시즌 1,500만
- **1.5**: 🎖️ 업적(지금 38) · 칭호 · 🔍 딜러 실수 잡기(`spot`) · 🥊 라이벌 「로열 라운지」
- **1.6**: 📖 단골 이야기(여섯 × 3막) · 🏆 시즌 포인트 · 8주마다 챔피언십
- **1.7 「정리」**: 📬 소식함 · 탭 넷(가게 · 사람 · 오늘 밤 · 단골 + 작은 칸) · 마감 보고서 요약 + 「📋 자세히」
- **1.8**: 📺 테이블 플레이 보기(라벨 「📺 보기」 · 정보 창 버튼 — 카메라 가까이 + 스트릿 · 보드 · 좌석 · 지난 핸드 홀카드, 시간이 흐른다)
- **1.9 「차분하게」**: 할 일 카드 셋까지(급한 순) + 「+N건 더」 · 호출이 둘 밀리면 새 호출 없음 · 할 일 넷 이상이면 쏟은 음료 미룸 · 떠오르는 글자 넷까지 · 잡담 덜(30~70초 · 동시에 둘) · 딜러 피로 막대는 지쳤을 때만 · 플레이 보기 중엔 판만(「할 일 N」 배지) · 오픈 준비 목표 한 줄

## 3. 다음 후보

- 사용자 답에 따라: 할 일 셋이 적은가/많은가(`TASK_MAX`) · 호출 빈도(`startHand` 의 `callsOpen < 2` · 확률) · 잡담(`tickTalk`) · 플레이 보기에 더 보여 줄 것(칩 스택 · 베팅 액션 — 액션 시뮬레이션은 지금 없다, 만들면 큰 일)
- 「아직 복잡/정신없다」면: 첫 주엔 업적 띠 · 주간 도전 · 라이벌을 숨겼다가 차례로 연다 · HUD 버튼 줄이기 · 오픈 준비를 「⚡ 바로 영업」 하나로
- 밸런스(사람 없이 잴 것): 라이벌 2주차 이후 승패(14일 실행이 재시작으로 두 번 끊겼다 — `AP_LOG` 로 하루마다 남긴다) · 시즌 1,500만이 몇 주차에 닿나

## 4. 지켜야 할 것

- **화면에 한 번에 보이는 것을 늘리지 않는다**(1.7 「복잡」 · 1.9 「정신없다」). 새 결정은 📬 소식함에, 새 숫자는 접힌 「이번 주」 · 「자세히」에. 영업 중 할 일을 늘리지 않는다
- **합법 운영**: 매출은 참가비 · 음료 · 예약 보증금 · 믹스 참가비뿐. 시상은 트로피 · 시드권. 칩 환전 · 현금 시상 · 상품권은 게임 안에도 없다(이벤트 오답으로만). 라이벌도 같다. 직원 채용에 실제 구인 · 매칭 표현 금지
- **판정 근거**: TDA 케이스 문서는 「원문 확인 전」. 원문 대조 안 된 규칙은 출제하지 않는다. 족보 · 셈(`spot`)은 된다
- **화면에 답 노출 금지** — 선택지는 섞고 「권장」 없음. 선택지 길이 · 숫자 크기 순서도 답이 된다(§28 · `tools/spot.js` 방식으로 잰다). 남의 홀카드는 판 도중에 보여 주지 않는다
- HUD 에 블라인드 금액 · 레벨 번호를 띄우지 않는다
- 사용자가 좋아한 것: 직접 걷기 · 정시 아나운스 · 세팅 단계 · 공부가 되는 퀴즈 · 연출 · 긴장감 · 결정감 · 조금씩 오르는 난이도 · 판을 보는 것. 싫어한 것: 너무 바쁨 · 말풍선이 가림 · 답이 보이는 것 · 복잡함 · 정신없음
- 모바일 우선(iPhone SE 568px 도 판정 창이 스크롤 없이) · `prefers-reduced-motion` · 색은 토큰. UI 문구 · 커밋 메시지는 한국어
- 자동 점검 훅은 `window.__pub`(= `G`), 열린 문제는 `G.current.correct`. 훅: `__watch · __story · __champ · __report · __achs · __checkAch · __openAch · __achGot · __spotGen · __spotCall · __rival · __prep · __save · __best · __cmp · __case · __open · __weekly`

## 5. 검증 · 게시 절차

```bash
cd pub-sim
node -e "new Function(require('fs').readFileSync('game.js','utf8'))"   # 문법
node tools/watch.js; node tools/ach.js; node tools/spot.js; node tools/rival.js; node tools/story.js
node tools/cases.js; node tools/drill.js; node tools/events.js handle; node tools/events.js timeout
node tools/staff.js; node tools/growth.js; node tools/week.js; node tools/release.js; node tools/decor.js; node tools/table.js; node tools/av.js; node tools/weekend.js; node tools/noshow.js
node tools/autoplay.js 2 human            # errors [] · 두 날 모두 우승자 · clickMiss 적게
python3 tools/build-artifact.py <스크래치패드>/pub-artifact
cp game.js <스크래치패드>/pub-artifact/game.js; mkdir -p <스크래치패드>/pub-artifact/vendor; cp vendor/three.min.js <스크래치패드>/pub-artifact/vendor/
```

- **긴 점검은 분리 실행**: 컨테이너가 자주 재시작돼 백그라운드 작업이 사라진다. 위 목록을 셸 스크립트로 만들어 `nohup` 으로 띄우고, 도구마다 한 줄씩 로그 파일에 남긴다. 자동 플레이는 `AP_LOG=파일` 로 하루마다 남는다
- 클라우드 컨테이너는 소프트웨어 그래픽(약 8~10fps) — `autoplay.js` 가 fps 를 재서 배속 3(하루 약 10분). `clickMiss` 가 많으면 결과를 믿지 마라. 1.9 부터 봇은 보이는 할 일 카드(셋)만 누른다
- 점검 도구는 실행한 폴더에 스크린샷을 남긴다 — 스크래치패드에서 실행. 접힌 칸(「이번 주」 · 「자세히」) 안 글은 `innerText` 가 비니 `textContent` 로 읽거나 펼친 뒤 읽는다
- 게시: Artifact 도구로 `<스크래치패드>/pub-artifact/index.html` 을 publish, `files` 에 `{"game.js": …, "vendor/three.min.js": …}`, **url 은 위 링크**, `label` 「1.9 — …」(이후 1.9.x, game.js 의 VERSION 도 함께)
- 새 대화에서는 먼저 `action: "read"` 로 읽고, 게시된 `game.js` 도 `path: "game.js"` 로 읽는다(안 읽으면 게시가 막힌다). 레포 커밋의 sha256 과 같은지 확인

## 6. 끝나면

`DESIGN.md` 에 §36~ 로 게이트 답 · 변경 · 자동 점검 결과를 남기고, 사용자에게 링크와 다음 질문을 짧게 준다(사용자는 긴 보고를 힘들어할 수 있다 — 핵심 몇 줄). 이 파일을 다음 세션용으로 **새로 쓴다**.
