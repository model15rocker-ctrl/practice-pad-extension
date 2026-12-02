# 인수인계: 카피 연습 패드 for YouTube

새 대화(새 프로젝트)에서 이어서 작업하기 위한 정리입니다. 이 파일을 새 프로젝트에 첨부하거나, 아래 깃허브 주소를 알려 주고 "이 파일을 읽고 이어서 하자"라고 하면 됩니다.

- 기준일: 2026-12-02
- 현재 버전: **0.6.0**
- 저장소: https://github.com/model15rocker-ctrl/practice-pad-extension (공개, main 브랜치)
- 파일: `manifest.json`, `pad.js`(콘텐츠 스크립트 1개, 약 900줄), `HANDOVER.md`(이 문서)

---

## 1. 무엇을 만들고 있나

기타 카피 연습용 도구. MasterFlow 같은 개념(구간 반복 + 단계별 속도 올리기 + 손 안 떼고 조작)을 **유튜브 영상**으로 하는 것.

### 사용자 요구 (지금까지 확정된 것)
- 유튜브 링크로 열기. 퍼가기 차단된 영상(예: Mr. Tabs "Black Sabbath - Paranoid - Guitar Tab (remake)", ID `B2R3WZXzsNA`)도 되어야 함
- **속도 조절이 핵심** (음정 유지)
- A·B 구간 반복, 단계별 자동 속도 올리기
- 곡(영상)별로 구간을 여러 개 이름 붙여 저장, 구간마다 속도도 저장, 여러 곡 저장
- A·B 지정 편하게: 버튼 하나로 A→B, 늦게 누름 보정, 막대로 잡기
- 영상이 화면을 꽉 채우고 조작 UI는 작게
- 재생목록 표시(썸네일 포함)
- 바탕화면 아이콘 → 저장된 곡 목록 → 클릭하면 크롬 유튜브로 열려 바로 연습
- "방금 5초 다시" 기능은 **필요 없다고 해서 뺐음**
- 곡 전체 막대는 **이동(스크럽)만**. 여기서 A·B가 생기면 안 됨

### 사용자 환경
- PC: Windows, 크롬 사용 (`C:\Program Files\Google\Chrome\Application\chrome.exe`)
- 폰: 갤럭시 S25 (One UI 8.5, Android 16), YouTube Premium 구독
- 응답은 한국어, 짧고 바로 쓸 수 있게

---

## 2. 왜 브라우저 확장 방식인가 (거쳐 온 길)

| 시도 | 결과 |
|---|---|
| 웹 앱 (GitHub Pages `model15rocker-ctrl.github.io`, YouTube IFrame API) | 퍼가기 차단 영상(오류 101/150/153)은 재생 불가 |
| 안드로이드 앱 (`practice-pad-android` 저장소, MediaSession으로 유튜브 앱 조종) | 재생/정지/이동은 되지만 **유튜브 앱이 속도 변경을 거부** → 핵심 기능 불가. 설치도 삼성 자동 차단·Play 프로텍트에 막힘 |
| 화면 녹화·저장 방식 | 유튜브 약관·제작자 차단 때문에 하지 않기로 함 |
| **브라우저 확장 (현재)** | youtube.com의 `<video>`를 직접 조종 → 속도·반복 모두 가능, 퍼가기 차단 영상도 됨 |

모바일: 안드로이드 파이어폭스는 Mozilla 공식 부가기능 사이트(AMO)에 **공개 등록된** 확장만 설치 가능(미등록은 Nightly만). AMO 등록은 사용자가 Mozilla 계정을 직접 만들어야 해서 아직 안 함. `manifest.json`에 `gecko`/`gecko_android` 설정은 이미 들어 있음.

---

## 3. 현재 기능 (0.6.0)

### 연습 화면 (영상 페이지 `/watch?v=`)
- 유튜브 플레이어를 화면 꽉 채움(조상 요소에 `pp-anc`, 플레이어에 `pp-player` 클래스 + `html.pp-full` CSS). 아래에 높이 약 100px 조작 줄
- 조작 줄 구성
  - 위: **곡 전체 막대** — 누르거나 끌면 이동만. 저장한 구간은 파란 칸 + 이름, 파란 칸 누르면 그 구간 불러오기. 구간 밖으로 이동하면 반복 자동 꺼짐
  - 가운데: **확대 막대** — 구간 앞뒤만 크게. A·B 손잡이 끌어서 미세 조정, 빈 곳 끌면 새 구간
  - 아래 버튼: ⟲ 구간 처음 · ▶ 재생 · A·B 찍기(한 번 A, 한 번 더 B) · ⌫ 구간 지우기 · − 속도% + · ☰ 재생목록(있을 때만) · ⋯ 더보기 · ✕ 닫기
