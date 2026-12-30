# 다올(Da-Ol) 이슈·PR·리뷰 기록

팀 레포 [AI-HealthCare-07/da-ol](https://github.com/AI-HealthCare-07/da-ol)의 이슈, PR, 리뷰, 댓글을 옮긴 문서입니다.
본문은 원문 그대로이며, 이름은 GitHub 아이디, 시각은 한국 시간입니다.

- 이슈 62개, PR 337개, 댓글 475개, 리뷰 739개, 코드 줄 댓글 44개
- 수집일: 2026-12-31
- 첨부 이미지는 GitHub 링크로 연결됩니다.
- [트러블슈팅 문서](troubleshooting.md)
- [트러블슈팅별 참여자](troubleshooting-people.md)

## PR

| 번호 | 제목 | 작성 | 의견을 남긴 사람 | 날짜 | 상태 |
|---|---|---|---|---|---|
| [#399](pulls/399.md) | docs: 최종 결과보고서·발표 자료·시연 영상 추가 및 README 실행 안내 보완 | seol-ditto | RJ-Park, MJNSunny | 2026-12-29 | 머지됨 |
| [#398](pulls/398.md) | chore: 최종 배포를 위해 dev를 main에 머지 | seol-ditto | RJ-Park | 2026-12-29 | 머지됨 |
| [#397](pulls/397.md) | docs: t3.large 증설 전후 메모리 기록과 측정용 응답 대기 시간 맞추기 | MJNSunny | seol-ditto | 2026-12-29 | 머지됨 |
| [#396](pulls/396.md) | fix: 챗봇 성분명 검색과 근거 답변 수정 | RJ-Park | seol-ditto, MJNSunny | 2026-12-29 | 머지됨 |
| [#395](pulls/395.md) | docs: README 수정 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#394](pulls/394.md) | docs: PR 리뷰와 수정 이력에서 확인한 트러블슈팅 사례 보강 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#393](pulls/393.md) | fix: 홈 약통 해바라기를 삼면도 기반 3D 모델로 교체하고 mock 잔액 조정 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#392](pulls/392.md) | docs: 7주차 멘토링 정리 문서 추가 | seol-ditto | MJNSunny | 2026-12-28 | 머지됨 |
| [#391](pulls/391.md) | fix: 챗봇 관련 없는 근거 표시 수정 | RJ-Park | seol-ditto, MJNSunny | 2026-12-28 | 머지됨 |
| [#390](pulls/390.md) | refactor: 가이드 생성과 처방 조회의 순환 참조를 끊고 백엔드 의존 방향 정리 | seol-ditto | MJNSunny | 2026-12-28 | 머지됨 |
| [#389](pulls/389.md) | feat: 챗봇 상담 질문을 진료 준비에 저장하고 목록에서 조회·삭제 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#388](pulls/388.md) | feat: 챗봇 답변 근거를 기본으로 접고 답변별로 펼쳐 보기 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#387](pulls/387.md) | feat: server_logs 비동기 DB 적재 및 관리자 최근 로그 조회 API 추가 | worud01253-creator | seol-ditto | 2026-12-28 | 머지됨 |
| [#386](pulls/386.md) | fix: 챗봇 약 정보에 확인 필요 회차 번호 추가 | RJ-Park | seol-ditto | 2026-12-28 | 머지됨 |
| [#385](pulls/385.md) | fix: 모바일 가입·처방 등록·챗봇 화면 개선 | seol-ditto | MJNSunny | 2026-12-28 | 머지됨 |
| [#384](pulls/384.md) | fix: 배포 이미지 설정을 통일하고 Docker 로그인 검증 | seol-ditto | MJNSunny | 2026-12-28 | 머지됨 |
| [#383](pulls/383.md) | docs: 공유 워커에서 처방 읽기가 90초를 넘길 수 있는 조건 기록 | seol-ditto | MJNSunny | 2026-12-28 | 머지됨 |
| [#382](pulls/382.md) | fix: 챗봇 Enter 전송과 둘러보기 안내 띠, 인식 실패 화면 개선 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#381](pulls/381.md) | feat: 챗봇 한도 안내에 119·109 전화 버튼 추가 | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#380](pulls/380.md) | fix: 챗봇 가짜 응답의 추천 질문 문장과 출처 주석을 명세에 맞추기 (#375 리뷰) | seol-ditto | RJ-Park | 2026-12-28 | 머지됨 |
| [#379](pulls/379.md) | docs: 261224 회의록 추가 | seol-ditto | RJ-Park, MJNSunny | 2026-12-27 | 머지됨 |
| [#378](pulls/378.md) |  docs: 6주차 멘토링 정리 추가 | seol-ditto | RJ-Park, MJNSunny | 2026-12-27 | 머지됨 |
| [#377](pulls/377.md) | chore: 검색 비율·재정렬 비교 스크립트와 결과 추가 | RJ-Park | seol-ditto | 2026-12-27 | 머지됨 |
| [#376](pulls/376.md) | docs: 복약 가이드 v2 일관성 측정 결과 추가 | RJ-Park | seol-ditto | 2026-12-27 | 머지됨 |
| [#375](pulls/375.md) | feat: 복용 중인 약 이름을 넣은 챗봇 추천 질문 추가 | RJ-Park | seol-ditto | 2026-12-27 | 머지됨 |
| [#374](pulls/374.md) | fix: 챗봇 한도 초과 시 응급 안내와 실패 질문 차감 수정 | RJ-Park | MJNSunny, seol-ditto | 2026-12-24 | 머지됨 |
| [#373](pulls/373.md) | docs: 꽃 상점 연속 기록 해금·보너스 계획과 챗봇 하루 제한 규칙 정리 (REQ-MED-018, REQ-CHAT-006) | seol-ditto | RJ-Park | 2026-12-24 | 머지됨 |
| [#372](pulls/372.md) | feat: 챗봇 생활 지침 하이브리드 검색 추가 | RJ-Park | seol-ditto, MJNSunny | 2026-12-24 | 머지됨 |
| [#371](pulls/371.md) | docs: 12/22·12/23 회의록 추가와 결정 사항 문서 반영 | seol-ditto | MJNSunny | 2026-12-24 | 머지됨 |
| [#370](pulls/370.md) | fix: 챗봇 생활 지침 검색 2초 제한 추가 | RJ-Park | seol-ditto, MJNSunny | 2026-12-24 | 머지됨 |
| [#369](pulls/369.md) | fix: 가이드 먹는 법에 확인 필요 회차 안내 | RJ-Park | seol-ditto | 2026-12-23 | 머지됨 |
| [#368](pulls/368.md) | feat: 최장 연속 기록(longest_streak) 저장 및 재계산 구현 | worud01253-creator | seol-ditto | 2026-12-23 | 머지됨 |
| [#367](pulls/367.md) | docs: 테스트 시나리오 사람 확인·AI 확인 결과 기록 (#348 후속) | seol-ditto | worud01253-creator | 2026-12-23 | 머지됨 |
| [#366](pulls/366.md) | fix: 웹 푸시 호스트 허용 목록(SSRF)과 동시 구독 요청 500 막기 | seol-ditto | worud01253-creator | 2026-12-23 | 머지됨 |
| [#365](pulls/365.md) | docs: 데모데이 뒤 EC2를 내리므로 DEMO_LIMITS_OFF를 되돌리지 않음 (REQ-USER-014) | seol-ditto | worud01253-creator | 2026-12-23 | 머지됨 |
| [#364](pulls/364.md) | docs: 생활습관 가이드 상의 틀 안의 걸림 9장은 계속 막기로 정리 (#346 리뷰, 12/21 회의) | seol-ditto | RJ-Park | 2026-12-23 | 머지됨 |
| [#363](pulls/363.md) | docs: REQ-NFR-002 비고에 t3.medium 확정과 LLM 동시 호출 유지 반영 (#357) | seol-ditto | MJNSunny | 2026-12-23 | 머지됨 |
| [#362](pulls/362.md) | fix: 운영 프론트 빌드에 VITE_DEMO_ENABLED 넘겨 둘러보기 버튼 보이게 하기 (REQ-USER-014) | MJNSunny | seol-ditto | 2026-12-23 | 머지됨 |
| [#361](pulls/361.md) | feat: 3D 에셋 적용 및 다올 전반 UI/UX 개선과 복약 통계 고도화 | seol-ditto | RJ-Park, MJNSunny | 2026-12-23 | 머지됨 |
| [#360](pulls/360.md) | fix: 65세 이상 카드에서 용량·시험 결과 줄 제외 | RJ-Park | seol-ditto | 2026-12-22 | 머지됨 |
| [#359](pulls/359.md) | fix: 가이드 먹는 법에 먹지 않는 끼니 회차 안내 | RJ-Park | seol-ditto | 2026-12-22 | 머지됨 |
| [#358](pulls/358.md) | feat(garden): 내 화단 연속 기록(streak) 계산 및 응답 추가 (REQ-MED-018) | worud01253-creator | seol-ditto | 2026-12-22 | 머지됨 |
| [#357](pulls/357.md) | docs: t3.small 측정 결과(3-9)와 t3.medium 확정 기록, 챗봇 동시 질문 측정 스크립트 | MJNSunny | seol-ditto | 2026-12-22 | 머지됨 |
| [#356](pulls/356.md) | feat: 파트너 복용 알림 | seol-ditto | MJNSunny | 2026-12-22 | 머지됨 |
| [#355](pulls/355.md) | fix: 챗봇 답변 잘림·입력 토큰 줄이기 | RJ-Park | seol-ditto | 2026-12-22 | 머지됨 |
| [#354](pulls/354.md) | feat: 포인트(MED-022) & 꽃 상점(MED-023) | seol-ditto | worud01253-creator | 2026-12-22 | 머지됨 |
| [#353](pulls/353.md) | feat: 화면 설정에서 글자 크게 보기 켜고 끄기 (REQ-NFR-009) | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#352](pulls/352.md) | feat: F-1 이전 대화 화면 | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#351](pulls/351.md) | fix: 약 이름 줄기가 보통 낱말과 겹치는 경우 정리 | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#350](pulls/350.md) | refactor(my): Me 타입에 profile_image_url 통합 및 MyProfile 중복 제거 (#317 후속) | worud01253-creator | seol-ditto | 2026-12-21 | 머지됨 |
| [#349](pulls/349.md) | docs: 261221 회의록 추가 | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#348](pulls/348.md) | docs: 핵심 흐름 테스트 시나리오·케이스 문서 (사람 확인·AI 확인 두 칸) | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#347](pulls/347.md) | fix: 처방 양 지키기·술이 든 다른 약 피하기는 복용 중단 권유에서 빼기 (verify_rules_v8) | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#346](pulls/346.md) | docs: 생활습관 가이드 13건 검증 오탐 확인 결과 (12/14 회의, REQ-NFR-014) | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#345](pulls/345.md) | feat: 챗봇 질문 속 약 근거와 회원 이름 마스킹 확대 | RJ-Park | seol-ditto, worud01253-creator | 2026-12-21 | 머지됨 |
| [#344](pulls/344.md) | fix: "~류 약"·"~ 제제"와 복용 기간·양 제한 말도 검사에서 막기 (verify_rules_v7) | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#343](pulls/343.md) | docs: 5주차 멘토링 CLOVA 재시도·실패 안내·대기 시간 확인 결과 기록 | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#342](pulls/342.md) | fix: 순응도(MED-006)의 `kst_today()` → `routine_today()` | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#341](pulls/341.md) | feat: 복용 시각 수정 화면/놓친 약 안내/끼니 안내 (REQ-MED-010) | seol-ditto | MJNSunny | 2026-12-21 | 머지됨 |
| [#340](pulls/340.md) | feat: 데모데이 데모 회원 한도 풀기 스위치 추가 (REQ-USER-014) | seol-ditto | worud01253-creator | 2026-12-21 | 머지됨 |
| [#339](pulls/339.md) | chore: prod 컨테이너 로그 크기 제한(10MB×3)과 배포 뒤 확인 항목 추가 | seol-ditto | MJNSunny | 2026-12-21 | 머지됨 |
| [#338](pulls/338.md) | feat: E-2 생활 일과 입력과 [저장] 하나로 일과·프로필 저장, 변경 전후 팝업 (REQ-USER-013·MED-011) | MJNSunny | seol-ditto | 2026-12-21 | 머지됨 |
| [#337](pulls/337.md) | docs: t3.medium 기준 측정은 챗봇 100명 동시만 (#323 후속) | seol-ditto | MJNSunny | 2026-12-21 | 머지됨 |
| [#336](pulls/336.md) | feat: 처방 수정 PATCH·삭제 DELETE /prescriptions (REQ-MED-004) | MJNSunny | seol-ditto | 2026-12-21 | 머지됨 |
| [#335](pulls/335.md) | fix: 하루 경계를 전날 취침과 그날 기상 사이 가운데로 (REQ-USER-013) | MJNSunny | seol-ditto | 2026-12-21 | 머지됨 |
| [#334](pulls/334.md) | fix: 챗봇 오늘·복용 시각 생활 일과 기준 반영 | RJ-Park | seol-ditto | 2026-12-21 | 머지됨 |
| [#333](pulls/333.md) | fix: 날짜 기준으로 발생하는 테스트 문제 세 가지 | seol-ditto | RJ-Park | 2026-12-21 | 머지됨 |
| [#332](pulls/332.md) | fix: 데모 카카오 안내 문구가 단어 중간에서 줄바꿈되지 않게 (REQ-USER-014) | seol-ditto | worud01253-creator | 2026-12-20 | 머지됨 |
| [#331](pulls/331.md) | feat: 웹 푸시 복약 알림 (REQ-NOTI-002) | seol-ditto | worud01253-creator, MJNSunny | 2026-12-19 | 머지됨 |
| [#330](pulls/330.md) | feat: 홈 화면에 추가하면 앱처럼 열리게 하기 (PWA) | seol-ditto | worud01253-creator | 2026-12-19 | 머지됨 |
| [#329](pulls/329.md) | fix: 앞에 '약'이 없는 복용 금지 단정도 검사에서 막기 (REQ-VERI-004) | seol-ditto | RJ-Park | 2026-12-19 | 머지됨 |
| [#328](pulls/328.md) | feat: 복약 가이드를 Haiku high로 바꾸고 기다리는 화면 추가 | seol-ditto | RJ-Park, MJNSunny | 2026-12-19 | 머지됨 |
| [#327](pulls/327.md) | docs: CLOVA 대기 규칙·동시 호출 10개·쉼표 규칙 반영 | seol-ditto | worud01253-creator, MJNSunny | 2026-12-19 | 머지됨 |
| [#326](pulls/326.md) | fix: 챗봇 약 이름 찾기와 범위 확인 보완 | RJ-Park | seol-ditto | 2026-12-19 | 머지됨 |
| [#325](pulls/325.md) | docs: 261217, 261218 회의록 추가 | seol-ditto | RJ-Park, worud01253-creator, MJNSunny | 2026-12-18 | 머지됨 |
| [#324](pulls/324.md) | docs: 5주차 멘토링 정리 | seol-ditto | RJ-Park, worud01253-creator | 2026-12-18 | 머지됨 |
| [#323](pulls/323.md) | docs: EC2 재측정 결과(3-8)와 t3.small 재측정 계획 (REQ-NFR-002) | seol-ditto | MJNSunny | 2026-12-18 | 머지됨 |
| [#322](pulls/322.md) | fix: 생활습관 카드 원문 약 이름 허용 | RJ-Park | seol-ditto | 2026-12-18 | 머지됨 |
| [#321](pulls/321.md) | docs: CLOVA OCR 키를 개발·데모 공용으로 고쳐 적음 | seol-ditto | worud01253-creator | 2026-12-18 | 머지됨 |
| [#320](pulls/320.md) | feat: 약이 6개 이상인 복약 가이드를 나눠서 동시에 생성 (REQ-GUIDE-001) | seol-ditto | RJ-Park | 2026-12-18 | 머지됨 |
| [#319](pulls/319.md) | fix: 가이드 원문 대체 항목 표시 문구 바로잡기 (D-2, REQ-VERI-005) | seol-ditto | RJ-Park | 2026-12-18 | 머지됨 |
| [#318](pulls/318.md) | docs: API 명세서 데모 처방 삭제 비고의 낡은 문장 정리 (REQ-USER-014) | seol-ditto | worud01253-creator | 2026-12-18 | 머지됨 |
| [#317](pulls/317.md) | feat(user): 마이페이지 내 정보 수정·회원탈퇴 화면 구현 (REQ-USER-009·011) | worud01253-creator | seol-ditto | 2026-12-18 | 머지됨 |
| [#316](pulls/316.md) | feat: 챗봇 답변 아래 정정 안내 카드 추가 (REQ-VERI-007) | seol-ditto | RJ-Park | 2026-12-18 | 머지됨 |
| [#315](pulls/315.md) | docs: 배포 모델 결정 반영 (복약 가이드 Sonnet, 나머지 Haiku) (REQ-NFR-006) | seol-ditto | RJ-Park | 2026-12-18 | 머지됨 |
| [#314](pulls/314.md) | chore: 공용 처방 13건 생활습관 측정 | RJ-Park | seol-ditto | 2026-12-18 | 머지됨 |
| [#313](pulls/313.md) | feat: 복약 가이드만 Sonnet으로 호출하는 프롬프트별 모델 지정 | RJ-Park | seol-ditto | 2026-12-18 | 머지됨 |
| [#312](pulls/312.md) | feat: 챗봇 이전 대화 목록·내용·지우기 API 추가 | RJ-Park | seol-ditto, worud01253-creator | 2026-12-18 | 머지됨 |
| [#311](pulls/311.md) | feat: 데스크톱(1024px 이상) 왼쪽 세로 탭과 홈·내 약·가이드 두 칸 배치 (REQ-NFR-008) | seol-ditto | worud01253-creator, MJNSunny | 2026-12-18 | 머지됨 |
| [#310](pulls/310.md) | feat: PATCH /dose-schedules 복용 시각 직접 조정 (REQ-MED-010) | MJNSunny | seol-ditto, worud01253-creator | 2026-12-17 | 머지됨 |
| [#309](pulls/309.md) | feat: 내 화단 화면과 지난주 날짜 칸 → 그날 약통 이동 (REQ-MED-019) | seol-ditto | coderabbitai[bot], worud01253-creator | 2026-12-17 | 머지됨 |
| [#308](pulls/308.md) | feat: 복약 가이드에 출처 확인됨 체크 표시 추가 (REQ-VERI-006) | seol-ditto | RJ-Park | 2026-12-17 | 머지됨 |
| [#307](pulls/307.md) | chore: 이미 있는 마이그레이션 파일 고치기를 막는 훅 추가 | seol-ditto | MJNSunny | 2026-12-17 | 머지됨 |
| [#306](pulls/306.md) | fix: 복약 가이드 원문 보기 줄 앞 점 높이 맞추기 (REQ-GUIDE-001) | seol-ditto | worud01253-creator | 2026-12-17 | 머지됨 |
| [#305](pulls/305.md) | fix: 챗봇 근거 목록을 질문/답변에 나온 약으로 줄이기 | seol-ditto | RJ-Park | 2026-12-17 | 머지됨 |
| [#304](pulls/304.md) | feat: 생활 일과·일과 변경 시 시간표 재계산 (REQ-USER-013·MED-011) | MJNSunny | seol-ditto, RJ-Park, worud01253-creator | 2026-12-17 | 머지됨 |
| [#303](pulls/303.md) | feat: 챗봇 답변 정정 안내 추가 | RJ-Park | seol-ditto | 2026-12-17 | 머지됨 |
| [#302](pulls/302.md) | fix(logging): DropTraceback 필터 및 --no-access-log 적용 (#259 후속) | worud01253-creator | seol-ditto | 2026-12-17 | 머지됨 |
| [#301](pulls/301.md) | docs(arch): D4 프로필 사진 저장·조회 방식 기록 (#293 후속) | worud01253-creator | seol-ditto | 2026-12-17 | 머지됨 |
| [#300](pulls/300.md) | docs: 261215, 261216 회의록 추가 | seol-ditto | worud01253-creator | 2026-12-16 | 머지됨 |
| [#299](pulls/299.md) | feat: 챗봇 7-5·7-6 실제 API 연결과 질문 마스킹 | RJ-Park | seol-ditto | 2026-12-16 | 머지됨 |
| [#298](pulls/298.md) | feat: 근거 대조 임베딩도 llm_call_logs에 기록 (#290 리뷰 후속) | lcm9903 | RJ-Park, seol-ditto | 2026-12-15 | 머지됨 |
| [#297](pulls/297.md) | docs: 명세 1-3 sources 행을 7-6과 같게 맞춤 (#290 리뷰 다음 PR 3번) | MJNSunny | seol-ditto | 2026-12-15 | 머지됨 |
| [#296](pulls/296.md) | fix: 홈 오늘 판단을 서버 is_today 기준으로 (#294 리뷰) | seol-ditto | lcm9903, MJNSunny | 2026-12-15 | 머지됨 |
| [#295](pulls/295.md) | fix: CLOVA·Claude 동시 호출 수 설정값을 1 이상으로 (#288 리뷰 채민 제안 2) | MJNSunny | lcm9903, seol-ditto | 2026-12-15 | 머지됨 |
| [#294](pulls/294.md) | docs: 2차 생활 일과·시간표 재계산·직접 조정, 처방 수정·삭제 명세 (USER-013·MED-011·MED-010·MED-004) | MJNSunny | lcm9903, seol-ditto, worud01253-creator, RJ-Park | 2026-12-15 | 머지됨 |
| [#293](pulls/293.md) | feat(user): 내 정보 수정(USER-009) 및 회원탈퇴(USER-011) 백엔드 API 구현 | worud01253-creator | lcm9903, seol-ditto | 2026-12-15 | 머지됨 |
| [#292](pulls/292.md) | feat: 복약 가이드 프롬프트 v2 추가 | RJ-Park | lcm9903, seol-ditto, MJNSunny | 2026-12-15 | 머지됨 |
| [#291](pulls/291.md) | docs(med): 내 화단(7-A) 연속 기록 및 쉼표(MED-024) API 명세 반영docs(med): 내 화단(7-A… | worud01253-creator | lcm9903, seol-ditto | 2026-12-15 | 머지됨 |
| [#290](pulls/290.md) | feat: 근거 검색 함수 추가 | RJ-Park | seol-ditto | 2026-12-15 | 머지됨 |
| [#289](pulls/289.md) | feat: 데모 계정으로 둘러보기 기능 추가 | seol-ditto | MJNSunny, RJ-Park | 2026-12-15 | 머지됨 |
| [#288](pulls/288.md) | feat: 워커의 CLOVA 동시 호출을 5건으로 묶고 Claude 동시 호출을 10건으로 (NFR-002) | MJNSunny | seol-ditto, lcm9903 | 2026-12-15 | 머지됨 |
| [#287](pulls/287.md) | fix: 원문 중지 지시를 뒤집은 문장과 "드시기를 멈추고" 막기 (verify_rules_v5) | lcm9903 | seol-ditto | 2026-12-15 | 머지됨 |
| [#286](pulls/286.md) | chore: measure_verify.py로 저장한 생활습관 가이드도 검사 (#224 후속) | lcm9903 | RJ-Park | 2026-12-15 | 머지됨 |
| [#285](pulls/285.md) | docs: 261214 회의록 추가 | seol-ditto | lcm9903, worud01253-creator | 2026-12-15 | 머지됨 |
| [#284](pulls/284.md) | refactor: kst_day_start()를 app/core/utils/kst.py로 옮기기 (#261 리뷰) | lcm9903 | RJ-Park | 2026-12-15 | 머지됨 |
| [#283](pulls/283.md) | feat: 가이드 근거 출처 대조로 '출처 확인됨' 표시 (REQ-VERI-003 3차) | lcm9903 | seol-ditto, RJ-Park | 2026-12-15 | 머지됨 |
| [#282](pulls/282.md) | docs: 워커·Redis 넣은 뒤 메모리 재측정 (3-7) 및 측정 스크립트 맞춤 | lcm9903 | seol-ditto, MJNSunny | 2026-12-15 | 머지됨 |
| [#281](pulls/281.md) | docs: verify_guide 비고의 생활습관 프롬프트 버전을 v2로 맞춤 | lcm9903 | seol-ditto, RJ-Park | 2026-12-15 | 머지됨 |
| [#280](pulls/280.md) | feat: 홈 요일 미니 약통을 이번 주 일~토로, 요일 칸으로 날짜 바꾸기 | seol-ditto | lcm9903, worud01253-creator, MJNSunny | 2026-12-14 | 머지됨 |
| [#279](pulls/279.md) | feat(med): 진료 준비 질문 목록(MED-015) 모델·API·명세 구현 | worud01253-creator | lcm9903, MJNSunny | 2026-12-14 | 머지됨 |
| [#278](pulls/278.md) | fix: 가이드 가짜 응답 만드는 중/실패 공통 키를 실제 값으로 (#264 리뷰) | seol-ditto | RJ-Park | 2026-12-14 | 머지됨 |
| [#277](pulls/277.md) | fix: 1년 잔디 그래프를 처음 열면 이번 주가 보이게 (#274 리뷰) | lcm9903 | seol-ditto | 2026-12-14 | 머지됨 |
| [#276](pulls/276.md) | feat: 가이드 검증 이력 저장·'출처 확인됨' 표시 (REQ-VERI-006 2차) | lcm9903 | seol-ditto, RJ-Park | 2026-12-14 | 머지됨 |
| [#275](pulls/275.md) | feat: 가이드 다시 만들기 하루 3회, 캐시 없이 새로 만들기 (REQ-GUIDE-005) | lcm9903 | seol-ditto, RJ-Park | 2026-12-14 | 머지됨 |
| [#274](pulls/274.md) | feat: 복약 통계 일주일·한 달·1년 (REQ-MED-021) | lcm9903 | worud01253-creator, seol-ditto | 2026-12-14 | 머지됨 |
| [#273](pulls/273.md) | feat: 화단 앨범 — 지난달 화단 넘겨 보기 (REQ-MED-020) | lcm9903 | worud01253-creator | 2026-12-14 | 머지됨 |
| [#272](pulls/272.md) | fix: 내 약 복용 종료 탭 빈 상태 문구 수정, 처방 등록 버튼 빼기 (C-1) | seol-ditto | MJNSunny | 2026-12-14 | 머지됨 |
| [#271](pulls/271.md) | ✨ feat: 처방 읽기를 Redis 큐·워커로 옮기기 (NFR-002) | MJNSunny | seol-ditto, lcm9903 | 2026-12-14 | 머지됨 |
| [#270](pulls/270.md) | docs: 새 서버 첫 https 인증서 발급 순서를 README에 추가 | seol-ditto | MJNSunny | 2026-12-14 | 머지됨 |
| [#269](pulls/269.md) | docs: 알약 확인(REQ-EXT-001 3차) API·ERD·결정 기록 | lcm9903 | seol-ditto | 2026-12-14 | 머지됨 |
| [#268](pulls/268.md) | feat: 전자 PDF는 OCR 없이 글자를 바로 읽기 (REQ-OCR-002 2차) | lcm9903 | MJNSunny | 2026-12-14 | 머지됨 |
| [#267](pulls/267.md) | feat: B-2 원본 뷰어에서 '이 페이지 제외'로 쪽 단위 약 줄 빼기 (REQ-OCR-001 2차) | lcm9903 | seol-ditto | 2026-12-14 | 머지됨 |
| [#266](pulls/266.md) | fix: S3 delete_objects 일부 실패 확인 + 원본 SSE-S3 암호화 (#59) | lcm9903 | seol-ditto | 2026-12-14 | 머지됨 |
| [#265](pulls/265.md) | docs: 12/11 회의 2·3차 담당 조정 반영 (VERI-006·NFR-009·NFR-010, OCR-001·002, 3차) | seol-ditto | lcm9903, worud01253-creator, MJNSunny | 2026-12-14 | 머지됨 |
| [#264](pulls/264.md) | feat: 생활습관 가이드 생성 연결 | RJ-Park | lcm9903, seol-ditto | 2026-12-12 | 머지됨 |
| [#263](pulls/263.md) | test: 복약 가이드 모델별 effort 비교 추가 | RJ-Park | MJNSunny, seol-ditto | 2026-12-12 | 머지됨 |
| [#262](pulls/262.md) | feat: RAG 근거 자료 적재 스크립트 추가 | RJ-Park | seol-ditto | 2026-12-11 | 머지됨 |
| [#261](pulls/261.md) | feat(chat): 챗봇 1인당 하루 50회 사용량 제한 및 차감 규칙 구현 | worud01253-creator | lcm9903, RJ-Park | 2026-12-11 | 머지됨 |
| [#260](pulls/260.md) | feat: 가이드·챗봇 답변 만족도 평가 (REQ-GUIDE-008) | lcm9903 | seol-ditto, RJ-Park | 2026-12-11 | 머지됨 |
| [#259](pulls/259.md) | feat(core): 요청·500 에러 로깅 미들웨어 추가 및 judge_flower 독스트링 보완 | worud01253-creator | lcm9903, MJNSunny | 2026-12-11 | 머지됨 |
| [#258](pulls/258.md) | feat: 가이드 생성을 Redis 큐·arq 워커로 옮기기 (NFR-002) | MJNSunny | worud01253-creator, RJ-Park | 2026-12-11 | 머지됨 |
| [#257](pulls/257.md) | docs: 메모리 측정 6장 '워커를 나눠도 그대로 남음' 표현 고치고 12/9 결정 반영 | lcm9903 | MJNSunny | 2026-12-11 | 머지됨 |
| [#256](pulls/256.md) | chore: 만료·무효화된 지 30일 지난 refresh_tokens 행 정리 (#51) | lcm9903 | MJNSunny | 2026-12-11 | 머지됨 |
| [#255](pulls/255.md) | docs: 12/7 회의 놓친 약·복용 시각 수정 안내 문구를 와이어프레임에 넣기 (REQ-MED-010) | seol-ditto | lcm9903, MJNSunny | 2026-12-11 | 머지됨 |
| [#254](pulls/254.md) | feat: 졸음·어지러움 주의 배지 (#77) | seol-ditto | lcm9903 | 2026-12-11 | 머지됨 |
| [#253](pulls/253.md) | feat: 가이드 캐싱·일관성 평가 (NFR-013) | lcm9903 | RJ-Park | 2026-12-11 | 머지됨 |
| [#252](pulls/252.md) | feat: document_pages.ocr_text 평문 막기·암호화 변환 추가 (#125) | lcm9903 | seol-ditto | 2026-12-11 | 머지됨 |
| [#251](pulls/251.md) | feat: 스캔 확인 화면 일수·분을 버튼으로 고르기 (REQ-NFR-016) | lcm9903 | seol-ditto | 2026-12-11 | 머지됨 |
| [#250](pulls/250.md) | fix: 자정 넘는 시간표 계산 오류 고치기와 시간표 계산 테스트 54개 (REQ-NFR-015) | lcm9903 | seol-ditto | 2026-12-11 | 머지됨 |
| [#249](pulls/249.md) | feat: 내 화단 날짜 칸·7일·30일 순응도 API (REQ-MED-006) | lcm9903 | worud01253-creator, seol-ditto | 2026-12-11 | 머지됨 |
| [#248](pulls/248.md) | docs: 컨벤션 문서를 코드 짜기 전 기준으로, 계층별 역할·로깅 규칙 추가 | seol-ditto | MJNSunny | 2026-12-11 | 머지됨 |
| [#247](pulls/247.md) | docs: AGENTS.md에 AI 작업 순서와 파일 관리 규칙 추가 | seol-ditto | lcm9903 | 2026-12-11 | 머지됨 |
| [#246](pulls/246.md) | chore: 커밋·푸시 훅으로 검사 강제, 프론트 tsc·ESLint 추가 | seol-ditto | MJNSunny | 2026-12-11 | 머지됨 |
| [#245](pulls/245.md) | docs: 2차 담당 문서·1·2차 ERD 추가, ERD·요구사항 어긋난 곳 맞추기 | seol-ditto | lcm9903, RJ-Park | 2026-12-11 | 머지됨 |
| [#244](pulls/244.md) | docs: 12/10 회의록 | seol-ditto | coderabbitai[bot], lcm9903 | 2026-12-10 | 머지됨 |
| [#243](pulls/243.md) | feat: 7-7 가이드 검증에 상표명 사전 연결 (#224 리뷰 후속) | RJ-Park | seol-ditto, lcm9903 | 2026-12-10 | 머지됨 |
| [#242](pulls/242.md) | refactor: 끝난 처방의 약을 쿼리에서 먼저 거르기 (#150 리뷰) | seol-ditto | MJNSunny | 2026-12-10 | 머지됨 |
| [#241](pulls/241.md) | fix: 시작 전인 약은 'N일 남음' 대신 '○월 ○일부터'로 표시 (#157 리뷰) | seol-ditto | MJNSunny | 2026-12-10 | 머지됨 |
| [#240](pulls/240.md) | chore: nginx 프론트 서빙·SSE 대기 시간 설정, 프론트 Dockerfile 추가 | seol-ditto | worud01253-creator, MJNSunny | 2026-12-10 | 머지됨 |
| [#239](pulls/239.md) | feat: D-2 먹는 법에 필요시 약 표시 (7-1 as_needed) | seol-ditto | lcm9903, RJ-Park | 2026-12-10 | 머지됨 |
| [#238](pulls/238.md) | docs: 공용 문서 팀원 호칭은 이름만 쓰기 (#225 리뷰) | seol-ditto | RJ-Park | 2026-12-10 | 머지됨 |
| [#237](pulls/237.md) | feat: 약 상세(C-2) 허가정보 약 부작용 칸을 이상반응 문단으로 채우기 (#171 후속) | seol-ditto | coderabbitai[bot], RJ-Park | 2026-12-10 | 머지됨 |
| [#236](pulls/236.md) | refactor: 먹는 약 아닌 이름 목록을 text_rules.py 공용 함수로 모으기 (12/3 회의 안건 7) | seol-ditto | lcm9903, RJ-Park | 2026-12-10 | 머지됨 |
| [#235](pulls/235.md) | feat: 업로드 촬영 가이드에 종이 방향 안내 추가 (#198 리뷰 후속) | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#234](pulls/234.md) | feat: 이용약관 전문 넣고 국외 이전 안내를 법정 항목별로 정리 (#212 후속) | seol-ditto | lcm9903, RJ-Park | 2026-12-10 | 머지됨 |
| [#233](pulls/233.md) | feat: B-2 추가한 약의 1회 용량을 숫자 + 단위 버튼으로 받기 (#203 후속) | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#232](pulls/232.md) | fix: VITE_USE_MOCK=true에서 챗봇 가짜 응답 쓰기 (#202 후속) | seol-ditto | RJ-Park | 2026-12-10 | 머지됨 |
| [#231](pulls/231.md) | refactor: 원본 이미지 fetch를 client.ts apiBlob()으로 옮겨 401 재발급 한 곳에 모으기 (#168 후속) | seol-ditto | MJNSunny | 2026-12-10 | 머지됨 |
| [#230](pulls/230.md) | refactor: 복용 조건·끼니 버튼 목록을 공용 상수로 모으기 (#176 후속) | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#229](pulls/229.md) | refactor: 가이드 화면의 mock_state 전용 코드 지우기 (#207 후속) | seol-ditto | coderabbitai[bot], RJ-Park | 2026-12-10 | 머지됨 |
| [#228](pulls/228.md) | docs: AGENTS.md와 프론트 README를 실제 레포 구조에 맞추기 | seol-ditto | MJNSunny | 2026-12-10 | 머지됨 |
| [#227](pulls/227.md) | docs: 메모리 측정 문서에 EC2 측정(3-6) 추가, 1장·5장 반영 (#215 회의) | seol-ditto | lcm9903, MJNSunny | 2026-12-10 | 머지됨 |
| [#226](pulls/226.md) | feat: 약 검색에 성분으로 찾은 약 배지와 성분명 안내 문구 추가 (#220 후속) | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#225](pulls/225.md) | feat: 7-1 how_to_take에 as_needed 추가 | RJ-Park | seol-ditto | 2026-12-10 | 머지됨 |
| [#224](pulls/224.md) | feat: 가이드 검증이 처방에 없는 상표명과 한글 숫자 용량을 잡기 (NFR-014) | lcm9903 | seol-ditto, RJ-Park | 2026-12-10 | 머지됨 |
| [#223](pulls/223.md) | docs: 코드래빗 리뷰 스킵 댓글도 안 쓰게 하기 | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#222](pulls/222.md) | feat: E-1 내 정보에 이메일·이름·생년월일·성별 표시 (REQ-USER-008) | lcm9903 | coderabbitai[bot], seol-ditto | 2026-12-10 | 머지됨 |
| [#221](pulls/221.md) | docs: 트러블슈팅 문서 추가 및 코드래빗 자동 리뷰 off | seol-ditto | lcm9903 | 2026-12-10 | 머지됨 |
| [#220](pulls/220.md) | feat: 약 검색에 성분명 검색 추가 (#112) | lcm9903 | coderabbitai[bot], seol-ditto | 2026-12-10 | 머지됨 |
| [#219](pulls/219.md) | docs: 4주차 멘토링 정리 추가 | seol-ditto | coderabbitai[bot], lcm9903, RJ-Park | 2026-12-10 | 머지됨 |
| [#218](pulls/218.md) | chore(infra): deployment.sh 프롬프트 초기 등록 추가 및 certbot 재시작 정책 설정 | worud01253-creator | coderabbitai[bot], MJNSunny, seol-ditto | 2026-12-09 | 머지됨 |
| [#217](pulls/217.md) | chore: 자동 리뷰 true | seol-ditto | RJ-Park | 2026-12-09 | 머지됨 |
| [#216](pulls/216.md) | docs: 코드래빗 설정 | seol-ditto | coderabbitai[bot], lcm9903 | 2026-12-09 | 머지됨 |
| [#215](pulls/215.md) | docs: 261209 회의록 추가 | seol-ditto | coderabbitai[bot], lcm9903 | 2026-12-09 | 머지됨 |
| [#214](pulls/214.md) | fix: 끊은 뒤 설명 예외가 "중단한 뒤에도 괜찮아요"까지 통과시키는 문제 (verify_rules_v3, #213) | lcm9903 | seol-ditto, coderabbitai[bot], RJ-Park | 2026-12-09 | 머지됨 |
| [#212](pulls/212.md) | feat: 민감정보 동의 [보기]에 처리 위탁·처방전 사진 보관 기간 안내 추가 | seol-ditto | lcm9903, RJ-Park, MJNSunny | 2026-12-09 | 머지됨 |
| [#211](pulls/211.md) | fix: 가이드 검증 규칙 놓침·오탐 고치기 (verify_rules_v2) | lcm9903 | seol-ditto, RJ-Park | 2026-12-09 | 머지됨 |
| [#210](pulls/210.md) | feat: 처방 인식에서 확실한 비경구약 이름이면 is_oral false (#188·#195 리뷰) | lcm9903 | seol-ditto | 2026-12-09 | 머지됨 |
| [#209](pulls/209.md) | fix: 업로드 사진의 EXIF(위치 정보)를 지우고 방향대로 세워 다시 저장 (#201) | lcm9903 | seol-ditto | 2026-12-09 | 머지됨 |
| [#207](pulls/207.md) | feat: 가이드 조회·다시 시도·목록 API 연결 | RJ-Park | seol-ditto, MJNSunny, coderabbitai[bot] | 2026-12-09 | 머지됨 |
| [#206](pulls/206.md) | docs: 261208 회의록 추가 | seol-ditto | lcm9903 | 2026-12-08 | 머지됨 |
| [#205](pulls/205.md) | fix: C-2 용법·용량에 "실제 복용은 위의 내 복용 정보를 따라 주세요" 안내 | seol-ditto | RJ-Park | 2026-12-08 | 머지됨 |
| [#204](pulls/204.md) | test: 복약 가이드 Haiku·Sonnet 비교 | RJ-Park | seol-ditto, lcm9903 | 2026-12-08 | 머지됨 |
| [#203](pulls/203.md) | feat: B-2 남은 기능 (매칭 없는 약 검색, [+ 약 추가하기], 같은 약 안내, 문서 종류 다시 고르기, 저장 전 건강 프로필 팝업) | seol-ditto | lcm9903 | 2026-12-08 | 머지됨 |
| [#202](pulls/202.md) | feat: F-1 챗봇 상담 웹 구현(가짜 데이터) | seol-ditto | lcm9903, RJ-Park | 2026-12-08 | 머지됨 |
| [#200](pulls/200.md) | feat: 추가 정보 입력 전 회원은 API 403 PROFILE_REQUIRED (#111) | MJNSunny | seol-ditto, lcm9903 | 2026-12-08 | 머지됨 |
| [#199](pulls/199.md) | feat: E-1 내 정보 화면 | seol-ditto | worud01253-creator | 2026-12-08 | 머지됨 |
| [#198](pulls/198.md) | test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto | 2026-12-08 | 머지됨 |
| [#197](pulls/197.md) | docs: 261207 회의록 추가 | seol-ditto | lcm9903 | 2026-12-08 | 머지됨 |
| [#196](pulls/196.md) | fix: 3D 홈 약통의 WebGL 컨텍스트 반납, 가만히 있을 때 그리기 줄이기 (#76) | seol-ditto | lcm9903, MJNSunny | 2026-12-07 | 머지됨 |
| [#195](pulls/195.md) | fix: 먹는 약이 아닌 이름 검사에서 공백 무시 (#188 리뷰) | MJNSunny | lcm9903 | 2026-12-07 | 머지됨 |
| [#194](pulls/194.md) | chore: 배포용 docker-compose.prod.yml 수정 (S3 연결, 워커·Redis 제외) | worud01253-creator | seol-ditto, MJNSunny | 2026-12-07 | 머지됨 |
| [#193](pulls/193.md) | docs: 명세 6장 생활습관 검증 예시 고치기 | seol-ditto | lcm9903 | 2026-12-07 | 머지됨 |
| [#192](pulls/192.md) | fix: 스캔 확인 화면 분 칸을 비우면 30분으로 저장, 약사 확인 결정 요구사항 반영 | seol-ditto | lcm9903 | 2026-12-07 | 머지됨 |
| [#191](pulls/191.md) | fix: 분 없는 식전·식후는 원문 읽을 때 30분으로 채우기 | lcm9903 | seol-ditto | 2026-12-07 | 머지됨 |
| [#190](pulls/190.md) | feat: D-1 가이드 목록·D-2 복약·생활습관 가이드 화면 | seol-ditto | lcm9903, RJ-Park | 2026-12-07 | 머지됨 |
| [#189](pulls/189.md) | feat: 복약 가이드 verify_guide 연결 | RJ-Park | seol-ditto, lcm9903 | 2026-12-07 | 머지됨 |
| [#188](pulls/188.md) | feat: 먹는 약이 아닌 게 확실한 이름은 처방 저장 422 (12/2 회의 안건 5) | MJNSunny | lcm9903, RJ-Park | 2026-12-07 | 머지됨 |
| [#187](pulls/187.md) | fix: 홈 [먹었어요] 더블클릭 시 체크가 되돌아가는 문제 수정 | seol-ditto | MJNSunny | 2026-12-07 | 머지됨 |
| [#186](pulls/186.md) | feat: 복용 조건 고르기를 PATCH /dose-conditions에 연결 (A-2·B-2·C-2) | seol-ditto | lcm9903 | 2026-12-07 | 머지됨 |
| [#185](pulls/185.md) | docs: 가이드 생성 메모리 측정 결과 추가 | RJ-Park | lcm9903 | 2026-12-05 | 머지됨 |
| [#184](pulls/184.md) | feat: 홈 [먹었어요]를 PATCH /intakes에 연결, 꽃은 just_bloomed일 때만 피어나기 (A-2) | seol-ditto | MJNSunny | 2026-12-04 | 머지됨 |
| [#183](pulls/183.md) | feat:복약 가이드 생성 연결 | RJ-Park | seol-ditto, lcm9903 | 2026-12-04 | 머지됨 |
| [#182](pulls/182.md) | feat: C-2 약 상세 펼친 섹션 제목 고정 / 접으면 제목 위치로, 맨 위로 버튼 추가 | seol-ditto | RJ-Park | 2026-12-04 | 머지됨 |
| [#181](pulls/181.md) | feat: check_full() 챗봇 답변 금지 표현 검사 (VERI-004) | lcm9903 | RJ-Park | 2026-12-04 | 머지됨 |
| [#180](pulls/180.md) | feat: verify_guide() 생활습관 중단 권유·원문 대조·빠진 약·금지 문장 검사 (#64, #123) | lcm9903 | seol-ditto, RJ-Park | 2026-12-04 | 머지됨 |
| [#179](pulls/179.md) | docs: 3주차 멘토링 정리 문서 추가 | seol-ditto | RJ-Park, lcm9903, worud01253-creator, MJNSunny | 2026-12-03 | 머지됨 |
| [#178](pulls/178.md) | feat: recalculate_schedule 및 create_prescription에 judge_flower 연결 | worud01253-creator | seol-ditto, MJNSunny | 2026-12-03 | 머지됨 |
| [#177](pulls/177.md) | feat: 복용 체크·취소 PATCH /intakes/{intake_id}와 꽃 판정 연결 (명세 4장) | MJNSunny | worud01253-creator, seol-ditto | 2026-12-03 | 머지됨 |
| [#176](pulls/176.md) | fix: 복용 조건 버튼 순서를 식전·식후·취침 전으로 (직접 입력·B-2) | seol-ditto | lcm9903 | 2026-12-03 | 머지됨 |
| [#175](pulls/175.md) | docs: 261203 회의록 추가 및 회의 결과에 맞춰 기획문서 수정 | seol-ditto | lcm9903 | 2026-12-03 | 머지됨 |
| [#174](pulls/174.md) | fix: 시드 확정 문서 parsed_result 비우기 및 비경구약 시드 정리 (#118) | worud01253-creator | seol-ditto | 2026-12-03 | 머지됨 |
| [#173](pulls/173.md) | chore: 약 검색 유사도 기준값 0.35로 확정 | lcm9903 | worud01253-creator | 2026-12-03 | 머지됨 |
| [#172](pulls/172.md) | feat: judge_flower 함수 시그니처 및 반환 DTO 추가 | worud01253-creator | MJNSunny | 2026-12-03 | 머지됨 |
| [#171](pulls/171.md) | feat: 복약 가이드 프롬프트 guide_medication_v1과 내용 만들기 | RJ-Park | lcm9903, seol-ditto | 2026-12-03 | 머지됨 |
| [#170](pulls/170.md) | feat: B-2 빠진 약 알림 배너 (#121) | seol-ditto | lcm9903 | 2026-12-03 | 머지됨 |
| [#169](pulls/169.md) | feat: 홈 약통 칸을 같은 끼니·식전/식후 30분 이내로 묶기 (REQ-MED-009) | seol-ditto | worud01253-creator | 2026-12-03 | 머지됨 |
| [#168](pulls/168.md) | feat: B-1 처방 사진 올리기·읽는 중, B-2 인식 결과 확인 기본형 (명세 6장) | seol-ditto | lcm9903, MJNSunny | 2026-12-03 | 머지됨 |
| [#167](pulls/167.md) | fix: A-1 생년월일 문구를 서버 문구 두 개로 나누기 (#122) | seol-ditto | MJNSunny | 2026-12-03 | 머지됨 |
| [#166](pulls/166.md) | feat: 복용 조건 고르기 PATCH /dose-conditions/{condition_id} (명세 6장) | lcm9903 | seol-ditto, MJNSunny | 2026-12-03 | 머지됨 |
| [#164](pulls/164.md) | feat: 큰 용량 확인 표시·약봉투 안내 줄 무시 (#163) | lcm9903 | seol-ditto | 2026-12-03 | 머지됨 |
| [#161](pulls/161.md) | test: CLOVA·Claude Haiku 5.5·PaddleOCR 칸별 비교 (#68) | lcm9903 | seol-ditto | 2026-12-03 | 머지됨 |
| [#160](pulls/160.md) | docs: OCR 처리 중 메모리 측정 결과와 AI 워커·uvicorn 수 제안 (#66) | lcm9903 | seol-ditto, RJ-Park | 2026-12-03 | 머지됨 |
| [#159](pulls/159.md) | docs: OCR 칸별 정확도 측정과 결과 문서 (#67) | lcm9903 | seol-ditto, worud01253-creator | 2026-12-03 | 머지됨 |
| [#158](pulls/158.md) | docs: 백엔드 배포 담당 재경님으로, 리뷰어 지정 방식 변경 | seol-ditto | MJNSunny, worud01253-creator | 2026-12-03 | 머지됨 |
| [#157](pulls/157.md) | feat: 내 약 목록(C-1)·약 상세(C-2) 화면 | seol-ditto | RJ-Park, MJNSunny | 2026-12-03 | 머지됨 |
| [#156](pulls/156.md) | feat: 생활습관 가이드 프롬프트 guide_lifestyle_v1과 카드 만들기 (#71) | RJ-Park | seol-ditto, lcm9903 | 2026-12-02 | 머지됨 |
| [#155](pulls/155.md) | docs: 3주차 월, 화, 수 회의록 추가 (비대면 회의) | seol-ditto | lcm9903 | 2026-12-02 | 머지됨 |
| [#154](pulls/154.md) | feat: 정리 작업 실행 진입점과 compose cleanup 서비스 (#105) | lcm9903 | worud01253-creator | 2026-12-02 | 머지됨 |
| [#153](pulls/153.md) | feat: scan 업로드·원본 이미지 API에 파일 저장소 연결 (#65) | lcm9903 | seol-ditto | 2026-12-02 | 머지됨 |
| [#152](pulls/152.md) | feat: 홈 API GET /home?date= | seol-ditto | RJ-Park, MJNSunny | 2026-12-02 | 머지됨 |
| [#151](pulls/151.md) | feat: 조건 변경 뒤 시간표·복용 기록 재계산 recalculate_schedule() (명세 4장) | MJNSunny | seol-ditto, worud01253-creator, lcm9903 | 2026-12-02 | 머지됨 |
| [#150](pulls/150.md) | fix: 회차 확인 필요 판단을 dose_reason() ∙ dose_schedule_status() 한 곳으로 맞춤 (#147, #146) | seol-ditto | MJNSunny | 2026-12-02 | 머지됨 |
| [#149](pulls/149.md) | feat: scan 조회·수정·확정·취소 라우터 연결 (#103) | lcm9903 | seol-ditto | 2026-12-02 | 머지됨 |
| [#148](pulls/148.md) | feat: 직접 입력(B-1-3), 건강 프로필(E-2) 화면 | seol-ditto | lcm9903 | 2026-12-02 | 머지됨 |
| [#147](pulls/147.md) | feat: 하루치 복용 기록 조회 get_daily_intakes()와 GET /intakes (명세 4장) | MJNSunny | seol-ditto | 2026-12-02 | 머지됨 |
| [#146](pulls/146.md) | feat: 처방 조회 API (내 약 목록, 처방 상세, 약 상세) | seol-ditto | lcm9903, RJ-Park | 2026-12-02 | 머지됨 |
| [#145](pulls/145.md) | fix: 약 is_oral을 이름·용법 먼저 보고 정하기 | RJ-Park | lcm9903, MJNSunny | 2026-12-02 | 머지됨 |
| [#144](pulls/144.md) | feat: 가이드 30초 판단 공통 함수 is_guide_timed_out() 추가 | RJ-Park | seol-ditto | 2026-12-01 | 머지됨 |
| [#143](pulls/143.md) | feat: 약품 매칭 측정 스크립트에 짧은 가상 약품 오탐 검증 추가 | worud01253-creator | lcm9903 | 2026-12-01 | 머지됨 |
| [#142](pulls/142.md) | feat: 가이드 먹는 법 문장 build_easy_text() 추가 | RJ-Park | seol-ditto, lcm9903 | 2026-12-01 | 머지됨 |
| [#140](pulls/140.md) | docs: 명세 6장에 step·masked_lines 저장·비우기 반영 (#63) | lcm9903 | seol-ditto | 2026-12-01 | 머지됨 |
| [#139](pulls/139.md) | feat: 약품 매칭률 측정 스크립트에 정답 순위·OCR 오인식·소요 시간 평가 추가 | worud01253-creator | lcm9903 | 2026-12-01 | 머지됨 |
| [#137](pulls/137.md) | feat: 공용 테스트 처방 13건 약품 매칭률 측정 스크립트 추가 | worud01253-creator | lcm9903 | 2026-12-01 | 머지됨 |
| [#136](pulls/136.md) | docs: 배포를 Nginx 기준으로 정리하고 생활습관 카드 변경을 다른 문서에 반영 | seol-ditto | MJNSunny, lcm9903 | 2026-12-01 | 머지됨 |
| [#134](pulls/134.md) | feat: 처방전·약봉투 파일 저장소(FileStore) 로컬·S3 구현 | worud01253-creator | lcm9903, seol-ditto | 2026-12-01 | 머지됨 |
| [#132](pulls/132.md) | feat: scan 라우터 연결 준비 — 회원·상태 확인 공용화와 ErrorCode (#103, #98) | lcm9903 | seol-ditto | 2026-12-01 | 머지됨 |
| [#131](pulls/131.md) | feat: 처방 저장 공용 함수 create_prescription()와 POST /prescriptions (#61) | MJNSunny | lcm9903, worud01253-creator, RJ-Park, seol-ditto | 2026-12-01 | 머지됨 |
| [#130](pulls/130.md) | refactor: ScanStateError 코드를 ErrorCode로 바꾸고 라우터 에러 변환 추가 (#98) | lcm9903 | MJNSunny, seol-ditto | 2026-12-01 | 머지됨 |
| [#129](pulls/129.md) | docs: 1차 ERD medical_documents를 전체 ERD·마이그레이션과 맞추기 (#63) | lcm9903 | MJNSunny, seol-ditto | 2026-12-01 | 머지됨 |
| [#128](pulls/128.md) | feat: Structurer(parse_document_v1)와 공용 LLM 클라이언트 (#102) | lcm9903 | RJ-Park, seol-ditto, MJNSunny | 2026-12-01 | 머지됨 |
| [#127](pulls/127.md) | docs: 명세 7-1·7-7 생활습관 가이드 카드 모양·흐름 수정, 7-6 nginx 기준 | RJ-Park | lcm9903, seol-ditto, MJNSunny | 2026-12-01 | 머지됨 |
| [#126](pulls/126.md) | feat: 내 정보∙건강 프로필 API (#119) | seol-ditto | MJNSunny | 2026-12-01 | 머지됨 |
| [#120](pulls/120.md) | feat: OCR 결과에서 빠진 약 알림 추가 | lcm9903 | seol-ditto | 2026-11-30 | 머지됨 |
| [#117](pulls/117.md) | feat: parsed_result·masked_lines 암호화 저장 | lcm9903 | seol-ditto, RJ-Park, MJNSunny | 2026-11-30 | 머지됨 |
| [#116](pulls/116.md) | feat: 가이드 생성 시작 함수(start_guide_generation)와 테스트 폴더 분리 | RJ-Park | seol-ditto, MJNSunny | 2026-11-30 | 머지됨 |
| [#115](pulls/115.md) | docs: AGENTS.md 사용 안내(README·PR 템플릿) 및 .env 셸 접근 차단 | seol-ditto | worud01253-creator, lcm9903, RJ-Park, MJNSunny | 2026-11-30 | 머지됨 |
| [#114](pulls/114.md) | feat: 확정 처방 조회 공용 함수 get_confirmed_prescription()·복용 조건 문구 함수 추가 | seol-ditto | lcm9903, RJ-Park, MJNSunny | 2026-11-30 | 머지됨 |
| [#113](pulls/113.md) | feat: 생활습관 가이드 항목 고르기 함수 | RJ-Park | lcm9903, MJNSunny | 2026-11-30 | 머지됨 |
| [#110](pulls/110.md) | feat: 약 검색 DrugCatalog 구현과 GET /drugs 추가 | lcm9903 | seol-ditto, worud01253-creator | 2026-11-30 | 머지됨 |
| [#109](pulls/109.md) | feat: 추가 정보 입력 API (POST /users/me/profile) | MJNSunny | worud01253-creator, seol-ditto, lcm9903, RJ-Park | 2026-11-30 | 머지됨 |
| [#107](pulls/107.md) | docs: SDLC 문서(AGENTS·PRD·ARCHITECTURE) 추가 및 요구사항 정의서 md 이전 | seol-ditto | lcm9903, RJ-Park, worud01253-creator, MJNSunny | 2026-11-30 | 머지됨 |
| [#106](pulls/106.md) | feat: 가이드·챗봇 테이블7개 모델과 마이그레이션 | RJ-Park | lcm9903, MJNSunny | 2026-11-28 | 머지됨 |
| [#99](pulls/099.md) | fix: 시드 일정(dose_schedules)을 weekday 한 행만 만들도록 수정 | worud01253-creator | seol-ditto, MJNSunny | 2026-11-27 | 머지됨 |
| [#96](pulls/096.md) | feat: scan_repository(ScanRepo Tortoise 구현) | lcm9903 | worud01253-creator, seol-ditto, MJNSunny | 2026-11-27 | 머지됨 |
| [#95](pulls/095.md) | docs: ERD 파일명 변경 | seol-ditto | lcm9903, worud01253-creator | 2026-11-27 | 머지됨 |
| [#94](pulls/094.md) | feat: POST /scans 파일 검사 연결, 6장 에러 코드를 ErrorCode로 | lcm9903 | seol-ditto, MJNSunny | 2026-11-27 | 머지됨 |
| [#93](pulls/093.md) | docs: SDLC 및 AWS AI-DLC 조사 문서 작성 | worud01253-creator | seol-ditto | 2026-11-27 | 머지됨 |
| [#91](pulls/091.md) | feat: KST 기준 7일치 시드 데이터 및 약관 동의·주말 일정 보완 | worud01253-creator | seol-ditto, MJNSunny | 2026-11-27 | 머지됨 |
| [#90](pulls/090.md) | feat: 개발용 시드 회원 액세스 토큰 발급 스크립트 추가 | worud01253-creator | MJNSunny | 2026-11-27 | 머지됨 |
| [#87](pulls/087.md) | docs: 11/27 회의 결과에 따라 아키텍처 문서 및 기술스택 문서 수정 | seol-ditto | lcm9903 | 2026-11-27 | 머지됨 |
| [#86](pulls/086.md) | feat: POST /scans 파일 검사(크기·형식·암호·손상·페이지 수)와 PDF 페이지 펼치기 | lcm9903 | seol-ditto, worud01253-creator | 2026-11-27 | 머지됨 |
| [#85](pulls/085.md) | docs: 운영진 문의사항 답변 추가 | seol-ditto | MJNSunny | 2026-11-27 | 머지됨 |
| [#84](pulls/084.md) | feat: 가이드·챗봇 가짜 응답 API (명세서 7-1~7-6) | RJ-Park | lcm9903, seol-ditto | 2026-11-27 | 머지됨 |
| [#83](pulls/083.md) | fix: #47·#48 리뷰 반영 (scan job failed 로그 레벨, 6-2 용량 설명) | lcm9903 | seol-ditto | 2026-11-27 | 머지됨 |
| [#82](pulls/082.md) | refactor: 테스트 폴더 구조 단순화 | seol-ditto | lcm9903 | 2026-11-27 | 머지됨 |
| [#81](pulls/081.md) | chore: 파트별 라우터 뼈대 추가 | seol-ditto | RJ-Park | 2026-11-27 | 머지됨 |
| [#56](pulls/056.md) | feat: medical_documents에 step, masked_lines 칸 추가 | lcm9903 | RJ-Park, MJNSunny | 2026-11-27 | 머지됨 |
| [#55](pulls/055.md) | docs: 261127 회의록 추가 | seol-ditto | worud01253-creator, lcm9903, RJ-Park, MJNSunny | 2026-11-27 | 머지됨 |
| [#54](pulls/054.md) | docs: 261125, 261126 회의록 추가 | seol-ditto | worud01253-creator | 2026-11-26 | 머지됨 |
| [#53](pulls/053.md) | refactor: 테스트 폴더 기능별 정리, scan 공용 가짜 객체 분리, README 갱신 | seol-ditto | lcm9903 | 2026-11-26 | 머지됨 |
| [#52](pulls/052.md) | refactor: 공용 에러 정리 (ErrorCode, 422 VALIDATION_ERROR 형식) | MJNSunny | seol-ditto, RJ-Park, lcm9903 | 2026-11-26 | 머지됨 |
| [#49](pulls/049.md) | feat: OCR 결과에서 빠진 약 판단 함수 추가 | lcm9903 | seol-ditto | 2026-11-26 | 머지됨 |
| [#48](pulls/048.md) | refactor: apply_edits 칸별 분리, null 422, step 기본값 | lcm9903 | seol-ditto | 2026-11-26 | 머지됨 |
| [#47](pulls/047.md) | chore: scan 실패 로그 보완, CLOVA 설정 늦은 import | lcm9903 | seol-ditto | 2026-11-26 | 머지됨 |
| [#46](pulls/046.md) | feat: 카카오 로그인·토큰 재발급·로그아웃 API (명세 4-1) | MJNSunny | seol-ditto | 2026-11-26 | 머지됨 |
| [#43](pulls/043.md) | feat: OCR 후속작업 (CLOVA 설정 이동, 실제 응답 fixture, 확인 표시 규칙, 재시도 실패 로그) | lcm9903 | seol-ditto | 2026-11-26 | 머지됨 |
| [#42](pulls/042.md) | feat(db): 공용 테스트 처방 시나리오(13건) 시드 데이터 및 적재 스크립트 추가 | worud01253-creator | lcm9903 | 2026-11-26 | 머지됨 |
| [#41](pulls/041.md) | docs: RAG 문서 조각 테이블(rag_chunks) ERD 추가 | RJ-Park | seol-ditto, lcm9903 | 2026-11-26 | 머지됨 |
| [#38](pulls/038.md) | style: OCR 파일 ruff 경고 포맷 정리 | lcm9903 | seol-ditto | 2026-11-26 | 머지됨 |
| [#37](pulls/037.md) | feat: 복용 조건 표현 사전(RuleInstructionParser 추가) | lcm9903 | RJ-Park | 2026-11-26 | 머지됨 |
| [#36](pulls/036.md) | feat(ocr): fix: OCR 마스킹 누락 2건 수정 (귀하 이름, 두 줄 연락처) | lcm9903 | worud01253-creator | 2026-11-26 | 머지됨 |
| [#35](pulls/035.md) | ci: CI 워크플로 브랜치명·테스트 감지 조건 수정 | seol-ditto | worud01253-creator | 2026-11-26 | 머지됨 |
| [#34](pulls/034.md) | docs: 1주차, 2주차 멘토링 정리 | seol-ditto | MJNSunny | 2026-11-25 | 머지됨 |
| [#33](pulls/033.md) | feat(ocr): CLOVA OCR 클라이언트와 응답 fixture 추가 + Python 3.13 고정 | lcm9903 | MJNSunny | 2026-11-25 | 머지됨 |
| [#32](pulls/032.md) | docs: 홈 시안 변경(회전 약통) 와이어프레임 A-2 반영 | seol-ditto | worud01253-creator | 2026-11-25 | 머지됨 |
| [#31](pulls/031.md) | feat: 프론트 초기 세팅 (Vite∙React∙Tailwind∙라우터∙API 클라이언트∙홈 3D 약통) | seol-ditto | MJNSunny, lcm9903 | 2026-11-25 | 머지됨 |
| [#30](pulls/030.md) | docs: 261124 회의록 추가 | seol-ditto | lcm9903 | 2026-11-25 | 머지됨 |
| [#29](pulls/029.md) | docs: archify와 stack-diagram으로 도식화 문서 추가 | seol-ditto | MJNSunny, worud01253-creator | 2026-11-25 | 머지됨 |
| [#28](pulls/028.md) | feat: 공공데이터 의약품 정보 받기 스크립트 (e약은요·허가정보·허가 상세) | RJ-Park | lcm9903, MJNSunny | 2026-11-24 | 머지됨 |
| [#27](pulls/027.md) | feat: common tables | MJNSunny | worud01253-creator, RJ-Park, lcm9903, seol-ditto | 2026-11-24 | 머지됨 |
| [#26](pulls/026.md) | docs: 파트너 알림에 약이름 불포함으로 수정 | seol-ditto | MJNSunny | 2026-11-24 | 머지됨 |
| [#25](pulls/025.md) | feat(ocr): 공용함수와 처방 등록 OCR 서비스 로직 추가 (DB 연결 전) | lcm9903 | MJNSunny, RJ-Park, seol-ditto | 2026-11-24 | 머지됨 |
| [#24](pulls/024.md) | docs: 공용 테스트 처방 시나리오 나머지 7건 작성 (총 10건 완성) | worud01253-creator | lcm9903, RJ-Park | 2026-11-23 | 머지됨 |
| [#23](pulls/023.md) | docs: 11/19~11/23 회의록 추가 | seol-ditto | lcm9903 | 2026-11-23 | 머지됨 |
| [#22](pulls/022.md) | docs: API 명세서 5장 작성 + 기타 수정사항 반영 | seol-ditto | lcm9903, RJ-Park, MJNSunny | 2026-11-23 | 머지됨 |
| [#21](pulls/021.md) | docs: 기획문서 업데이트 | seol-ditto | RJ-Park | 2026-11-23 | 머지됨 |
| [#20](pulls/020.md) | docs: 기획문서 3건 업데이트 | seol-ditto | lcm9903 | 2026-11-23 | 머지됨 |
| [#19](pulls/019.md) | API 명세서 수정 | lcm9903 | seol-ditto | 2026-11-23 | 머지됨 |
| [#18](pulls/018.md) | docs: API 명세서 6장 7장·4장 리뷰와 ERD v2 반영 | lcm9903 | seol-ditto, RJ-Park, MJNSunny | 2026-11-21 | 머지됨 |
| [#17](pulls/017.md) | 제목: docs: API 명세서 7장 후속 정리 | RJ-Park | lcm9903 | 2026-11-20 | 머지됨 |
| [#16](pulls/016.md) | docs: 가이드 생성 시작 함수 시그니처 수정 | RJ-Park | MJNSunny | 2026-11-20 | 머지됨 |
| [#15](pulls/015.md) | docs: API 명세서 섹션 4 | MJNSunny | seol-ditto, RJ-Park, lcm9903 | 2026-11-20 | 머지됨 |
| [#14](pulls/014.md) | docs: 공용 테스트 처방 시나리오 1차 3건 작성 | worud01253-creator | lcm9903 | 2026-11-20 | 머지됨 |
| [#13](pulls/013.md) | docs: API 명세서 가이드·챗봇 작성 | RJ-Park | lcm9903, MJNSunny | 2026-11-20 | 머지됨 |
| [#12](pulls/012.md) | docs: API 명세서 채민 작성 | lcm9903 | RJ-Park | 2026-11-20 | 머지됨 |
| [#11](pulls/011.md) | docs: planning 기획문서 4건 폴더 생성 | seol-ditto | RJ-Park | 2026-11-20 | 머지됨 |
| [#10](pulls/010.md) | docs: API 명세서 템플릿 문서 작성 | seol-ditto | MJNSunny | 2026-11-20 | 머지됨 |
| [#9](pulls/009.md) | 어제 회의 정리 | lcm9903 | seol-ditto | 2026-11-19 | 닫힘(머지 안 됨) |
| [#8](pulls/008.md) | docs: 261118 회의록 추가, 261117 회의록 위치 변경 | seol-ditto | lcm9903 | 2026-11-18 | 머지됨 |
| [#7](pulls/007.md) | docs: 사용자 시나리오, 와이어프레임 파트 A 문서 추가 | seol-ditto | worud01253-creator | 2026-11-18 | 닫힘(머지 안 됨) |
| [#6](pulls/006.md) | docs: 파트 B 와이어프레임 작성 | worud01253-creator | jiyoungestrella, RJ-Park | 2026-11-18 | 닫힘(머지 안 됨) |
| [#4](pulls/004.md) | 261117 회의 기록 | lcm9903 | seol-ditto | 2026-11-17 | 머지됨 |
| [#3](pulls/003.md) | chore: merge template | seol-ditto | worud01253-creator | 2026-11-17 | 머지됨 |
| [#2](pulls/002.md) | docs: 템플릿 문서 추가 | seol-ditto | worud01253-creator | 2026-11-17 | 머지됨 |
| [#1](pulls/001.md) | docs: 템플릿 문서 추가 | seol-ditto | jiyoungestrella, RJ-Park | 2026-11-17 | 머지됨 |

## 이슈

| 번호 | 제목 | 작성 | 의견을 남긴 사람 | 날짜 | 상태 |
|---|---|---|---|---|---|
| [#213](issues/213.md) | fix: 끊은 뒤 설명 예외가 "중단한 뒤에도 괜찮아요"까지 통과시키는 문제 (verify_rules, PR #211 후속) \| ~ 12/18 | lcm9903 |  | 2026-12-09 | 닫힘 |
| [#208](issues/208.md) | fix: 가이드 검증 규칙 오탐·놓침 고치기 (verify_rules_v2, PR #204 후속) \| ~ 12/18 | lcm9903 | seol-ditto | 2026-12-09 | 닫힘 |
| [#201](issues/201.md) | fix: 업로드 사진의 EXIF(위치 정보) 지우기 \| ~ 12/18 | lcm9903 | seol-ditto | 2026-12-08 | 닫힘 |
| [#165](issues/165.md) | test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 확인 | lcm9903 |  | 2026-12-03 | 닫힘 |
| [#163](issues/163.md) | feat: 큰 용량 확인 표시와 약봉투 안내 줄 무시 (#67 후속) | lcm9903 |  | 2026-12-03 | 닫힘 |
| [#162](issues/162.md) | chore: 가이드 생성 메모리 측정과 12/9 결정 반영(compose에서 ai-worker·redis 빼기) \| 기한: ~12/9(수) | lcm9903 |  | 2026-12-03 | 닫힘 |
| [#141](issues/141.md) | feat: 약품 매칭 측정 스크립트에 짧은 가상 약품 오탐 검증 추가 및 기준값 확정 | worud01253-creator |  | 2026-12-01 | 닫힘 |
| [#138](issues/138.md) | feat: 약품 매칭률 측정 스크립트에 정답 순위·OCR 오인식 변형·소요 시간 평가 추가 | worud01253-creator |  | 2026-12-01 | 닫힘 |
| [#135](issues/135.md) | feat: 공용 테스트 처방 기준 약품 매칭률 측정 스크립트 추가 | worud01253-creator |  | 2026-12-01 | 닫힘 |
| [#133](issues/133.md) | feat: 처방전·약봉투 파일 저장소(FileStore 로컬/S3) 및 만료 파일 정리 작업 구현 | worud01253-creator |  | 2026-12-01 | 닫힘 |
| [#125](issues/125.md) | feat: document_pages.ocr_text 저장 시 암호화 (2차) | lcm9903 |  | 2026-12-01 | 닫힘 |
| [#124](issues/124.md) | chore: 약 검색 유사도 기준값 조정 (매칭률 측정 후) | lcm9903 |  | 2026-12-01 | 닫힘 |
| [#123](issues/123.md) | feat: verify_guide() 원문 대조·빠진 약·금지 문장 검사 \| 기한: ~12/4(금) | lcm9903 |  | 2026-12-01 | 닫힘 |
| [#122](issues/122.md) | fix: A-1 생년월일 문구를 서버와 맞추기 \| 기한: ~12/4(금) | seol-ditto |  | 2026-11-30 | 닫힘 |
| [#121](issues/121.md) | feat: B-2 빠진 약 알림 배너 (possibly_missing) \| 기한: ~12/4(금) | seol-ditto |  | 2026-11-30 | 닫힘 |
| [#119](issues/119.md) | feat: 내 정보·건강 프로필 API (GET /users/me, GET·PUT /users/me/health-profile) \| 기한: ~12/3(목) | seol-ditto |  | 2026-11-30 | 닫힘 |
| [#118](issues/118.md) | fix: 시드의 확정 문서는 parsed_result를 비워 두기 \| 기한: ~12/4(금) | seol-ditto |  | 2026-11-30 | 닫힘 |
| [#112](issues/112.md) | feat: 약 검색에 성분명 검색 추가 (2차) | seol-ditto |  | 2026-11-30 | 닫힘 |
| [#111](issues/111.md) | feat: 추가 정보 입력 전 회원의 API 접근 막기 (PROFILE_REQUIRED) | MJNSunny |  | 2026-11-30 | 닫힘 |
| [#108](issues/108.md) | feat: 추가 정보 입력 API (POST /users/me/profile) \| 기한 : ~12/1(화) | MJNSunny |  | 2026-11-30 | 닫힘 |
| [#105](issues/105.md) | chore: 정리 작업 실행 진입점(cleanup 서비스) \| 기한: #65 머지 후 | lcm9903 |  | 2026-11-27 | 닫힘 |
| [#104](issues/104.md) | feat: parsed_result·masked_lines 암호화 저장 | lcm9903 |  | 2026-11-27 | 닫힘 |
| [#103](issues/103.md) | feat: scan 조회·수정·확정·취소 라우터 연결 \| 기한: ~12/4(금) | lcm9903 |  | 2026-11-27 | 닫힘 |
| [#102](issues/102.md) | feat: OCR 결과 정리 LLM(Structurer, parse_document_v1) \| 기한: ~12/3(목) | lcm9903 |  | 2026-11-27 | 닫힘 |
| [#101](issues/101.md) | feat: 챗봇 `meta의 `masked_content`를 `mask_text()`로 가리기 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#100](issues/100.md) | refactor: 가이드·챗봇 테스트 폴더를 guide·chat으로 나누기 | seol-ditto | RJ-Park | 2026-11-27 | 닫힘 |
| [#98](issues/098.md) | refactor: ScanStateError 글자 코드를 ErrorCode로 바꾸기 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#97](issues/097.md) | fix: 시드 일정(dose_schedules)을 weekday 한 행만 만들도록 되돌리기 | MJNSunny |  | 2026-11-27 | 닫힘 |
| [#92](issues/092.md) | docs: SDLC 및 AWS AI-DLC 조사 문서 작성 | worud01253-creator |  | 2026-11-27 | 닫힘 |
| [#89](issues/089.md) | feat: 한국 시간(KST) 기준 7일치 시드 데이터 및 약관 동의 보완 | worud01253-creator |  | 2026-11-27 | 닫힘 |
| [#88](issues/088.md) | feat: 개발용 시드 회원 액세스 토큰 발급 스크립트 추가 | worud01253-creator |  | 2026-11-27 | 닫힘 |
| [#80](issues/080.md) | feat: 약 검색 DrugCatalog 구현과 GET /drugs \| 기한: ~11/30(월) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#79](issues/079.md) | feat: DUR(병용금기·임부·노인 주의) 안내 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#78](issues/078.md) | feat: 처방전 질병코드로 건강 프로필 추가 제안 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#77](issues/077.md) | feat: 졸음·어지러움 주의 배지 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#76](issues/076.md) | test: 3D 홈 화면 메모리 사용량 확인 \| 기한: ~12/9(수) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#75](issues/075.md) | docs: 요구사항 NFR-007·명세 3-1 배포 구조 수정 \| 기한: ~12/4(금) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#74](issues/074.md) | feat: 확정 처방 조회 공용 함수 get_confirmed_prescription() \| 기한: ~12/2(수) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#73](issues/073.md) | docs: AGENTS.md·PRD.md·ARCHITECTURE.md 작성 \| 기한: ~12/1(화) 16시 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#72](issues/072.md) | test: 가이드 프롬프트 버전별 결과 기록과 Haiku·Sonnet 비교 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#71](issues/071.md) | feat: 생활습관 가이드 방식 확정과 명세 7장 수정 \| 기한: ~12/2(수) (가능성 확인은 11/27, 7-6 비고는 12/4) | seol-ditto | RJ-Park | 2026-11-27 | 닫힘 |
| [#70](issues/070.md) | feat: 가이드·챗봇 테이블 7개 모델과 마이그레이션 \| 기한: ~12/1(화) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#69](issues/069.md) | feat: 가이드·챗봇 가짜 응답 API \| 기한: ~11/27(금) | seol-ditto | RJ-Park | 2026-11-27 | 닫힘 |
| [#68](issues/068.md) | test: 다른 OCR 서비스와 비교 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#67](issues/067.md) | docs: OCR 칸별 정확도 문서 \| 기한: ~12/11(금) | seol-ditto | lcm9903 | 2026-11-27 | 닫힘 |
| [#66](issues/066.md) | test: OCR·가이드 생성 메모리 측정과 AI 워커 컨테이너 결정 \| 기한: ~12/9(수) | seol-ditto | lcm9903 | 2026-11-27 | 닫힘 |
| [#65](issues/065.md) | feat: scan 업로드·원본 이미지 API에 파일 저장소 연결 \| 기한: 재경님 파일 저장 코드 머지 후(12/4 목표) | seol-ditto | lcm9903 | 2026-11-27 | 닫힘 |
| [#64](issues/064.md) | feat: verify_guide() 생활습관 카드 약 중단 권유 검사 \| 기한: ~12/4(금) | seol-ditto | lcm9903 | 2026-11-27 | 닫힘 |
| [#63](issues/063.md) | feat: medical_documents에 step·masked_lines 칸 추가 마이그레이션 \| 기한: ~12/1(화) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#62](issues/062.md) | docs: 명세 4-1 쿠키·배포 구조, 4-9 #2 수정 \| 기한 : ~12/4(금) | seol-ditto | MJNSunny | 2026-11-27 | 닫힘 |
| [#61](issues/061.md) | feat: 처방 저장 공용 함수 create_prescription() \| 기한 : ~12/2(수) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#60](issues/060.md) | test: 테스트 처방 13건으로 약품 매칭률 측정 \| 기한 : ~12/3(목) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#59](issues/059.md) | chore: AWS EC2 배포 설정 정리 (prod compose, nginx, Docker Hub) \| 기한 : ~12/18(금), 중간 단계 기한 있음 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#58](issues/058.md) | feat: 처방전 파일 저장소(로컬·S3)와 정리 작업 주기 실행 \| 기한 : ~ 12/4(금) | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#57](issues/057.md) | docs: SDLC 조사와 우리 프로젝트 적용 방법 정리 \| 기한: ~ 12/1(화) 12시 | seol-ditto |  | 2026-11-27 | 닫힘 |
| [#51](issues/051.md) | chore: 만료∙무효화된 `refresh_tokens` 행 정리 | seol-ditto |  | 2026-11-26 | 닫힘 |
| [#50](issues/050.md) | refactor: 공용 에러 정리 (`ErrorCode Enum, jwt.py HTTPException`, 422 형식) | seol-ditto |  | 2026-11-26 | 닫힘 |
| [#45](issues/045.md) | feat: OCR 결과에서 빠진 약 알림 추가 | seol-ditto |  | 2026-11-26 | 닫힘 |
| [#44](issues/044.md) | refactor: `ClovaOcrClient.from_config()` 설정을 부를 때만 읽도록 수정 | seol-ditto |  | 2026-11-26 | 닫힘 |
| [#40](issues/040.md) | feat: scan 실패 시 예외 종류명만 로그에 남기기 | seol-ditto |  | 2026-11-26 | 닫힘 |
| [#39](issues/039.md) | refactor: `apply_edits` 함수 분리 (C901 복잡도 23) | seol-ditto | lcm9903 | 2026-11-26 | 닫힘 |
| [#5](issues/005.md) | [docs] 와이어프레임 작성 | worud01253-creator |  | 2026-11-18 | 닫힘 |
