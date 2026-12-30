# 트러블슈팅별 참여자

[트러블슈팅 문서](troubleshooting.md)의 항목마다 출처로 적힌 PR·이슈의 작성자와 의견을 남긴 사람을 연결한 표입니다.
PR 전체의 참여자이므로, 누가 어떤 제안을 했는지는 번호를 눌러 진행 과정에서 확인합니다.


## 1. API 에러 형식

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 1-1. 422가 `{"detail": [...]}`로 나가서 프론트가 어느 칸이 틀렸는지 못 보여 줌 | [#46](pulls/046.md) feat: 카카오 로그인·토큰 재발급·로그아웃 API (명세 4-1) | MJNSunny | seol-ditto |
|  | [#52](pulls/052.md) refactor: 공용 에러 정리 (ErrorCode, 422 VALIDATION_ERROR 형식) | MJNSunny | seol-ditto, RJ-Park, lcm9903 |
| 1-2. 깨진 JSON, 404·405·500, 본문을 못 읽은 400이 1-1 형식이 아님 | [#52](pulls/052.md) refactor: 공용 에러 정리 (ErrorCode, 422 VALIDATION_ERROR 형식) | MJNSunny | seol-ditto, RJ-Park, lcm9903 |
| 1-3. 파이썬 내부 에러 문장이 `fields`에 그대로 나감 | [#109](pulls/109.md) feat: 추가 정보 입력 API (POST /users/me/profile) | MJNSunny | worud01253-creator, seol-ditto, lcm9903, RJ-Park |
| 1-4. 에러 코드를 글자로 써서 오타 위험 | [#46](pulls/046.md) feat: 카카오 로그인·토큰 재발급·로그아웃 API (명세 4-1) | MJNSunny | seol-ditto |
|  | [#52](pulls/052.md) refactor: 공용 에러 정리 (ErrorCode, 422 VALIDATION_ERROR 형식) | MJNSunny | seol-ditto, RJ-Park, lcm9903 |
|  | [#130](pulls/130.md) refactor: ScanStateError 코드를 ErrorCode로 바꾸고 라우터 에러 변환 추가 (#98) | lcm9903 | MJNSunny, seol-ditto |
| 1-5. `null`을 보내면 500 | [#48](pulls/048.md) refactor: apply_edits 칸별 분리, null 422, step 기본값 | lcm9903 | seol-ditto |
|  | [#149](pulls/149.md) feat: scan 조회·수정·확정·취소 라우터 연결 (#103) | lcm9903 | seol-ditto |

## 2. 인증·로그인

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 2-1. 리프레시 토큰 수명이 14일이 아니라 14분 | [#52](pulls/052.md) refactor: 공용 에러 정리 (ErrorCode, 422 VALIDATION_ERROR 형식) | MJNSunny | seol-ditto, RJ-Park, lcm9903 |
| 2-2. 탈퇴 후 재가입 시 옛 행 삭제와 새 회원 생성이 따로 실행됨 | [#46](pulls/046.md) feat: 카카오 로그인·토큰 재발급·로그아웃 API (명세 4-1) | MJNSunny | seol-ditto |
| 2-3. 카카오 로그인 `state` 검사 순서 | 번호 없음 | | |
| 2-4. 프론트·백엔드가 다른 사이트면 로그인 쿠키가 막힘 | [#15](pulls/015.md) docs: API 명세서 섹션 4 | MJNSunny | seol-ditto, RJ-Park, lcm9903 |
|  | [#136](pulls/136.md) docs: 배포를 Nginx 기준으로 정리하고 생활습관 카드 변경을 다른 문서에 반영 | seol-ditto | MJNSunny, lcm9903 |
| 2-5. 개발용 `dev_token`이 두 번 읽힘 | 번호 없음 | | |
| 2-6. 추가 정보 입력 전 회원이 다른 API를 부를 수 있음 | [#200](pulls/200.md) feat: 추가 정보 입력 전 회원은 API 403 PROFILE_REQUIRED (#111) | MJNSunny | seol-ditto, lcm9903 |

## 3. DB·동시성·트랜잭션

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 3-1. 복용 조건 변경과 복용 체크가 동시에 오면 교착(Deadlock) → 500 | [#178](pulls/178.md) feat: recalculate_schedule 및 create_prescription에 judge_flower 연결 | worud01253-creator | seol-ditto, MJNSunny |
| 3-2. 동시성 테스트가 회귀를 못 잡음 | [#177](pulls/177.md) feat: 복용 체크·취소 PATCH /intakes/{intake_id}와 꽃 판정 연결 (명세 4장) | MJNSunny | worud01253-creator, seol-ditto |
|  | [#178](pulls/178.md) feat: recalculate_schedule 및 create_prescription에 judge_flower 연결 | worud01253-creator | seol-ditto, MJNSunny |
|  | [#14](pulls/014.md) docs: 공용 테스트 처방 시나리오 1차 3건 작성 | worud01253-creator | lcm9903 |
| 3-3. 마지막 두 칸을 동시에 체크하면 꽃이 안 핌 | [#177](pulls/177.md) feat: 복용 체크·취소 PATCH /intakes/{intake_id}와 꽃 판정 연결 (명세 4장) | MJNSunny | worud01253-creator, seol-ditto |
| 3-4. 같은 약에 계산된 시각이 같은 회차 → `IntegrityError` 500 | [#151](pulls/151.md) feat: 조건 변경 뒤 시간표·복용 기록 재계산 recalculate_schedule() (명세 4장) | MJNSunny | seol-ditto, worud01253-creator, lcm9903 |
|  | [#166](pulls/166.md) feat: 복용 조건 고르기 PATCH /dose-conditions/{condition_id} (명세 6장) | lcm9903 | seol-ditto, MJNSunny |
| 3-5. 상태를 보지 않고 덮어쓰는 UPDATE | [#116](pulls/116.md) feat: 가이드 생성 시작 함수(start_guide_generation)와 테스트 폴더 분리 | RJ-Park | seol-ditto, MJNSunny |
|  | [#131](pulls/131.md) feat: 처방 저장 공용 함수 create_prescription()와 POST /prescriptions (#61) | MJNSunny | lcm9903, worud01253-creator, RJ-Park, seol-ditto |
| 3-6. [다시 시도]를 거의 동시에 두 번 누르면 두 번째가 500 [진행 중] | [#207](pulls/207.md) feat: 가이드 조회·다시 시도·목록 API 연결 | RJ-Park | seol-ditto, MJNSunny, coderabbitai[bot] |
| 3-7. 하루 업로드 20회 제한을 동시 요청으로 조금 넘을 수 있음 | [#153](pulls/153.md) feat: scan 업로드·원본 이미지 API에 파일 저장소 연결 (#65) | lcm9903 | seol-ditto |

## 4. 처방 인식(OCR·scan)

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 4-1. 개인정보 마스킹 누락 | 번호 없음 | | |
| 4-2. 아이폰 사진의 위치 정보(EXIF GPS)가 저장되고 CLOVA로도 나감 | [#198](pulls/198.md) test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto |
|  | [#209](pulls/209.md) fix: 업로드 사진의 EXIF(위치 정보)를 지우고 방향대로 세워 다시 저장 (#201) | lcm9903 | seol-ditto |
| 4-3. 사진 다시 저장 메모리가 동시 업로드 수만큼 늘어남 | [#209](pulls/209.md) fix: 업로드 사진의 EXIF(위치 정보)를 지우고 방향대로 세워 다시 저장 (#201) | lcm9903 | seol-ditto |
| 4-4. 압축 폭탄 사진·큰 PDF로 500 | [#86](pulls/086.md) feat: POST /scans 파일 검사(크기·형식·암호·손상·페이지 수)와 PDF 페이지 펼치기 | lcm9903 | seol-ditto, worud01253-creator |
|  | [#209](pulls/209.md) fix: 업로드 사진의 EXIF(위치 정보)를 지우고 방향대로 세워 다시 저장 (#201) | lcm9903 | seol-ditto |
| 4-5. PDF를 그리는 동안 다른 요청이 멈춤 | [#94](pulls/094.md) feat: POST /scans 파일 검사 연결, 6장 에러 코드를 ErrorCode로 | lcm9903 | seol-ditto, MJNSunny |
| 4-6. scan이 실패해도 원인을 알 수 없음 | [#47](pulls/047.md) chore: scan 실패 로그 보완, CLOVA 설정 늦은 import | lcm9903 | seol-ditto |
|  | [#83](pulls/083.md) fix: #47·#48 리뷰 반영 (scan job failed 로그 레벨, 6-2 용량 설명) | lcm9903 | seol-ditto |
| 4-7. 모듈을 import만 해도 `.env`를 읽음 | [#43](pulls/043.md) feat: OCR 후속작업 (CLOVA 설정 이동, 실제 응답 fixture, 확인 표시 규칙, 재시도 실패 로그) | lcm9903 | seol-ditto |
|  | [#47](pulls/047.md) chore: scan 실패 로그 보완, CLOVA 설정 늦은 import | lcm9903 | seol-ditto |
| 4-8. 먹지 않는 약 줄에 "복용 조건을 확인해 주세요"가 같이 뜸 | [#43](pulls/043.md) feat: OCR 후속작업 (CLOVA 설정 이동, 실제 응답 fixture, 확인 표시 규칙, 재시도 실패 로그) | lcm9903 | seol-ditto |
|  | [#210](pulls/210.md) feat: 처방 인식에서 확실한 비경구약 이름이면 is_oral false (#188·#195 리뷰) | lcm9903 | seol-ditto |
| 4-9. 빠진 약 알림에서 일반 단어가 약 이름 후보로 잡힘 | [#159](pulls/159.md) docs: OCR 칸별 정확도 측정과 결과 문서 (#67) | lcm9903 | seol-ditto, worud01253-creator |
| 4-10. 큰 용량·약봉투 안내 줄 | [#159](pulls/159.md) docs: OCR 칸별 정확도 측정과 결과 문서 (#67) | lcm9903 | seol-ditto, worud01253-creator |
|  | [#164](pulls/164.md) feat: 큰 용량 확인 표시·약봉투 안내 줄 무시 (#163) | lcm9903 | seol-ditto |
| 4-11. 확인 화면 원본 이미지 API 명세와 코드가 다름 | [#153](pulls/153.md) feat: scan 업로드·원본 이미지 API에 파일 저장소 연결 (#65) | lcm9903 | seol-ditto |
| 4-12. 읽기 제한 90초를 잘못 이해함 | [#160](pulls/160.md) docs: OCR 처리 중 메모리 측정 결과와 AI 워커·uvicorn 수 제안 (#66) | lcm9903 | seol-ditto, RJ-Park |
|  | [#168](pulls/168.md) feat: B-1 처방 사진 올리기·읽는 중, B-2 인식 결과 확인 기본형 (명세 6장) | seol-ditto | lcm9903, MJNSunny |

## 5. 복용 조건·시간표·복용 기록

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 5-1. "아침 식후"인데 시각만 08:30 | [#191](pulls/191.md) fix: 분 없는 식전·식후는 원문 읽을 때 30분으로 채우기 | lcm9903 | seol-ditto |
| 5-2. "식후 2시간"이 "식후 30분"으로 저장될 뻔함 | [#191](pulls/191.md) fix: 분 없는 식전·식후는 원문 읽을 때 30분으로 채우기 | lcm9903 | seol-ditto |
| 5-3. 손대지 않은 회차의 빈 분 칸 | [#192](pulls/192.md) fix: 스캔 확인 화면 분 칸을 비우면 30분으로 저장, 약사 확인 결정 요구사항 반영 | seol-ditto | lcm9903 |
| 5-4. 4장과 5장이 "확인 필요" 판단을 다르게 함 | [#150](pulls/150.md) fix: 회차 확인 필요 판단을 dose_reason() ∙ dose_schedule_status() 한 곳으로 맞춤 (#147, #146) | seol-ditto | MJNSunny |
| 5-5. 시드 데이터가 1차 ERD와 다름 | 번호 없음 | | |

## 6. 약 데이터·약 검색

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 6-1. 점안액·질정·주사가 먹는 약(`is_oral = true`)으로 들어감 | [#144](pulls/144.md) feat: 가이드 30초 판단 공통 함수 is_guide_timed_out() 추가 | RJ-Park | seol-ditto |
|  | [#145](pulls/145.md) fix: 약 is_oral을 이름·용법 먼저 보고 정하기 | RJ-Park | lcm9903, MJNSunny |
| 6-2. 먹지 않는 약에 "드세요" | [#144](pulls/144.md) feat: 가이드 30초 판단 공통 함수 is_guide_timed_out() 추가 | RJ-Park | seol-ditto |
| 6-3. OCR이 "후시딘 연 고"처럼 띄어 읽으면 비경구약 검사를 빠져나감 | [#188](pulls/188.md) feat: 먹는 약이 아닌 게 확실한 이름은 처방 저장 422 (12/2 회의 안건 5) | MJNSunny | lcm9903, RJ-Park |
|  | [#195](pulls/195.md) fix: 먹는 약이 아닌 이름 검사에서 공백 무시 (#188 리뷰) | MJNSunny | lcm9903 |
|  | [#210](pulls/210.md) feat: 처방 인식에서 확실한 비경구약 이름이면 is_oral false (#188·#195 리뷰) | lcm9903 | seol-ditto |
| 6-4. 상세정보 받기 오류 페이지가 저장됨, 줄 중복 | 번호 없음 | | |
| 6-5. 약 검색 유사도 기준값 | [#173](pulls/173.md) chore: 약 검색 유사도 기준값 0.35로 확정 | lcm9903 | worud01253-creator |
| 6-6. 상품명에 성분명이 이미 있는데 또 붙음 | 번호 없음 | | |

## 7. 가이드 생성·LLM

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 7-1. LLM 클라이언트가 두 개 생겨 동시 호출 제한이 두 배로 풀림 | [#183](pulls/183.md) feat:복약 가이드 생성 연결 | RJ-Park | seol-ditto, lcm9903 |
| 7-2. 가이드 실패 경우 중 일부가 테스트에 없음 | [#183](pulls/183.md) feat:복약 가이드 생성 연결 | RJ-Park | seol-ditto, lcm9903 |
|  | [#146](pulls/146.md) feat: 처방 조회 API (내 약 목록, 처방 상세, 약 상세) | seol-ditto | lcm9903, RJ-Park |
| 7-3. 구조화 스키마에서 `title`·`description` 칸이 사라짐 | [#128](pulls/128.md) feat: Structurer(parse_document_v1)와 공용 LLM 클라이언트 (#102) | lcm9903 | RJ-Park, seol-ditto, MJNSunny |
|  | [#102](issues/102.md) feat: OCR 결과 정리 LLM(Structurer, parse_document_v1) \| 기한: ~12/3(목) | lcm9903 |  |
| 7-4. 배포 후 `prompt_versions`가 비어 OCR·가이드 구조화 실패 [진행 중] | [#128](pulls/128.md) feat: Structurer(parse_document_v1)와 공용 LLM 클라이언트 (#102) | lcm9903 | RJ-Park, seol-ditto, MJNSunny |
|  | [#218](pulls/218.md) chore(infra): deployment.sh 프롬프트 초기 등록 추가 및 certbot 재시작 정책 설정 | worud01253-creator | coderabbitai[bot], MJNSunny, seol-ditto |
| 7-5. 프롬프트 문제로 가이드 내용이 빠지거나 위험해짐 | 번호 없음 | | |
| 7-6. 로그 형식 오타 | [#189](pulls/189.md) feat: 복약 가이드 verify_guide 연결 | RJ-Park | seol-ditto, lcm9903 |

## 8. 가이드·챗봇 검증 규칙(`verify_rules.py`)

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|

## 9. 프론트엔드

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 9-1. 홈 [먹었어요]를 더블클릭하면 체크가 되돌아감 | [#187](pulls/187.md) fix: 홈 [먹었어요] 더블클릭 시 체크가 되돌아가는 문제 수정 | seol-ditto | MJNSunny |
|  | [#184](pulls/184.md) feat: 홈 [먹었어요]를 PATCH /intakes에 연결, 꽃은 just_bloomed일 때만 피어나기 (A-2) | seol-ditto | MJNSunny |
| 9-2. 응답 순서가 바뀌어 꽃이 안 보임 | [#184](pulls/184.md) feat: 홈 [먹었어요]를 PATCH /intakes에 연결, 꽃은 just_bloomed일 때만 피어나기 (A-2) | seol-ditto | MJNSunny |
| 9-3. 홈 ↔ 내 약을 16번쯤 오가면 "Too many active WebGL contexts" | [#196](pulls/196.md) fix: 3D 홈 약통의 WebGL 컨텍스트 반납, 가만히 있을 때 그리기 줄이기 (#76) | seol-ditto | lcm9903, MJNSunny |
|  | [#76](issues/076.md) test: 3D 홈 화면 메모리 사용량 확인 \| 기한: ~12/9(수) | seol-ditto |  |
| 9-4. 챗봇(F-1) 스트리밍 | [#202](pulls/202.md) feat: F-1 챗봇 상담 웹 구현(가짜 데이터) | seol-ditto | lcm9903, RJ-Park |
| 9-5. 그 밖의 화면 문제 | 번호 없음 | | |
| 9-6. 아이폰에서 로컬 개발 서버가 안 열림 | [#198](pulls/198.md) test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto |

## 10. 배포·인프라

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 10-1. 배포 스크립트가 바뀐 compose와 안 맞음 | [#194](pulls/194.md) chore: 배포용 docker-compose.prod.yml 수정 (S3 연결, 워커·Redis 제외) | worud01253-creator | seol-ditto, MJNSunny |
| 10-2. `AWS_S3_BUCKET`이 비어도 compose가 그냥 뜸 | [#194](pulls/194.md) chore: 배포용 docker-compose.prod.yml 수정 (S3 연결, 워커·Redis 제외) | worud01253-creator | seol-ditto, MJNSunny |
| 10-3. 휴대폰 사진 한 장만 올려도 nginx 413 | [#194](pulls/194.md) chore: 배포용 docker-compose.prod.yml 수정 (S3 연결, 워커·Redis 제외) | worud01253-creator | seol-ditto, MJNSunny |
| 10-4. 그 밖의 배포 설정 | 번호 없음 | | |

## 11. 테스트·CI·개발 환경

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 11-1. CI가 PR을 못 잡음 | [#35](pulls/035.md) ci: CI 워크플로 브랜치명·테스트 감지 조건 수정 | seol-ditto | worud01253-creator |
|  | [#53](pulls/053.md) refactor: 테스트 폴더 기능별 정리, scan 공용 가짜 객체 분리, README 갱신 | seol-ditto | lcm9903 |
| 11-2. dev 머지 후 `uv.lock`이 깨짐 → CI `uv sync --frozen` 실패 | [#134](pulls/134.md) feat: 처방전·약봉투 파일 저장소(FileStore) 로컬·S3 구현 | worud01253-creator | lcm9903, seol-ditto |
| 11-3. 머지 커밋 때문에 `conftest.py`에 같은 정의가 두 번 | [#117](pulls/117.md) feat: parsed_result·masked_lines 암호화 저장 | lcm9903 | seol-ditto, RJ-Park, MJNSunny |
|  | [#120](pulls/120.md) feat: OCR 결과에서 빠진 약 알림 추가 | lcm9903 | seol-ditto |
| 11-4. 테스트 파일이 다른 테스트 파일을 import | [#53](pulls/053.md) refactor: 테스트 폴더 기능별 정리, scan 공용 가짜 객체 분리, README 갱신 | seol-ditto | lcm9903 |
|  | [#82](pulls/082.md) refactor: 테스트 폴더 구조 단순화 | seol-ditto | lcm9903 |
| 11-5. 에디터가 들여쓰기·파일 끝을 바꿔 diff가 생김 | [#174](pulls/174.md) fix: 시드 확정 문서 parsed_result 비우기 및 비경구약 시드 정리 (#118) | worud01253-creator | seol-ditto |
|  | [#178](pulls/178.md) feat: recalculate_schedule 및 create_prescription에 judge_flower 연결 | worud01253-creator | seol-ditto, MJNSunny |
| 11-6. Windows에서 `run_test.sh`가 막힘 | [#214](pulls/214.md) fix: 끊은 뒤 설명 예외가 "중단한 뒤에도 괜찮아요"까지 통과시키는 문제 (verify_rules_v3, #213) | lcm9903 | seol-ditto, coderabbitai[bot], RJ-Park |
| 11-7. AI 도구가 `.env`를 읽을 수 있음 | [#115](pulls/115.md) docs: AGENTS.md 사용 안내(README·PR 템플릿) 및 .env 셸 접근 차단 | seol-ditto | worud01253-creator, lcm9903, RJ-Park, MJNSunny |
| 11-8. 테스트에서 외부 API를 부름 | [#43](pulls/043.md) feat: OCR 후속작업 (CLOVA 설정 이동, 실제 응답 fixture, 확인 표시 규칙, 재시도 실패 로그) | lcm9903 | seol-ditto |

## 12. Git·PR 협업

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 12-1. 아직 머지 안 된 PR 커밋이 내 PR에 섞임 | [#161](pulls/161.md) test: CLOVA·Claude Haiku 5.5·PaddleOCR 칸별 비교 (#68) | lcm9903 | seol-ditto |
|  | [#166](pulls/166.md) feat: 복용 조건 고르기 PATCH /dose-conditions/{condition_id} (명세 6장) | lcm9903 | seol-ditto, MJNSunny |
| 12-2. 충돌 정리 중 줄이 사라지거나 충돌 표시가 남음 | [#171](pulls/171.md) feat: 복약 가이드 프롬프트 guide_medication_v1과 내용 만들기 | RJ-Park | lcm9903, seol-ditto |
|  | [#164](pulls/164.md) feat: 큰 용량 확인 표시·약봉투 안내 줄 무시 (#163) | lcm9903 | seol-ditto |
| 12-3. 충돌 난 PR은 CI·디스코드 알림이 안 돎 | [#164](pulls/164.md) feat: 큰 용량 확인 표시·약봉투 안내 줄 무시 (#163) | lcm9903 | seol-ditto |
| 12-4. 팀 결정 전인 내용을 문서에 "확정"으로 반영 | [#204](pulls/204.md) test: 복약 가이드 Haiku·Sonnet 비교 | RJ-Park | seol-ditto, lcm9903 |
| 12-5. PR 본문이 실제와 다름 | [#166](pulls/166.md) feat: 복용 조건 고르기 PATCH /dose-conditions/{condition_id} (명세 6장) | lcm9903 | seol-ditto, MJNSunny |
|  | [#189](pulls/189.md) feat: 복약 가이드 verify_guide 연결 | RJ-Park | seol-ditto, lcm9903 |
|  | [#198](pulls/198.md) test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto |

## 13. 측정·비교 스크립트와 문서

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
| 13-1. OCR 채점에서 마지막 약 구간이 문서 끝까지 이어짐 | [#161](pulls/161.md) test: CLOVA·Claude Haiku 5.5·PaddleOCR 칸별 비교 (#68) | lcm9903 | seol-ditto |
| 13-2. PaddleOCR을 13건 한 번에 돌리면 case11~13 실패 | [#161](pulls/161.md) test: CLOVA·Claude Haiku 5.5·PaddleOCR 칸별 비교 (#68) | lcm9903 | seol-ditto |
| 13-3. 사진 이름 규칙이 스크립트마다 달라 멈추거나 다른 사진을 채점 | [#198](pulls/198.md) test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto |
| 13-4. 모델 비교를 "검증 통과 수"로 하면 규칙의 오탐·놓침이 모델 차이처럼 보임 | [#204](pulls/204.md) test: 복약 가이드 Haiku·Sonnet 비교 | RJ-Park | seol-ditto, lcm9903 |
| 13-5. 문서 안에서 숫자·설명이 앞뒤로 안 맞음 | [#198](pulls/198.md) test: 휴대폰 사진으로 OCR 방향(EXIF)·실제 조건 측정 (#165) | lcm9903 | seol-ditto |
|  | [#164](pulls/164.md) feat: 큰 용량 확인 표시·약봉투 안내 줄 무시 (#163) | lcm9903 | seol-ditto |
|  | [#151](pulls/151.md) feat: 조건 변경 뒤 시간표·복용 기록 재계산 recalculate_schedule() (명세 4장) | MJNSunny | seol-ditto, worud01253-creator, lcm9903 |

## 14. 자주 쓴 재현·확인 방법

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|

## 15. PR 올리기 전 체크리스트

| 문제 | 출처 | 작성 | 의견을 남긴 사람 |
|---|---|---|---|
