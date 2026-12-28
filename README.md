# 개인 메모

검색·태그·저장 및 백업 병합이 가능한 로컬 메모 도구입니다.

## 실행
`index.html` 파일을 브라우저에서 엽니다. 설치 또는 외부 API 키 없이 실행되는 단일 HTML 교육용 앱입니다.

## 2026-12-28 · 사용자 중심 개선

검색·태그·저장 및 백업 병합이 가능한 로컬 메모 도구입니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 제목·태그·내용 작성
2. 저장
3. 검색
4. JSON 백업/병합

### 검수할 항목
- [ ] 빈 제목
- [ ] 중복 ID
- [ ] 잘못된 파일
- [ ] 삭제 확인

### 사용 범위
암호화·클라우드 동기화 없음. 민감한 자료 저장 금지.

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

