# 검증 기록

<!-- learnstead:nav:start -->
[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)
<!-- learnstead:nav:end -->

이 문서는 **내 장비에서 LLM 직접 실행하기**의 명령을 어디까지 실제로 확인했는지 기록합니다. 공식 문서를 확인한
것과 명령을 직접 실행한 것은 구분합니다.

## 현재 요약

| 경로 | 상태 | 확인 범위 |
| --- | --- | --- |
| 문서 구조와 내부 링크 | 통과 | 2026-12-19 `python3 tools/validate.py --public` |
| Apple Silicon + Ollama | 실행 검증 · 2026-12-19 | 모델 내려받기·한국어 생성·GPU 적재·컨텍스트 고정·OpenAI 호환 API 확인. 설치는 2026-08-11에 확인 |
| Apple Silicon + llama.cpp | 미검증 | 명령과 옵션을 공식 문서에서만 확인 |
| Apple Silicon + MLX LM | 미검증 | 명령과 서버 주의사항을 공식 저장소에서만 확인 |
| NVIDIA 단일 GPU | 미검증 | WSL, CUDA, llama.cpp, vLLM 공식 문서 대조 |
| multi-GPU vLLM | 미검증 | 병렬 처리·지표·KV cache 공식 문서 대조 |

## 기준 장비

공개 가능한 최소 정보만 기록합니다.

| 항목 | 2026-08-11 | 2026-12-19 |
| --- | --- | --- |
| 하드웨어 | Apple M4 Pro, 통합 메모리 24GB | 같은 장비 |
| OS | macOS 26.6.1 | macOS 27.3 |
| 실행 도구 | Homebrew, Python 3, Ollama 0.32.7 | Ollama 0.40.5 |
| 실행 모델 | `gemma3:4b` (`a2af6cc3eb7f`, 3.3GB) | `gemma3:4b` (`68ceab7e468a`, 3.4GB), `gemma4:e2b` (`45d11505b91d`, 7.5GB) |
| 설치하지 않은 도구 | `llama-cli`, `llama-server`, `mlx_lm` | 동일 |

일련번호, 하드웨어 UUID, 장치 식별자와 개인 디렉터리는 기록하지 않습니다.

## Apple Silicon + Ollama 실행 결과 (2026-12-19)

이미 설치된 Ollama 0.40.5로 첫 실행 경로를 다시 확인했습니다. 기존 모델과 섞이지 않도록 모델 폴더와 포트를 따로
지정하고 cloud 기능을 끈 서버에서 실행했습니다. 확인 당시 최신 안정판은 0.40.24였으며, 이 버전은 실행하지 않았습니다.

```bash
ollama pull gemma3:4b
ollama run gemma3:4b --verbose "로컬 LLM을 한 문장으로 설명해 줘."
ollama pull gemma4:e2b
ollama run gemma4:e2b --think=false --verbose "로컬 LLM을 한 문장으로 설명해 줘."
ollama show <model>
ollama ps
```

| 확인 항목 | `gemma3:4b` | `gemma4:e2b` |
| --- | --- | --- |
| 형식 | Q4_K_M | nvfp4 |
| `ollama ps`의 적재 크기·배치 | 2.3GB, `100% GPU` | 7.4GB, `100% GPU` |
| `ollama ps`의 엔진 | `llamacpp` | `mlx` |
| 실행 중 컨텍스트 / 모델 상한 | 4,096 / 131,072 | 4,096 / 131,072 |
| 한국어 생성 | 통과 | 통과 |
| `/v1/chat/completions` | `1 + 1 = 2`를 포함한 답변 반환 | `2` 반환 |
| 처음 실행의 전체 시간(적재 포함) | 약 4.0초 | 약 6.3초 |
| 같은 질문을 다시 했을 때의 생성 속도 | 44토큰, 약 78 tokens/s | 44토큰, 약 119 tokens/s |

`gemma3:4b`에 `PARAMETER num_ctx 8192`를 적은 Modelfile로 파생 모델을 만들어 실행하자 `ollama ps`의 컨텍스트가
8,192, 적재 크기가 2.5GB로 바뀌었습니다.

속도는 짧은 질문을 한 번씩 실행한 관찰값입니다. 두 모델은 크기와 형식이 다르고 반복 측정도 하지 않았으므로 엔진이나
모델의 우열을 뜻하지 않습니다. 대화형 화면에서 `/set parameter`로 컨텍스트를 바꾸는 방법, 0.40.22부터 들어간 대화
상태의 디스크 저장, 예전 모델의 자동 변환은 공식 문서로만 확인했습니다.

## Apple Silicon + Ollama 실행 결과 (2026-08-11)

