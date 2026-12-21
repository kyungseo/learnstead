# 검증 기록

<!-- learnstead:nav:start -->
[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)
<!-- learnstead:nav:end -->

[가이드 목차](README.md)

## 문서 확인 · 2026-09-13

[SOURCES.md](SOURCES.md)에 기록한 공식 문서를 열어 본문에서 사용한 주장과 범위를 대조했습니다. 확인 대상은 DB 선택 기준, 제약조건·트랜잭션, Supabase 키·RLS·migration·백업, 문서 DB 모델과 Firestore 권한·과금, SQL injection 예방, 인덱스·페이지 처리입니다.

제품 문서 확인은 제품의 설치·실행 검증을 뜻하지 않습니다. PostgreSQL `current` 문서는 확인 당시 18 문서를 가리켰으며, 실제 로컬 실행 버전은 아래의 실행 자료에 별도로 기록합니다.

## 문서 재확인 · 2026-12-21

[SOURCES.md](SOURCES.md)의 링크를 모두 다시 열었습니다. 달라진 것은 세 가지입니다. PostgreSQL `current` 문서가 19를 가리키며, 본문에서 쓴 제약조건·트랜잭션·인덱스·LIMIT 설명은 같았습니다. Vercel 안내가 함수 runtime 문서로 옮겨져 01의 설명과 주소를 바꿨습니다. Supabase가 기존 `anon`·`service_role` 키의 2027년 초 지원 중단을 안내해 06에 반영했습니다.

## 문서 재확인 · 2026-12-22

Supabase API 키 문서를 다시 확인했습니다. 새 `publishable`·`secret` 키는 로그인 토큰이 아니어서 `apikey` 헤더로 보내야 한다는 안내를 06에 덧붙였습니다.

## 예시의 성격

- 본문의 SQL·JSON은 구조를 읽는 설명 예입니다. 운영 DB에 적용하는 완성 migration이 아닙니다.
- 모임·사용자·신청 사례와 실패 상황은 가상 교육용 설계입니다. 실제 AI 도구의 실패율이나 실제 사용자 사고를 관측한 기록이 아닙니다.
- 데이터 관리 카드는 독자 작성 양식이며 검증 결과를 미리 채우지 않았습니다.
- 실제 서비스에 적용하려면 클라우드 운영 조건, 사용하는 DBMS의 동작, 보안 적합성, 성능·비용을 별도로 확인해야 합니다.

## 실행 근거

실행 가능한 기준 앱과 고정 입력 실습은 별도 자료에 포함합니다. 사용한 OS·도구 버전·명령·정상 및 실패 결과·복구 범위는 각 자료의 기록이 기준입니다.

- [신청 앱 튜토리얼 검증 기록](../../tutorials/study-signup-db/VALIDATION.md)
- [DB 안전 실습 검증 기록](../../labs/database-safety/VALIDATION.md)

2026-12-21에는 SQLite 실습만 macOS 27.3·Python 3.14.7·SQLite 3.54.0에서 다시 실행해 같은 결과를 확인했습니다. Supabase·PostgreSQL 경로(`npm run verify`)는 Docker와 Node.js 24가 필요해 이번에는 다시 실행하지 않았으며, 2026-09-13 기록이 기준입니다.

2026-12-22에는 튜토리얼과 실습을 Supabase CLI 3.7.0과 새 API 키로 바꾸고, Supabase·PostgreSQL 경로를 macOS 27.3·Node.js 24.24.0에서 다시 실행해 14개 판정과 브라우저 판정 11개를 통과했습니다.

## 미검증 범위

이 가이드의 비교 대상으로 소개한 MySQL·MongoDB·Cloud Firestore의 전체 설치·운영 경로, 클라우드 Supabase 프로젝트의 운영, 실제 결제·실제 개인정보 처리, 대규모 부하와 장애 복구는 직접 실행해 확인하지 않았습니다. 튜토리얼과 실습은 macOS에서 확인했으며, Windows에서는 실행하지 않았습니다.

## 대표 일러스트 확인 · 2026-09-13

대표 일러스트를 기존 바이브 코딩 시리즈의 손그림과 Git 가이드 표지의 옅은 아이보리 종이 배경에 맞췄습니다. 세 표지의 한국어 제목, 약 16:9 비율, 기존 표지 옆의 3열 카드 판독성, 시작 페이지 이미지 표시와 대체 텍스트를 확인했습니다. 본문 기술 도식과 앱 실행 검증 범위는 바꾸지 않았습니다.

---

함께 보기: [출처](SOURCES.md)

<!-- learnstead:footer:start -->

---

[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)

<!-- learnstead:footer:end -->