- ⋯ 더보기(영상 위로 펼쳐짐): 속도 ±1/±5, 100%, 반복 ON/OFF, ＋ 저장, 📁 구간(이 곡 구간 / 곡 목록), ⚙ 설정, ⛶ 전체화면
- ⚙ 설정: 단계별 속도 올리기(시작%·목표%·올림%·몇 번마다), 늦게 누름 보정(0/0.15/0.3/0.5초, 재생 중 A에만 적용, 속도 비례), 반복 사이 쉬기·카운트인 삑 소리, A/B ±0.05/±0.5초 미세 조정
- ✕로 닫으면 원래 유튜브 화면 + 오른쪽 아래 "🎸 연습 화면" 버튼(다시 열기). 열림/닫힘 상태는 저장됨
- 유튜브 자체 진행 막대에도 현재 구간을 주황색으로 표시
- 광고 중에는 속도를 건드리지 않음. 유튜브가 속도를 되돌리면 다시 적용
- 재생목록(`list=` 있을 때): 넓은 화면(900px 이상)은 오른쪽에 붙음(영상 폭 줄임), 좁은 화면은 ☰로 열고 고르면 닫힘. 썸네일(`i.ytimg.com/vi/<id>/mqdefault.jpg`)·재생시간·채널명 표시

### 키보드 / 블루투스 페달
| 키 | 동작 |
|---|---|
| ← / PageUp | 구간 처음부터 |
| → / PageDown | 재생/정지 |
| Enter / M | A·B 찍기 |
| Delete | 구간 지우기 |
| [ / ] | A만 / B만 |
| + − / ↑ ↓ | 속도 ±5% |

연습 화면이 열려 있을 때만 동작, 입력칸에서는 무시, 캡처 단계에서 가로채 유튜브 단축키와 안 겹침.

### 내 연습 목록 (`https://www.youtube.com/#pp-library`)
- 저장한 곡을 카드로(썸네일, 제목, 구간 수, 마지막 연습일), 최근 순, 검색칸
- 곡 클릭 → 마지막 구간으로 열림. 구간 버튼 클릭 → 그 구간·속도로 열림(열기 전에 저장소의 `cur/A/B/rate`를 바꾸고 이동)

