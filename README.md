# ai-office — 푸우링 1인 AI 회사 2D 픽셀 사무실 (공개용)

1인 AI 회사의 2D 픽셀 오피스를 브라우저에서 볼 수 있게 올려 둔 **공개 요약 전용** 저장소입니다.

- `index.html` — 픽셀 오피스 화면 (정적 스냅샷 + 아래 `status.json`을 읽어 푸터만 자동 갱신)
- `status.json` — 비공개 저장소 `ttl2660-del/brain`의 최근 커밋 **제목·SHA·시각 5건**만 담은 요약

## 이 저장소에 없는 것

- 개인정보, 연락처, 계좌·토큰 같은 비밀값, 비공개 문서 본문은 **일절 담지 않습니다**.
- `status.json`은 커밋 메타데이터(SHA·시각·제목)만 사용하며, 비공개 저장소의 파일 내용은 내보내지 않습니다.
- 원본이 비공개 저장소 `brain`의 main에 푸시되면 GitHub Actions(`OFFICE_TOKEN` secret 등록 후)가 이 파일을 자동으로 갱신합니다.

공개 주소: https://ttl2660-del.github.io/ai-office/

<!-- Pages build trigger 2026-12-31 -->
