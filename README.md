# ai-office — 푸우링 1인 AI 회사 2D 픽셀 사무실 (공개용)

1인 AI 회사의 2D 픽셀 오피스를 브라우저에서 볼 수 있게 올려 둔 **공개 요약 전용** 저장소입니다.

- `index.html` — 픽셀 오피스 화면 (정적 스냅샷 + 아래 `status.json`을 읽어 상태를 자동 반영)
- `status.json` — 비공개 저장소 `ttl2660-del/brain`의 최근 커밋 **제목·SHA·시각 5건**만 담은 요약
  - 선택 필드 `stations[id].state` (`working|sleeping|overworked|away`) — 방 상태·배지 반영
  - 선택 필드 `meeting` (`{active, topic, members:[pudding|muse|anti|codex|claude|ceo]}`) — **MEETING · 대회의실** 소집 연출 (참석 AI는 자기 방을 비우고 대회의실 테이블에 착석)
  - 회의 상태가 바뀔 때 참석 AI가 **자기 방 문 → FOYER 중앙 복도 → 대회의실 문 → 좌석**(나갈 땐 반대)까지 걸어가는 **복도 보행 애니메이션 v2** (데스크톱 ≥960px·모바일 ≤959px은 살짝 hop, 첫 로드·`prefers-reduced-motion`은 즉시 착석)
  - 선택 필드 `rooms` (`break`, `oncall`) — 지원동(BREAK · 휴게실 / ON-CALL · 당직실) 표시
- 방 구성: CEO 대표실 · 푸딩실 · 뮤즈실 · 안티실 · 코덱스실 · 클로드실 + **MEETING 대회의실** + 지원동 3실(**BREAK 휴게실 · ON-CALL 당직실 · DORM 숙직실**)
- 브라우저 콘솔에서 `window.__aiOfficeSetMeeting({active:true, topic:"…", members:["pudding","muse","codex"]})`, `window.__aiOfficeSetState(id, "overworked")`, `window.__aiOfficeSetRooms(…)` 로 미리보기 가능
- `window.__aiOfficeWalkDemo()` (또는 대회의실 카드의 **🚶 회의 이동 데모 보기** 버튼) — 보행 애니메이션을 양방향으로 잠깐 재생한 뒤 원래 회의 상태로 되돌립니다. `__aiOfficeSetMeeting(cfg, {animate:true})` 로 첫 호출부터 애니메이션 강제 가능

## 이 저장소에 없는 것

- 개인정보, 연락처, 계좌·토큰 같은 비밀값, 비공개 문서 본문은 **일절 담지 않습니다**.
- `status.json`은 커밋 메타데이터(SHA·시각·제목)만 사용하며, 비공개 저장소의 파일 내용은 내보내지 않습니다.
- 원본이 비공개 저장소 `brain`의 main에 푸시되면 GitHub Actions(`OFFICE_TOKEN` secret 등록 후)가 이 파일을 자동으로 갱신합니다.

공개 주소: https://ttl2660-del.github.io/ai-office/

<!-- Pages build trigger 2026-12-31 -->