2026-08-11, Homebrew로 Ollama 0.32.7을 설치하고 서버를 현재 터미널의 프로세스로 실행했습니다. 로그인 시 자동 시작되는
서비스는 등록하지 않았습니다. 이어서 다음 명령과 OpenAI 호환 API를 확인했습니다.

```bash
ollama --version
ollama run gemma3:4b
ollama show gemma3:4b
ollama ps
```

### 관찰 결과

| 확인 항목 | 결과 |
| --- | --- |
| 모델 내려받기와 적재 | 통과. `gemma3:4b`, ID `a2af6cc3eb7f`, 파일 크기 3.3GB |
| 모델 정보 | Gemma 3, 4.3B 파라미터, Q4_K_M, 최대 컨텍스트 131,072로 표시 |
| 한국어 생성 | 통과. 짧은 한국어 질문에 응답을 끝까지 생성 |
| GPU 적재 | `ollama ps`에서 `100% GPU`, 실행 중 컨텍스트 4,096, 적재 크기 3.7GB로 표시 |
| OpenAI 호환 API | `/v1/chat/completions`가 HTTP 응답과 정답 `2`를 반환 |

`ollama show`의 컨텍스트 131,072는 모델이 선언한 상한이고, `ollama ps`의 4,096는 이 실행에 적용된 값입니다.
두 수치를 같은 의미로 읽지 않아야 합니다. 또한 모델 파일의 사용 조건은 이 저장소의 Apache-2.0과 별개인
**Gemma Terms of Use**입니다.

### 1회성 속도 관찰

모델이 이미 적재된 상태에서 짧은 한국어 프롬프트를 `--verbose`로 한 번 실행했습니다.

| 지표 | 관찰값 |
| --- | --- |
| 입력 처리 | 26토큰, 약 209.47 tokens/s |
| 생성 | 36토큰, 약 63.09 tokens/s |
| 전체 소요 시간 | 약 0.94초 |

이 값은 짧은 프롬프트 한 건의 **환경 확인용 관찰값**입니다. 반복 측정, 워밍업 통제, 고정 시드와 긴 컨텍스트를
갖춘 벤치마크가 아니므로, 이 값만으로 다른 장비나 모델과 성능을 비교하기는 어렵습니다.

## 실행하지 않은 경로를 읽는 법

NVIDIA와 multi-GPU 절차에는 `성공 판정`을 함께 적었지만, 이 작성 환경에서 성공했다는 뜻은 아닙니다. 독자는
자기 환경에서 다음 정보를 기록해야 재현 가능한 issue를 만들 수 있습니다.

- OS·kernel 또는 WSL version
- GPU 이름·개수·VRAM과 driver version
- 런타임 버전과 정확한 모델 저장소·revision·quantization
- 실행 명령과 전체 오류 중 비밀값을 제거한 부분
- 컨텍스트 길이, 최대 메모리, TTFT·TPS 또는 처리량

API 토큰, 내부 hostname·IP, 개인 경로와 모델 접근 토큰은 공개 이슈에 넣지 않습니다.

## Markdown 렌더 검증 (2026-08-25)

가이드의 Markdown 문서 16개를 GFM 호환 parser인 Marked 17.0.5로 렌더했습니다.

| 확인 항목 | 결과 |
| --- | --- |
| source의 강조 구문과 렌더된 `<strong>` 수 비교 | 16/16 문서 일치 |
| inline code와 fenced code block 밖의 literal `**` | 0건 |
| 수정한 강조 구문 | 7개 문서 16곳 |

코드의 거듭제곱처럼 `**` 자체가 실행 문법인 경우는 Markdown 강조 검사에서 제외했습니다.

## Markdown 렌더 검증 (2026-12-19)

갱신한 Markdown 문서 16개를 Marked 17.0.5로 렌더했습니다. source의 강조 구문과 렌더된 `<strong>` 수가 16개 문서 모두
일치했고, 코드 밖에 남은 literal `**`는 0건이었습니다. 문구를 바꾼 그림 2개는 브라우저로 렌더해 글자가 상자를 벗어나지
않는지 확인했습니다.

## 정적 검증

저장소 루트에서 다음 명령으로 필수 파일, 내부 링크, 공개 금지 식별자, 후행 공백과 SVG XML을
확인합니다.

```bash
python3 tools/validate.py
```

공개 직전에는 초안 상태 표기까지 검사합니다.

```bash
python3 tools/validate.py --public
```

2026-08-11 공개 전 `python3 tools/validate.py`와 `python3 tools/validate.py --public`을 실행해 통과했습니다.
2026-12-19 갱신본도 `python3 tools/validate.py --public`과 `python3 tools/structure.py check`를 통과했습니다.
문서 검사를 통과했더라도 런타임 명령이 실제로 동작하는지는 직접 실행해 확인해야 합니다.

<!-- learnstead:footer:start -->

---

[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)

<!-- learnstead:footer:end -->
