# ai-office — 푸우링 1인 AI 회사 2D 픽셀 사무실 (공개용)

1인 AI 회사의 2D 픽셀 오피스를 브라우저에서 볼 수 있게 올려 둔 **공개 요약 전용** 저장소입니다.

- `index.html` — 픽셀 오피스 화면 (정적 스냅샷 + 아래 `status.json`을 읽어 상태를 자동 반영)
- `status.json` — 비공개 저장소 `ttl2660-del/brain`의 최근 커밋 **제목·SHA·시각 5건**과 화면에 보여 줄 공개 요약만 담은 파일 (개인정보·개인 파일 내용 0건)
  - 선택 필드 `stations[id].state` (`working|sleeping|overworked|away`) — 방 상태·배지·캡션·칩 반영
  - 선택 필드 `stations[id]` 라이브 상세 — 방(멤버) 카드를 누르면 열리는 상세 패널에 표시: `current_task`(+`current_task_file`/`current_task_status`/`current_task_time` — `진행중/*/*.md`에서 그 AI가 맡은 최신 활성 문서 제목), `last_commit_sha`/`last_commit_msg`/`last_commit_time`, `recent_items` (최근 커밋 3건), `approvals_pending`/`approval_items`·`milestones` (ceo — 결재 대기 수·확정 일정)
  - 선택 필드 `meeting` (`{active, topic, members:[pudding|muse|anti|codex|claude|ceo]}`) — **MEETING · 대회의실** 소집 연출 (참석 AI는 자기 방을 비우고 대회의실 테이블에 착석)
  - 회의 상태가 바뀔 때 참석 AI가 **자기 방 문 → FOYER 중앙 복도 → 대회의실 문 → 좌석**(나갈 땐 반대)까지 걸어가는 **복도 보행 애니메이션 v2** — 데스크톱은 좌우 복도, **모바일(≤959px)은 중앙 세로 복도**를 따라 작은 픽셀 워커가 걸어갑니다. 모바일은 상태 변화(과로→휴게실·후크 대기→당직실·밤 잠→숙직실, 복귀) 때도 같은 워커가 지원동과 방 사이를 걷습니다. 첫 로드·`prefers-reduced-motion`은 즉시 착석
  - 선택 필드 `rooms` (`break`, `oncall`) — 지원동(BREAK · 휴게실 / ON-CALL · 당직실) 표시. `oncall`은 **후크 대기 중인 당직자만** 착석(최근 커밋으로 업무 중이면 자기 책상 복귀 = `업무 복귀`)
  - 선택 필드 `metrics` — 3앱 콘솔 실측(누적·DAU·증감·추이·기준 시각·출처 커밋)을 **3앱 숫자판 미니카드·상세 모달**에 반영
  - 선택 필드 `whiteboard` — 신년 회의 상정 **TOP 5** 안건(제목·분야·MVP·선결/중단 기준)을 **화이트보드 미니카드·상세 모달**에 반영
  - 키가 없거나 값이 비면 정적 스냅샷으로 자동 폴백
- 방 구성: CEO 대표실 · 푸딩실 · 뮤즈실 · 안티실 · 코덱스실 · 클로드실 + **MEETING 대회의실** + 지원동 3실(**BREAK 휴게실 · ON-CALL 당직실 · DORM 숙직실**)
- **실시간 한국 시간(KST, Asia/Seoul) 자동 연동**: 기본은 `자동` 모드로, 벽시계 바늘(시·분·초)이 실제 KST 시각을 따라 1초마다 움직이고 낮/밤이 자동 전환됩니다. **낮 = 07:00~19:00 KST**(밝은 창·햇살, 자는 AI는 각자 책상에서 zzz, 숙직실 빈 침대) · **밤 = 19:00~07:00 KST**(밤하늘·달·따뜻한 램프, 자는 AI는 `DORM · 숙직실`). 30초 이내 재확인으로 07:00/19:00 경계를 넘으면 화면이 자동으로 부드럽게 전환됩니다.
- 상단 테마 버튼(`자동 · HH:MM`): 누를 때마다 `자동(실시간) → 지금과 반대 미리보기 → 나머지 미리보기 → 자동` 3단계 순환. 미리보기 중에는 `낮 미리보기` / `밤 미리보기`로 표시되고 초록 점이 꺼지며, 다시 누르면 실시간 자동으로 돌아옵니다.
- 모바일(≤959px, 390×844): 대회의실 카드 안에 **미니 회의 테이블**(뒤 3석·앞 3석, 빈 의자 유지), 지원동 카드 안에 **멤버 스프라이트 + 짧은 이름**(없으면 빈 소파/침대 글리프). 푸딩이 과로면 휴게실에 `푸딩 🍪☕` 표시
- 브라우저 콘솔에서 `window.__aiOfficeSetMeeting({active:true, topic:"…", members:["pudding","muse","codex"]})`, `window.__aiOfficeSetState(id, "overworked")`, `window.__aiOfficeSetRooms(…)`, `window.__aiOfficeSetMetrics(…)`, `window.__aiOfficeSetWhiteboard(…)` 로 미리보기 가능
- `window.__aiOfficeWalkDemo()` (또는 대회의실 카드의 **🚶 회의 이동 데모 보기** 버튼) — 보행 애니메이션을 양방향으로 잠깐 재생한 뒤 원래 회의 상태로 되돌립니다. `__aiOfficeSetMeeting(cfg, {animate:true})` 로 첫 호출부터 애니메이션 강제 가능

