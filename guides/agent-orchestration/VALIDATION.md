# 검증 기록

<!-- learnstead:nav:start -->
[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)
<!-- learnstead:nav:end -->

이 문서는 **여러 AI를 엮어 일하게 하기 — Agent와 오케스트레이션**(가이드)의 주장을 어디까지 실제로 확인했는지 기록합니다. 실습의 실행 기록은
실습 자료의 `VALIDATION.md`에 따로 있습니다.

## 현재 요약

| 경로 | 상태 | 확인 범위 |
| --- | --- | --- |
| 문서 구조와 내부 링크 | 통과 | 2026-08-30 링크·이미지 경로 전수 검사 (가이드·실습 분리 후) |
| README 10분 경로 (`patterns.py all`) | 실행 검증 | 2026-08-30 — 실습 VALIDATION "다섯 방식 비교"와 같은 실행 |
| 01·02·03·04·05의 "작성 환경 결과" 수치 | 실행 검증 | 2026-08-30 실습 실행에서 인용. 초판(2026-08-23) 수치는 라우터·워커 결과가 달라 전부 갱신 |
| 02 §5 프레임워크 현황 | 자료 확인 | 2026-08-30 AutoGen → Agent Framework, Swarm → Agents SDK. 2026-12-19 AutoGen 저장소의 보관 처리 확인 (SOURCES) |
| 01 §1 컨텍스트 초과 시 동작 | 문서 확인 | runtime에 따라 잘림 또는 오류 — 직접 재현하지 않음 |
| 다른 모델·규모에서의 실행 | 미검증 | `gemma3:4b`, 문서 3편에서만 |
| SVG 다이어그램 | 통과 | 2026-08-23 소스 lint 0 error, Chromium 2× 렌더, 시각 QA. 2026-08-30 파일명만 변경(04·05), 내용 동일 |

## 2026-09-07 보강 검증

- 가이드·실습의 단정적 설명을 보정하고 전달 입력의 경계와 전체 토큰 비용을 분리했습니다. `workers`는 코드가 작업을 고정하는 fan-out/fan-in임을 명시했습니다.
- 기존 모델 실행값은 2026-08-30·2026-09-06 기록을 유지합니다. 이번에는 모델 실험을 다시 실행하지 않았으며, 그림의 과거 수치를 본문의 해당 과제에 맞췄습니다.
- `labs/`에서 `python3 -m unittest discover -p 'test_*.py' -v`: 14개 통과. 동시 집계, 진행 중 호출의 예산 초과와 후속 호출 차단, 사용량 누락, 배치 입력·종료 코드, 라우터·평가 JSON, 반복 중단, 패턴별 초기화를 검사했습니다. 고정 응답을 사용하며 실제 모델 품질·SDK/서버 호환성의 검증은 아닙니다.
- Python 3.10 문법 호환 검사·bytecode 컴파일 통과. Markdown 22개 GFM 렌더 후 코드 밖 리터럴 `**` 0건, SVG 7종 lint 0 error·0 warning 및 Chrome 2× 렌더·시각 확인, `git diff --check` 통과.
- 두 팩을 공개 저장소 레이아웃에 임시 배치한 validator 결과: 기존 hero 이미지 4건 누락으로 전체 FAIL. 그 외 링크·형식 문제는 보고되지 않았습니다. 공개 발행 완료를 의미하지 않습니다.
- 토큰 예산은 응답 후 보고된 사용량을 기준으로 다음 호출을 막습니다. 이미 진행 중인 호출은 초과할 수 있고, 단일 프로세스 밖의 요청은 집계하지 않습니다. 사용량 누락 시 예산 활성화 상태에서는 중단합니다.

## 2026-12-19 다시 실행

- 실습의 모든 명령을 Ollama 0.40.5에서 두 번씩 다시 실행했습니다. 환경과 전체 결과는 실습 [`VALIDATION.md`](../../labs/when-splitting-fails/VALIDATION.md)에 있습니다.
- 본문의 표와 수치는 2026-08-30 기록을 유지했습니다. 패턴별 토큰 증감의 방향과 판단은 바뀌지 않았습니다.