### 바탕화면 (사용자 PC)
- `C:\Users\model\Desktop\기타 연습.lnk` — 대상 `cmd.exe /c start "" chrome "https://www.youtube.com/#pp-library"`(최소화 창), 아이콘 `C:\Users\model\Desktop\카피 연습 패드\guitar.ico`
- `C:\Users\model\Desktop\카피 연습 패드\` — `manifest.json`, `pad.js`(0.6.0), `guitar.ico`
- .lnk는 리눅스 쪽에서 `pylnk3`로 만들어 넣었음

---

## 4. 저장 구조 (chrome.storage.local, 확장 없을 땐 localStorage)

| 키 | 내용 |
|---|---|
| `pp:cfg` | `{gap, ci, trStart, trTarget, trStep, trEvery, open, lat}` |
| `pp:v:<영상ID>` | `{A, B, rate, loopOn, secs:[{n:이름, A, B, r:속도%}], cur:지금 구간 번호(-1=저장 안 된 구간), title}` |
| `pp:lib` | `{<영상ID>: {t:제목, n:구간 수, u:마지막 연습 시각}}` |

- 곡 구분은 URL의 `v=` 11자리 ID (www/m, `&t=`, 재생목록 주소 모두 같은 곡)
- 저장한 구간을 불러온 뒤 A·B·속도를 바꾸면 그 구간에 자동 반영. 새로 A를 찍거나 막대로 새 구간을 잡으면 `cur=-1`(새 구간)
- **주의:** 압축해제 확장은 불러온 폴더 경로마다 ID가 달라 기록이 따로임. 업데이트는 같은 폴더에 파일을 덮어쓰고 ↻만. 확장 삭제하면 기록 삭제됨. PC와 폰은 공유 안 됨

---

## 5. 개발·배포 방법 (이 환경에서 쓰던 요령)

- 작업 파일은 클라우드 작업공간 `/home/claude/ext/`에 두고, 끝나면 깃허브에 올리고 zip(`practice-pad-extension-<버전>.zip`)으로 전달
- **깃허브 업로드:** `gh`/git 인증이 없어서, 내장 브라우저로 `github.com/.../edit/main/pad.js`를 열고
  1. 편집기 클릭 → `ctrl+a` (반드시 `document.activeElement`가 `cm-content`인지 확인. 포커스 없이 붙여넣으면 내용이 두 배로 들어감)
  2. javascript_tool에서 `String.raw` 템플릿에 내용을 넣고(백틱은 `⟦B⟧`로 바꿔 넣고 `.replaceAll('⟦B⟧', String.fromCharCode(96))`, `${`는 쓰지 않기) `ClipboardEvent('paste')`를 `.cm-content`에 보냄
  3. "Commit changes..." → "Commit changes"
  4. 커밋 해시로 `raw.githubusercontent.com/.../<해시>/pad.js`를 받아 `cmp`로 확인(main 주소는 몇 분 캐시됨)
  - 한 줄만 고칠 땐: 줄 클릭 → End → shift+Home → 그 선택 위에 paste
- **실제 유튜브에서 시험:** 확장 없이도 내장 브라우저에서 주입 가능. 유튜브는 Trusted Types를 강제하므로
  ```js
  const t = await (await fetch('https://raw.githubusercontent.com/model15rocker-ctrl/practice-pad-extension/<해시>/pad.js')).text();
  const p = trustedTypes.createPolicy('ppload' + Date.now(), { createScript: s => s });
  (0, eval)(p.createScript(t));
  ```
  (이때 저장소는 localStorage라 www/m 기록이 따로임). pad.js 안의 innerHTML도 Trusted Types 정책(`practicePad`)을 거침
- **로컬 시험:** Playwright + 가짜 유튜브 페이지(`/tmp/run*.py`), 시험 영상은 `ffmpeg`로 만든 webm을 blob URL로(그래야 seek 됨)
- 내장 브라우저 창이 가려져 있으면 `requestAnimationFrame`이 멈춤 → 그래서 `setInterval(tick, 100)` 보조 루프가 있음
- 사용자 PC 파일: 연결된 폴더는 `C:\Users\model\Desktop`(+ AVD 폴더 2개). 문서 폴더 요청은 자동 거부됐었음
- 크롬 화면은 컴퓨터 제어로 클릭 불가(브라우저는 읽기 전용) → 크롬 설정·설치 클릭은 사용자가 직접

---

## 6. 남은 일 / 아이디어

- [ ] 사용자 PC 크롬에 0.6.0이 실제로 적용됐는지, 바탕화면 아이콘이 잘 열리는지 사용자 확인 필요
- [ ] 폰(갤럭시 S25)에서 쓰기: AMO 공개 등록(사용자가 Mozilla 계정 생성) 후 안드로이드 파이어폭스에 설치. 등록용 zip·설명문은 준비해 줄 수 있음
- [ ] 기록 백업/불러오기(파일로 내보내기), PC↔폰 공유(`chrome.storage.sync` 또는 파일)
- [ ] 유튜브 화면 구조가 바뀌면 선택자 점검: 재생목록(`ytd-playlist-panel-video-renderer`, `ytm-playlist-panel-video-renderer`), 진행 막대(`.ytp-progress-bar`, `.ytChapteredProgressBarHost`)
- [ ] 구간 반복 중에는 곡 끝까지 안 가서 유튜브 재생목록 자동 다음 곡이 안 됨(의도된 동작, 필요하면 옵션화)

## 7. 예전 결과물 (참고용, 지금은 안 씀)
- 웹 앱: https://model15rocker-ctrl.github.io (저장소 `model15rocker-ctrl.github.io`)
- 안드로이드 앱: 저장소 `model15rocker-ctrl/practice-pad-android` (GitHub Actions로 APK 빌드, 에뮬레이터 `Pixel_7_API_36` "Galaxy S25 (similar)"에서 시험)