## 통합판 (2027-01-01 · 단일 화면 · `v2/` 정리)

- 별도 `v2/` 대시보드와 중첩 iframe을 없애고 이 `index.html` 하나로 통합했습니다(같은 날 `v2/` 삭제). 기존 10방 픽셀 오피스 엔진(방 10개 · 대회의실 · 지원동 3실 · 보행 · KST 자동 낮/밤)은 그대로입니다.
- **상단 대표 관제 KPI 4칸** — `status.json` 실데이터만 표시하고 값이 없으면 `—`: `결재 대기`(`stations.ceo.approvals_pending`) · `작업 중 AI`(`stations.*.state === 'working'` 개수) · `앱인토스 누적`(`metrics.total`, 있으면 `metrics.total_delta` 배지 `+14`) · `다음 일정`(`stations.ceo.milestones[0].short` + `label`). `지연 · 대기 · 트래커 완료`처럼 `status.json`에 없는 값은 계산해 넣지 않습니다(트래커는 노션 DB 영역).
- **데이터 신선도 필** — `updated_at_kst` 기준 30분 이내면 초록(`실시간 연결`), 30분을 넘거나 요청이 실패하면 앰버(`지연` / `연결 실패`).
- **5분 자동 갱신 + 수동 `↻ 새로고침`** — 주기 갱신은 텍스트·배지·상태 속성만 제자리에서 갱신하고 `#walkerLayer` · 방 SVG · 좌석은 다시 그리지 않습니다(보행·애니메이션 유지).
- **하단 접기(`<details>`)** — 데스크톱은 열림, 모바일(≤959px, 390×844)은 기본 접힘.
  - `👥 직원별 카드 (진행 · 최근 작업)` — `state` · `label` · `note` · `current_task` · `recent_items`(대표는 `approvals_pending`/`approval_items`/`milestones`). 상태 필터 `전체 / 작업 중 / 대기 / 자리 비움` + 카드·커밋 검색. 방 상세 드로어의 `👥 하단 직원 카드에서 보기`로 해당 카드로 이동합니다.
  - `🕒 최근 GitHub 커밋 피드 (5건)` — `recent_commits` 5건(SHA · 시각 · 제목), `GitHub 공개 요약 기준` 라벨. `status.json`에서 온 문자열은 전부 `textContent`로만 렌더링합니다(HTML 주입 없음).
- 외부 네트워크 요청 없음 — 같은 저장소의 `status.json`만 읽습니다. 콘솔에서 `window.__aiOfficeRefreshStatus()`(즉시 재요청), `window.__aiOfficeOpenCard(id)`(직원 카드 열기)로 확인할 수 있습니다.

## 이 저장소에 없는 것

- 개인정보, 연락처, 계좌·토큰 같은 비밀값, 비공개 문서 본문은 **일절 담지 않습니다**.
- `status.json`은 커밋 메타데이터(SHA·시각·제목)와 화면 표시용 짧은 공개 요약(활성 문서 제목, 3앱 콘솔 수치, 신년 회의 TOP 5 안건)만 사용하며, 비공개 문서 본문·개인정보는 내보내지 않습니다.
- 원본이 비공개 저장소 `brain`의 main에 푸시되면 GitHub Actions(`OFFICE_TOKEN` secret 등록 후)가 이 파일을 자동으로 갱신합니다.

공개 주소: https://ttl2660-del.github.io/ai-office/

<!-- Pages build trigger 2026-12-31 -->
