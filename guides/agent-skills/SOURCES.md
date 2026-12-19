# SOURCES

<!-- learnstead:nav:start -->
[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)
<!-- learnstead:nav:end -->

최초 확인일은 2026-08-30이며, 핵심 규격과 Claude Code·Codex 문서는 2026-09-02에, 아래 표의 문서 전체는 2026-12-19에 다시 확인했습니다.

## 1차 자료 — 규격·공식 문서

| 자료 | 무엇을 확인했나 | 쓰인 장 |
| --- | --- | --- |
| [Agent Skills 규격](https://agentskills.io/specification) | `SKILL.md` 구조, 필수 2필드와 선택 4필드(`allowed-tools`는 실험적), name·description·compatibility 제약, `skills-ref validate` | 01, 02, 06 |
| [Claude Code 공식 문서 "Extend Claude with skills"](https://code.claude.com/docs/en/skills) (v2.1.353에서 재확인) | 경로와 우선순위, 하위 디렉터리 Skill의 동적 발견, command 통합, 확장 frontmatter, `$ARGUMENTS`, 동적 컨텍스트와 실패 규칙, `context: fork`, `allowed-tools` 수명, `skillOverrides`, 본문 수명과 압축 상한, 목록 예산 1%와 설명 1,536자 상한, `claude plugin validate`로 skill 폴더 검사, 트러블슈팅 | 01, 02, 03, 04, 05, 07, 08 |
| [Claude Code 공식 문서 "Plugins"](https://code.claude.com/docs/en/plugins/overview) | `.claude-plugin/plugin.json`, `--plugin-dir`, `/reload-plugins`, plugin 이름 공간 | 03, 08 |
| [Codex 공식 문서 "Build skills"](https://learn.chatgpt.com/docs/build-skills) | 공식 skill 경로, symlink, `$name`·`/skills`, 0.176.0부터 설명을 뺀 초기 목록과 `omit_skill_descriptions`, 2%·8,000자 예산, `agents/openai.yaml`, `[[skills.config]]`, plugin 배포 | 00, 01, 03, 04, 05, 08 |
| [Gemini CLI 공식 문서 "Agent Skills"](https://geminicli.com/docs/cli/using-agent-skills/) (문서 갱신일 2026-04-30)·[저장소 README](https://github.com/google-gemini/gemini-cli) | 경로와 우선순위, `activate_skill`과 동의 프롬프트, 삽입 내용, `/skills` 명령, `gemini skills install`, GEMINI.md와의 구분, 2026-06-18 이후 제공 대상 | 03, 04, 05 |
| [Antigravity 공식 문서 "Agent skills"](https://antigravity.google/docs/skills/)·["Customization discovery"](https://antigravity.google/docs/customization-discovery/) | 경로와 우선순위, 이름·설명 목록, 20,000토큰 예산, `/name` 호출 | 01, 04 |
| [Cursor(현재 Grok Build) 공식 문서 "Agent Skills"](https://docs.grok.com/build/agents-window/skills) (초판은 Cursor 2.4 기준) | 경로(`.cursor/skills`, `.agents/skills`, 호환 경로), frontmatter(`paths`, `disable-model-invocation`, `icon`, `color`), 호출 방식, `/migrate-to-skills`, 사용자 레벨 skill의 원격 미복사, 데스크톱 앱과 터미널의 경로 차이 | 03, 04, 08 |
| [Cursor(현재 Grok Build) 공식 문서 "Rules"](https://docs.grok.com/build/agents-window/rules) | `.mdc`의 적용 범위와 규칙 방식 | 03 |
| 직접 실행 — Claude Code 2.1.251 `claude -p`, Codex CLI 0.144.1 `codex exec` | 실습 [`labs/skill-workshop`](../../labs/skill-workshop/README.md)의 전 관측. [`VALIDATION.md`](VALIDATION.md) 참조 | 전체 |
| 직접 실행 — Codex CLI 0.179.0 `codex debug prompt-input`, Claude Code 2.1.353 `claude plugin validate` (2026-12-19, 모델 호출 없음) | 기본 목록에 설명이 빠지는 것, 설정으로 되돌리는 것, skill 폴더 검사와 symlink 처리 | 04, 05 |

## 2차 자료

| 자료 | 무엇을 확인했나 | 쓰인 장 |
| --- | --- | --- |
| Codex 시스템 skill `skill-creator`의 본문(설치본에서 열람) | "Codex는 이미 유능하다고 가정하고 결정을 바꾸는 정보만 담아라", 발견은 싸고 정확하게, 점진적 공개 | 02 |
| Cursor가 2026-11-30에 Grok Build로 이름을 바꿨다는 [보도](https://winbuzzer.com/2026/12/01/cursor-becomes-grok-build-with-a-rebuilt-ai-coding-workspace-xcxwbn/)와 [cursor.com](https://cursor.com/changelog)의 안내 배너 | 이름 변경 시점. 날짜는 보도 기준 | 04 |
| 개인 skill 저장소의 `agents/openai.yaml` 실물 | `interface.display_name`·`short_description`·`default_prompt` 형식 | 04 |

## 확인하지 못한 것

- Gemini CLI·Antigravity CLI·Cursor의 실제 실행 결과. 문서만 확인했다.
- Codex CLI 0.176.0 이상에서 이름만 보고 자동 선택하는 비율. 목록이 바뀐 것만 확인하고 호출 실험은 다시 하지 않았다.
- Codex에서 압축 시 읽어 둔 `SKILL.md` 내용의 세부 취급.
- 2026-08-30에 관측한 `~/.codex/skills` 탐색은 현재 공식 문서에 없는 호환 동작이다.
- Codex 이름 충돌 시 호출 대상은 1회 관측에 그친다.
- Gemini CLI custom command(`.toml`)와 skill의 관계는 문서에서 직접 비교하지 않아 이 가이드도 단정하지 않았다.

<!-- learnstead:footer:start -->

---

[← 자료 소개](README.md) · [학습 자료 목록](../../README.md)

<!-- learnstead:footer:end -->
