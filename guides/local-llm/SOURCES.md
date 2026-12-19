# 출처

<!-- learnstead:nav:start -->
[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)
<!-- learnstead:nav:end -->

**내 장비에서 LLM 직접 실행하기**에서 version에 따라 달라질 수 있는 핵심 정보와 그 근거가 되는 1차 자료를 연결합니다.

- 마지막 전체 확인일: 2026-08-10
- 2026-12-19 갱신: 상태 칸에 이 날짜가 적힌 행을 다시 확인하고 본문에 반영했습니다. 날짜가 없는 행은 2026-08-10에 확인한 그대로입니다.
- 2026-12-19 기준 version: Ollama 0.40.24, llama.cpp v1.2.0, vLLM v0.35.0, MLX 0.33.0, mlx-lm 0.32.2. 실행은 Ollama 0.40.5로 했습니다([검증 기록](VALIDATION.md)).
- 2026-09-13 부분 확인: 양자화의 오차·배율 설명, [KV cache의 구조와 적용 범위](https://huggingface.co/docs/transformers/cache_explanation), [llama.cpp 서버의 GPU layer 옵션](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)을 다시 대조했습니다. 모델·장비 목록과 기존 실행 결과를 갱신한 것은 아닙니다.
- `문서 확인`은 아래 공식 문서·model card를 읽었다는 뜻이며, 명령 실행 성공을 뜻하지 않습니다.
- URL의 내용이 바뀔 수 있으므로 중요한 구성 변경 전에는 다시 확인합니다.

## 실행 도구

| 범위 | 확인한 내용 | 1차 자료 | 상태 |
| --- | --- | --- | --- |
| Ollama 첫 실행 | 설치 흐름, `ollama run`, 지원 platform | [Ollama quickstart](https://docs.ollama.com/quickstart) | 문서 확인 · 2026-12-19 |
| Ollama on macOS | macOS 14 이상 요건과 hardware 지원 범위 | [Ollama macOS](https://docs.ollama.com/macos) | 문서 확인 · 2026-12-19 |
| Ollama on Linux | 설치 script, 수동 설치, service 구성 | [Ollama Linux](https://docs.ollama.com/linux) | 문서 확인 · 2026-12-19 |
| 첫 model | `gemma3:4b` tag, file size, 필요한 Ollama version | [Ollama Gemma 3 library](https://ollama.com/library/gemma3) | 문서 확인 · 2026-12-19 |
| Ollama 운영 | keep-alive, 동시 요청, KV cache 양자화, 대화 캐시의 디스크 저장, cloud 기능 끄기 | [Ollama FAQ](https://docs.ollama.com/faq) | 문서 확인 · 2026-12-19 |
| Ollama 기본 context | GPU memory 구간별 기본값과 agent·coding 권장 길이. FAQ는 기본값을 4,096으로만 적어 서로 다름 | [Ollama context length](https://docs.ollama.com/context-length) | 문서 확인 · 2026-12-19 |
| Ollama OpenAI 호환 API | `num_ctx`를 API로 정할 수 없다는 제약, cloud model 호출 | [Ollama OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility) | 문서 확인 · 2026-12-19 |
| Ollama 0.40 변화 | Apple Silicon의 MLX 기본 실행(0.40.0), 기존 model 변환과 백업(0.40.2), 대화 상태의 디스크 저장(0.40.22) | [0.40.0](https://github.com/ollama/ollama/releases/tag/v0.40.0) · [0.40.2](https://github.com/ollama/ollama/releases/tag/v0.40.2) · [0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22) | 문서 확인 · 2026-12-19 |
| Ollama API | chat request와 response field | [Ollama chat API](https://docs.ollama.com/api/chat) | 문서 확인 |
| Ollama의 MLX 경로 | MLX engine 도입 범위와 preview 당시 제약 | [Ollama MLX](https://ollama.com/blog/mlx) | 문서 확인 · 2026-12-19 |
| llama.cpp | 지원 backend와 `llama-server`·`llama-bench` 개요 | [llama.cpp repository](https://github.com/ggml-org/llama.cpp) | 문서 확인 · 2026-12-19 |
| llama.cpp 설치 | Homebrew·winget·conda-forge 설치와 conda-forge의 CUDA build | [llama.cpp install guide](https://github.com/ggml-org/llama.cpp/blob/v1.2.0/docs/install.md) | 문서 확인 · 2026-12-19 |
| llama.cpp server option | v1.2.0의 기본 port 9931, `-ngl`·`-fa`·`--jinja`·`-c`·`--load-mode` 기본값 | [llama-server v1.2.0](https://github.com/ggml-org/llama.cpp/blob/v1.2.0/tools/server/README.md) | 문서 확인 · 2026-12-19 |
| llama.cpp benchmark | `llama-bench`의 `-hf`·`-m`·`-p`·`-n` | [llama-bench v1.2.0](https://github.com/ggml-org/llama.cpp/blob/v1.2.0/tools/llama-bench/README.md) | 문서 확인 · 2026-12-19 |
| llama.cpp build | Metal 기본 build와 CUDA의 `GGML_CUDA=ON` | [llama.cpp build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) | 문서 확인 · 2026-12-19 |
| MLX 설치 요건 | Python 3.11 이상. macOS는 요구 조건에 15.0 이상, 참고 문구에 14.0 이상으로 다르게 적혀 있음 | [MLX install](https://ml-explore.github.io/mlx/build/html/install.html) | 문서 확인 · 2026-12-19 |
| MLX LM | install, generate, convert, LoRA command | [MLX LM repository](https://github.com/ml-explore/mlx-lm) | 문서 확인 · 2026-12-19 |
| MLX LM server | server command, port와 production security 경고 | [MLX LM server](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/SERVER.md) | 문서 확인 · 2026-12-19 |
| LM Studio server | local server, CLI, compatibility endpoint | [LM Studio server](https://lmstudio.ai/docs/developer/core/server) | 문서 확인 · 2026-12-19 |
| LM Studio 화면 없는 실행 | `llmster` 설치와 실행 | [LM Studio headless](https://lmstudio.ai/docs/developer/core/headless) | 문서 확인 · 2026-12-19 |
| LM Studio 기본 port | OpenAI 호환 endpoint 예시의 1234 port | [LM Studio OpenAI compatibility](https://lmstudio.ai/docs/developer/openai-compat) | 문서 확인 · 2026-12-19 |
| LM Studio security | authentication, local network와 MCP server 설정 | [LM Studio server settings](https://lmstudio.ai/docs/developer/core/server/settings) | 문서 확인 · 2026-12-19 |
| TGI 상태 | 유지보수 모드 안내, 대신 권하는 도구, 저장소 보관 상태 | [text-generation-inference repository](https://github.com/huggingface/text-generation-inference) | 문서 확인 · 2026-12-19 |
| Hugging Face CLI | `hf download` 사용법 | [Hugging Face CLI guide](https://huggingface.co/docs/huggingface_hub/guides/cli) | 문서 확인 · 2026-12-19 |

## vLLM과 NVIDIA

| 범위 | 확인한 내용 | 1차 자료 | 상태 |
| --- | --- | --- | --- |
| OpenAI-style server | server 실행과 지원 endpoint 범위 | [vLLM OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/) | 문서 확인 |
| vLLM 설치 | Linux·Python 3.11~3.14 요건, `uv` 설치 명령 | [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/) | 문서 확인 · 2026-12-19 |
| vLLM VRAM 사용 | 기동 뒤 남은 VRAM으로 KV cache를 정하는 방식이 기본이 된 version과 `--gpu-memory-utilization` 생략 권장 | [vLLM v0.34.0 release](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) | 문서 확인 · 2026-12-19 |
| vLLM option 변경 | `swap_space` 제거 | [vLLM v0.18.0 release](https://github.com/vllm-project/vllm/releases/tag/v0.18.0) | 문서 확인 · 2026-12-19 |
| vLLM option 기본값 | prefix caching·chunked prefill 기본값, `--kv-offloading-size` | [vLLM v0.35.0 config source](https://github.com/vllm-project/vllm/tree/v0.35.0/vllm/config) | 문서 확인 · 2026-12-19 |
| vLLM container | image 이름, 실행 예, compile cache 보존 | [vLLM Docker](https://docs.vllm.ai/en/latest/deployment/docker/) | 문서 확인 · 2026-12-19 |
| 병렬화 | TP·PP 선택, NVLink가 없을 때의 권장, 기동 로그 예 | [vLLM parallelism and scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/) | 문서 확인 · 2026-12-19 |
| KV cache 양자화 | 지원 dtype, calibration 권장과 quality 주의 | [vLLM quantized KV cache](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/) | 문서 확인 · 2026-12-19 |
| metric | `vllm:kv_cache_usage_perc` 등 현재 metric 이름 | [vLLM metrics](https://docs.vllm.ai/en/latest/design/metrics/) | 문서 확인 · 2026-12-19 |
| WSL2 CUDA | Windows driver와 WSL 안 toolkit·driver의 경계 | [NVIDIA CUDA on WSL](https://docs.nvidia.com/cuda/wsl-user-guide/index.html) | 문서 확인 · 2026-12-19 |
| multi-GPU 진단 | NCCL debug 환경변수와 production에 남기지 말아야 할 설정 | [NVIDIA NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html) | 문서 확인 |

## model·양자화·hardware

| 범위 | 확인한 내용 | 1차 자료 | 상태 |
| --- | --- | --- | --- |
| 양자화 개념 | Transformers가 지원하는 양자화 방법과 hardware별 차이 | [Hugging Face quantization](https://huggingface.co/docs/transformers/main_classes/quantization) | 문서 확인 |
| 양자화 판단 | weight·activation 양자화와 calibration의 개념 | [Hugging Face quantization concept guide](https://huggingface.co/docs/transformers/quantization/concept_guide) | 문서 확인 |
| Gemma | Gemma 4의 크기별·정밀도별 memory 예상치 | [Google Gemma documentation](https://ai.google.dev/gemma/docs/core) | 문서 확인 · 2026-12-19 |
| Gemma 4 | 유효 parameter와 전체 parameter, context, limitation | [Gemma 4 model card](https://ai.google.dev/gemma/docs/core/model_card_4) | 문서 확인 · 2026-12-19 |
| Gemma 4 tag | tag별 file size와 형식 | [Ollama Gemma 4 library](https://ollama.com/library/gemma4) | 문서 확인 · 2026-12-19 |
| Qwen3.8 snapshot | `Qwen/Qwen3.8-27B`의 layer 구성·license, Ollama tag 크기 | [model card](https://huggingface.co/Qwen/Qwen3.8-27B) · [Ollama library](https://ollama.com/library/qwen3.8) | 문서 확인 · 2026-12-19 |
| Qwen4 snapshot | `Qwen/Qwen4-35B-A3B`의 parameter 구성·license, Ollama tag 크기 | [model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Ollama library](https://ollama.com/library/qwen4) | 문서 확인 · 2026-12-19 |
| gpt-oss snapshot | MXFP4 배포 형식, 16GB memory 안내, Apache 2.0, Ollama tag 크기 | [model card](https://huggingface.co/openai/gpt-oss-20b) · [Ollama library](https://ollama.com/library/gpt-oss) | 문서 확인 · 2026-12-19 |
| Apple memory·bandwidth 예 | 현재 Mac Studio configuration별 공식 사양 | [Apple Mac Studio 사양](https://www.apple.com/mac-studio/specs/) | 문서 확인 · 2026-12-19 |
| AMD memory·bandwidth 예 | Ryzen AI Max+ 395의 memory 종류·폭·상한. bandwidth는 이 값으로 계산 | [AMD Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) | 문서 확인 · 2026-12-19 |
| AMD 후속 제품 | Ryzen AI Max PRO 400 계열의 최대 192GB memory 발표 | [AMD Ryzen AI Halo 발표](https://www.amd.com/en/blogs/2026/amd-powers-next-generation-agent-computers-with-new-ryzen-ai-hal.html) | 문서 확인 · 2026-12-19 |
| NVIDIA VRAM·bandwidth 예 | RTX PRO 6000의 공식 memory 사양 | [NVIDIA RTX PRO 6000](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/) | 문서 확인 · 2026-12-19 |

## Source ledger(출처 확인 기록)를 갱신하는 규칙

1. 본문의 version·model·hardware claim을 바꾸면 같은 commit에서 이 표를 갱신합니다.
2. blog·community benchmark는 탐색에만 쓰고, 확정 claim은 official documentation·model card로 다시 확인합니다.
3. 직접 실행한 결과는 이 문서가 아니라 [VALIDATION.md](VALIDATION.md)에 환경·command·result를 남깁니다.
4. source가 서로 충돌하면 하나를 임의로 택하지 않고 본문 claim을 좁히거나 `자료 확인`으로 낮춥니다.

<!-- learnstead:footer:start -->

---

[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)

<!-- learnstead:footer:end -->