## 기준 장비

| 항목 | 값 |
| --- | --- |
| 확인일 | 2026-08-30 |
| 하드웨어 | Apple M4 Pro, 통합 메모리 24GB |
| OS | macOS 26.6.2 |
| 설치 확인 | Python 3.14.7(venv), `openai` 3.6.0, Ollama 0.33.0 |
| 실행 모델 | `gemma3:4b` (`a2af6cc3eb7f`, Q4_K_M), 적용 context 4,096 |

## 실행하지 않은 경로를 읽는 법

가이드 본문의 코드 조각(01 §4, 04 §3의 상한 예시)은 설명용이며 실행하지 않았습니다. 실행 가능한 형태는 실습의 `patterns.py`입니다.

## SVG 다이어그램 검증 (2026-08-23)

| 항목 | 결과 |
| --- | --- |
| 소스 lint | 5/5 파일 0 error 0 warning |
| 렌더 | Google Chrome 151.0.7922.170 (headless) · 2× PNG · viewBox의 정확히 2배 크기 확인 |
| 시각 QA | fit-to-page와 확대 두 단계로 전건 확인 |
| 본문·alt·title/desc 대조 | 각 SVG의 `<title>`·`<desc>`와 Markdown 대체 텍스트가 같은 범위의 주장을 하도록 작성 |

## 정적 검증

- 내부 링크·이미지 경로: Markdown 링크 대상을 파일 존재 여부로 전수 검사
- SVG: XML parsing + 전용 lint
- 한국어 강조 표기: 닫는 `**` 직후에 조사가 붙지 않도록 검사하고 CommonMark parser로 render 확인

## 2026-09-07 Hero 추가 후 최종 검사

- 내장 imagegen으로 hero를 생성하고 한글 제목·구도를 확인한 뒤 WebP로 저장했습니다(1672×941, cwebp 품질 90).
- 기존 hero 누락 4건을 해소했습니다. 두 팩 공개 레이아웃 배치 후 `python3 tools/validate.py --public` 최종 결과: PASS. 앞의 누락·FAIL 기록은 이미지 추가 전 검사입니다.

## 2026-09-07 개요 SVG 검증

- 첫 화면의 다섯 방식 텍스트 도식을 `diagrams/00-five-ways.svg`로 교체했습니다.
- SVG lint 0 error·0 warning, 880×1084 원본의 2배 PNG(1760×2168) 렌더링 및 시각 확인을 통과했습니다. 라우터 선택·워커 취합·평가 재작성 경로와 본문 의미를 대조했습니다.
- 렌더러: Google Chrome 152.0.7977.76. 로컬 `svg-infographic` 스킬의 `node scripts/render.mjs diagrams/00-five-ways.svg`로 검증했습니다.
- 공개 레이아웃 `python3 tools/validate.py --public` PASS. 실습 실행 코드는 변경하지 않았습니다.

## 2026-09-07 — 문장·용어 보완 확인

- 두 가이드와 두 실습의 독자용 본문 28개를 검토·수정했습니다. 명령·코드 예제·실제 출력 블록과 표의 숫자는 보존했습니다. Mermaid의 표시 문구와 독자용 기록 양식은 설명에 맞춰 수정했습니다.
- GFM 렌더 후 코드 밖에 남은 리터럴 `**` 0건. 공개 레이아웃의 링크·구조 검사(`python3 tools/validate.py --public`)와 `git diff --check` 통과. 원본과 공개용 작업본은 상대 링크 매핑을 제외하고 일치합니다.
- 변경된 SVG 5개는 소스 검사 0 error·0 warning, Chrome 152.0.7977.76의 2× 렌더와 시각 확인을 통과했습니다. 렌더러: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`.
- 문서와 도식 설명을 보완한 검증입니다. 모델 실험을 다시 실행하지 않았으며, 실제 초심자를 대상으로 이해도를 측정한 결과는 아닙니다.

<!-- learnstead:footer:start -->

---

[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)

<!-- learnstead:footer:end -->
