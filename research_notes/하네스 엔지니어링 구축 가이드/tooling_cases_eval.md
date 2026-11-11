# 하네스 엔지니어링 실전: 툴링 · 사례 · 평가 (조사일 2026-11-11)

> 표기: [1차] = 공식 문서·당사자 블로그에서 직접 확인 / [2차] = 요약 매체에서만 확인, 원문 대조 못함 / [미검증] = 출처끼리 다르거나 원문 접근 실패.
> openai.com 원문(harness-engineering)은 HTTP 403으로 열지 못했다. 그래서 OpenAI 수치는 모두 2차 출처에서 가져왔다.

## (a) Claude Code 하네스 구성요소 (+ Codex/Cursor 비교)

### Takeaway
공식 문서의 핵심 원칙은 지시를 두 종류로 나누는 것이다.
- **비결정적**: CLAUDE.md·skill·prompt. 모델이 읽고 따를지 판단한다.
- **결정적**: hook·deny rule·managed setting. 하네스가 매번 강제한다.

권고 사항은 세 가지다.
- CLAUDE.md는 200줄 미만으로 짧게 유지한다.
- 예외가 허용되지 않는 규칙은 hook이나 permission으로 옮긴다.
- "완료" 판정은 테스트·Stop hook 같은 검증 장치에 맡긴다.

### Cited Findings
**결정적 vs 비결정적 지시**
- 비결정적 지시는 prompt, CLAUDE.md, skill이다. 결정적 지시는 hook, deny rule, managed setting이다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- "If you keep adding emphasis to a `CLAUDE.md` line and Claude still misses it, that's a sign the line belongs in a hook. The reverse holds too: if you have hooks for things that are only preferences, delete them" — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- "If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply." 예시로 든 규칙(Never read .env / Always run the formatter / Don't touch migrations)은 hook이나 deny로 옮기라고 한다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- 강제 장치는 적게 유지한다: "If you ever find yourself at forty of them, most are probably preferences" — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- IMPORTANT/ALL CAPS를 남발하면 "mostly makes Claude over-apply the rule". "What you can stop doing" 표에 들어 있다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)

**CLAUDE.md 계층**
- 스코프는 4종이다 — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
  - Managed policy: macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`, Linux `/etc/claude-code/CLAUDE.md`
  - User: `~/.claude/CLAUDE.md`
  - Project: `./CLAUDE.md` 또는 `./.claude/CLAUDE.md`
  - Local: `./CLAUDE.local.md` (gitignore 대상)
- 로딩 순서 — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
  - cwd와 상위 디렉토리의 파일은 시작할 때 로드된다.
  - 하위 디렉토리의 파일은 그 디렉토리 파일을 읽거나 편집할 때 로드된다.
  - 발견된 파일은 서로 override하지 않고 concat된다(루트에서 cwd 순).
- `@path` 임포트를 지원하며 재귀는 최대 4 hop이다 — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
- 크기: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence." 일부 경로에만 해당하는 지시는 `.claude/rules/*.md`에 `paths:` frontmatter를 붙여 분리한다 — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
- 지시끼리 모순되면 "Claude may pick one arbitrarily". 그래서 주기적으로 검토하라고 한다 — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
- Auto memory — [Memory docs [1차]](https://code.claude.com/docs/en/memory)
  - Claude가 직접 쓰는 메모이며, 매 세션 앞부분 200줄 또는 25KB까지 로드된다.
  - CLAUDE.md와 auto memory 모두 "context, not enforced configuration"이다. 실제로 막으려면 PreToolUse hook을 쓴다.
  - Claude Code는 AGENTS.md도 읽을 수 있다.
- CLAUDE.md 작성 요령 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
  - `/init`으로 초안을 만든 뒤에는 "the work is mostly removing lines".
  - 권장 구성은 Commands / Conventions / Gotchas다.
  - 가장 유용한 한 줄은 검증 명령이다.
  - 개인 선호는 CLAUDE.local.md에 둔다.

**Hooks** — [Hooks guide [1차]](https://code.claude.com/docs/en/hooks-guide)
- 정의: "deterministic control: certain actions always happen rather than relying on the LLM to choose to run them"
- 주요 이벤트:
  - 세션·입력: SessionStart, UserPromptSubmit, SessionEnd
  - 도구 호출: PreToolUse(차단 가능), PermissionRequest, PostToolUse, PostToolUseFailure, PostToolBatch
  - 종료·서브에이전트·작업: Stop, StopFailure, SubagentStart/Stop, TaskCreated/Completed
  - 기타: Notification, InstructionsLoaded, ConfigChange, FileChanged, WorktreeCreate/Remove, PreCompact/PostCompact 등
- hook 타입: command(기본), http, mcp_tool, prompt(한 번의 LLM 판정), agent(여러 턴 + 도구 사용, experimental)
  - prompt와 agent hook은 다른 모델이 판단하므로 결정적이지 않다.
  - 실제로 강제하려면 command/http hook에 `onFailure: "block"`을 쓴다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- 입력은 stdin JSON(session_id, cwd, hook_event_name, tool_name, tool_input)이다. exit 2는 차단이고, stderr 내용이 사유로 Claude에게 전달된다.
- 예① 자동 포맷: PostToolUse에 matcher `Edit|Write`를 걸고 `jq -r '.tool_input.file_path' | xargs npx prettier --write`를 실행한다.
- 예② 보호 파일: PreToolUse에서 protect-files.sh가 `.env`, `package-lock.json`, `.git/` 패턴과 맞으면 exit 2로 막는다.
- 예③ 위험 명령: PreToolUse의 Bash matcher에 두 hook을 건다.
  - 하나는 로깅(`jq -r .tool_input.command >> ~/.claude/bash.log`)이다.
  - 다른 하나는 block-rm-rf.sh로, 해당 명령이면 exit 2를 낸다.
  - 여러 hook은 병렬로 실행되고, 결과는 가장 제한적인 결정(deny > defer > ask > allow)을 따른다.
- 예④ Stop hook: 턴 종료 시 tsc 같은 검사를 돌리고, exit 2면 Claude가 작업을 계속한다. 연속 8회 차단되면 해제된다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- `.claude/settings.json`을 커밋하면 팀 전체에 적용된다. deny는 바로 적용되고, allow는 trust dialog를 수락한 뒤 적용된다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)

**Permissions / auto mode / skills / subagents / headless** — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
- Auto mode
  - 새 세션은 기본으로 auto mode에서 시작하고, classifier가 위험한 행동을 검토한다.
  - 다만 "a classifier model judging each action rather than a hard rule"이다. 그래서 "never" 규칙은 deny rule이나 sandbox에 둔다.
  - deny·ask 규칙과 PreToolUse hook은 classifier보다 먼저 적용된다.
- Skill
  - 팀 절차는 skill로 만든다.
  - 매 세션에는 이름과 설명만 보이고, 본문은 필요할 때만 로드된다.
  - 부작용이 있는 워크플로는 `disable-model-invocation: true`로 사용자만 실행하게 한다.
- Subagent
  - `.claude/agents/`에서 `tools: Read, Grep, Glob`만 주면 편집할 수 없는 리뷰어가 된다. 이 제한은 하네스가 강제한다.
  - 단순한 일은 `model: haiku`로 돌린다.
  - `/code-review`는 대화를 보지 않은 새 subagent가 diff를 검토한다: "It isn't swayed by the reasoning that produced the code"
- Headless: `claude -p`로 CI, git hook, 셸 루프에서 실행한다. `--bare`는 hooks·skills·plugins·MCP·CLAUDE.md를 건너뛰어 어디서나 같은 결과를 낸다.
- Plugin은 확장 기능을 묶어 "share across projects"하는 수단이다 — [Hooks guide [1차]](https://code.claude.com/docs/en/hooks-guide)

**OpenAI Codex 비교**
- AGENTS.md — [Codex AGENTS.md docs [1차]](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
  - 먼저 전역 `~/.codex`를 본다(AGENTS.override.md가 우선).
  - 그다음 git root에서 cwd까지 디렉토리마다 최대 1개 파일을 읽는다(override > AGENTS.md > fallback 파일명).
  - 루트에서 하위 순으로 concat되며, cwd에 가까운 파일이 우선한다.
  - `project_doc_max_bytes` 기본값은 32 KiB다.
- Sandbox × Approval 두 축 — [Codex sandboxing [1차, 검색 스니펫]](https://developers.openai.com/codex/concepts/sandboxing)
  - 저위험 로컬 프리셋: `--sandbox workspace-write --ask-for-approval on-request`
  - 전체 권한: `danger-full-access` + `never`
- 2차 출처가 전하는 세부 사항 — [inventivehq [2차]](https://inventivehq.com/blog/ai-coding-cli-sandbox-approval-modes-compared); [danielvaughan [2차]](https://codex.danielvaughan.com/2026/04/08/codex-cli-security-model-approval-sandbox-two-axis/)
  - read-only 모드가 있다.
  - workspace-write에서는 네트워크가 기본으로 꺼져 있다.
  - `.git/`·`.codex/`는 보호된다.
  - `--yolo`는 sandbox와 approval을 모두 해제한다.
  - 관리자는 requirements 파일로 쓸 수 있는 모드를 제한할 수 있다.

### Inferences
- 두 제품 모두 "계층형 지시 파일(concat) + 결정적 권한/샌드박스" 구조로 모이고 있다.
  - Claude Code는 lifecycle hook으로 검증과 차단을 하네스에 넣는 수단이 더 많다.
  - Codex는 sandbox×approval 2축을 1급 개념으로 둔다.
- 데이터 작업에 대응시키면 이렇다 (추정).
  - "dbt build PASS 전 종료 금지": Stop hook
  - "운영 DB 쓰기·`--full-refresh` 금지": PreToolUse deny
  - 컨벤션: CLAUDE.md
  - 백필 절차: skill

### Gaps
- Cursor rules(.cursor/rules/*.mdc)는 1차 문서를 확인하지 못했다.
- Output styles, Agent SDK, `.mcp.json`은 이번 세션에서 공식 문서를 열지 못했다.

## (b) 사례 연구

### Takeaway
공개 사례들은 성과 요인으로 모델보다 환경, 피드백 루프, 결정적 단계를 꼽는다. 신뢰도가 가장 높은 수치는 두 가지다.
- Stripe: 주 1,000+ PR [1차]
- LangChain: 52.8% → 66.5% [1차]

OpenAI의 ~1M LOC / ~1,500 PR은 2차 출처로만 확인했다.

### Cited Findings
**OpenAI**: "Harness engineering: leveraging Codex in an agent-first world" (2026-02-11, Ryan Lopopolo)
- 5개월 내부 실험이었다. 수동으로 쓴 코드 없이 내부 베타를 출시했고, 규모는 약 100만 LOC다 — [InfoQ [2차]](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex)
- 보도된 운영 수치 — [rywalker [2차, 미검증]](https://rywalker.com/research/openai-harness)
  - 엔지니어 3명으로 시작해 7명이 됐다. 2025-08에 시작했다.
  - merged PR은 ~1,500개, 엔지니어당 하루 3.5 PR이다.
  - 수작업 대비 ~1/10 시간이 걸렸다고 하는데, OpenAI 자체 추정이다.
  - 작업 하나당 6시간 이상 자율 실행했다.
- 성과 요인으로 꼽힌 하네스 요소 — [InfoQ [2차]](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex)
  - AGENTS.md는 백과사전이 아니라 목차로 쓴다.
  - docs/ 지식베이스를 "single source of truth for agents"로 둔다.
  - 문서도 linter와 CI로 기계 검증한다.
  - 6-layer 의존 구조(Types→Config→Repo→Service→Runtime→UI)를 custom linter와 structural test로 강제한다.
  - 로그·메트릭·span observability를 갖춘다.
- 추가 요소 — [rywalker [2차]](https://rywalker.com/research/openai-harness)
  - worktree마다 임시 observability 스택(LogQL/PromQL)을 띄운다.
  - Chrome DevTools Protocol로 UI를 검증한다.
  - 주기적인 "garbage collection"으로 drift를 정리한다.
- 팀 인용: "Our most difficult challenges now center on designing environments, feedback loops, and control systems." (Fowler 분석 경유) — [rywalker [2차]](https://rywalker.com/research/openai-harness)
- ⚠️ "AGENTS.md ~100줄"과 "사람 리뷰 없음"은 원문과 대조하지 못했다. InfoQ 기사에는 이 내용이 없다.

**Stripe Minions** (Part 1: 2026-02-09)
- "Over a thousand pull requests merged each week" — 전부 minion이 만들었고 사람이 리뷰하며, 사람이 쓴 코드는 없다 — [Stripe.dev [1차]](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- Part 2에서는 주 1,300+로 늘었다 — [ByteByteGo [2차]](https://blog.bytebytego.com/p/how-stripes-minions-ship-1300-prs); [HN [2차]](https://hn.nuxt.dev/item/47086557)
- 하네스 요소 — [Stripe.dev [1차]](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
  - devbox: 미리 데워 두어 ~10초에 뜨고, 운영망·인터넷과 격리돼 권한 확인 없이 실행된다.
  - 에이전트 루프: Block의 goose를 fork했다.
  - 오케스트레이션: agent 단계와 결정적 단계(git·lint·test)를 번갈아 실행한다.
  - MCP "Toolshed": 400+ 도구 중 골라낸 부분집합만 준다. 실행 전에 결정적 MCP 호출로 컨텍스트를 미리 불러온다.
  - rule 파일: Cursor·Claude Code와 같은 포맷이고, 대부분 하위 디렉토리별로 조건부 적용된다.
  - shift-left lint: push마다 5초 안에 끝나는 로컬 lint를 돌린다.
  - 테스트: 300만+ 테스트를 돌리고 가능한 실패는 autofix한다.
  - CI는 최대 2라운드로 제한한다.
  - 원칙: "사람에게 좋은 도구는 LLM에도 좋다"

**LangChain Deep Agents** (2026-02-17, Vivek Trivedy) — [LangChain blog [1차]](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)
- gpt-5.2-codex로 모델을 고정하고 하네스만 바꿨다.
- Terminal Bench 2.0(89 tasks)에서 52.8% → 66.5%(+13.7p), 순위는 Top30 → Top5가 됐다.
- 바꾼 하네스 요소:
  - self-verification 프롬프트(plan → build → verify → fix)
  - PreCompletionChecklistMiddleware
  - LoopDetectionMiddleware: 같은 파일을 N회 편집하면 접근을 다시 생각하게 한다.
  - LocalContextMiddleware
  - 시간 예산 경고
  - "프로그램 테스트로 채점된다"는 고지
  - reasoning sandwich(xhigh-high-xhigh). 비교: xhigh 단독 53.9%(타임아웃), high 단독 63.6%

**Anthropic 내부 사용** (2025-07-24) — [Claude blog [1차]](https://claude.com/blog/how-anthropic-teams-use-claude-code)
- 데이터 인프라: K8s IP 고갈 장애를 진단해 ~20분을 아꼈다. 신규 입사자가 CLAUDE.md로 파이프라인 의존성을 파악한다(데이터 카탈로그를 대체한다고 서술).
- 보안: 10~15분 걸리던 트리아지가 3배 빨라졌다.
- 그로스: sub-agent 2개로 광고 수백 개를 만들며, 시간 단위 작업이 분 단위가 됐다.
- Inference팀: 리서치가 ~1시간에서 10~20분으로 80% 줄었다.

### Inferences
- 사례들에 공통된 요인은 네 가지다.
  - 격리된 실행환경
  - 루프 안에 결정적 검증 삽입
  - 컨텍스트는 "지도 + on-demand" 방식
  - 반복 비용 상한
- Stripe·OpenAI 수치는 처리량이지 품질 지표가 아니다. 생산성 배수로 해석하면 안 된다.

### Gaps
- Factory와 Shopify는 1차 출처를 찾지 못했다.
- OpenAI 원문은 403으로 열지 못했다. 그래서 3→7명, 1,500 PR, 3.5 PR/일, 1/10 시간은 미검증이다.
- Stripe 1,300+/주는 2차 출처로만 확인했다.
- 결함률·롤백률 같은 품질 지표를 공개한 사례는 찾지 못했다.

## (c) 평가·반복 개선

### Takeaway
Anthropic은 에이전트 평가를 "모델과 하네스를 함께 평가하는 것"으로 정의한다. 권고하는 루프는 이렇다.
1. 실제 실패에서 뽑은 20~50개 과제로 일찍 시작한다.
2. 결과(outcome) 기준 grader로 채점한다.
3. transcript를 직접 읽는다.
4. 점수 포화를 감시한다.

LangChain 사례는 실전 템플릿이다. 모델을 고정하고, 벤치마크와 trace 분석으로 하네스 변경 효과를 수치로 잰다.

### Cited Findings
**Anthropic: "Demystifying evals for AI agents"** (2026-01-09) — [Anthropic [1차]](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- 용어: task / trial / grader / transcript / outcome
  - harness는 두 뜻으로 쓰인다: evaluation harness와 agent harness다.
  - "Evaluating 'an agent' means evaluating both together"
- grader는 3종이다: code-based, model-based(사람과 보정 필요), human(gold standard).
- pass@k와 pass^k를 구분한다. 예: 시행당 성공률 75%면 pass^3 ≈ 42%다.
- 8단계 권고:
  1. "20-50 simple tasks drawn from real failures is a great start"
  2. 수동 점검과 사용자 신고 실패를 테스트로 바꾼다.
  3. 과제를 명확하게 쓴다: "two domain experts would independently reach the same pass/fail verdict". 여러 번 돌려도 0%면 과제가 고장 났을 가능성이 크다.
  4. "해야 할 때"와 "하지 말아야 할 때"를 균형 있게 넣는다.
  5. trial마다 환경을 격리한다.
  6. 결정적 grader를 우선하고 부분 점수를 준다: "grade what the agent produced, not the path it took". 치팅에 강하게 만든다.
  7. transcript를 읽는다.
  8. 포화를 감시하고 소유자를 정한다.
- 하네스·채점 결함의 영향:
  - CORE-Bench에서 Opus 4.5는 42%였다가 grading·scaffold를 고친 뒤 95%가 됐다.
  - SWE-bench Verified는 1년 동안 ~40%에서 80% 이상으로 올랐다.
- Descript는 3축으로 채점한다: 안 망가뜨림 / 요청대로 함 / 잘 함.

**LangChain 측정 방법** — [LangChain blog [1차]](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)
- LangSmith trace에 지연·토큰·비용을 기록한다.
- Trace Analyzer Skill 흐름:
  1. 병렬 error-analysis 에이전트들이 trace를 분석한다.
  2. 메인 에이전트가 결과를 종합한다.
  3. 하네스를 표적 수정한다.
- 실행은 Harbor 위에서 한다.
- 과적합 경고: 특정 과제에 맞춘 변경이 다른 과제를 퇴보시킬 수 있다.

**그 밖의 측정 수단**
- 이전 하네스에 Opus 4.6을 붙였을 때 59.6% — [hightower blog [2차, 미검증]](https://rick-hightower.blogspot.com/2026/03/langchains-harness-engineering-from-top.html)
- Claude Code의 `/usage`는 skill·subagent·plugin·MCP별 사용량을 나눠 보여준다. 어느 것이 "earning their cost"인지 판단하는 데 쓴다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)

**도입 로드맵**
1. 기본값으로 시작한다. "first plain prompt… already does the right thing"이므로 부족할 때만 설정을 더한다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
2. `/init`으로 초안을 만들고, 줄을 지워 200줄 미만으로 다듬는다. 검증 명령을 넣는다 — [Best practices](https://code.claude.com/docs/en/best-practices); [Memory](https://code.claude.com/docs/en/memory)
3. 실패가 반복되면 원인에 따라 나눈다 — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
   - 정보가 부족했다: CLAUDE.md나 skill에 추가한다.
   - 예외가 허용되지 않는 규칙이다: hook이나 deny로 승격한다.
   - 선호 수준인데 hook으로 걸려 있다: hook을 삭제한다.
4. 검증을 단계적으로 붙인다: 테스트 → Stop hook → 독립 리뷰 subagent — [Best practices [1차]](https://code.claude.com/docs/en/best-practices)
5. 실패 사례 20~50개로 eval 세트를 만들고, 하네스를 바꿀 때마다 재측정한다 — [Anthropic [1차]](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
6. 규모를 키운다 — [Stripe [1차]](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [rywalker [2차]](https://rywalker.com/research/openai-harness)
   - 격리 환경, 결정적 단계, 반복 상한을 갖춘다.
   - 문서와 아키텍처를 기계로 강제하고, 주기적으로 drift를 정리한다.

### Inferences
- CLAUDE.md A/B 테스트의 실전 형태는 이렇다. 모델과 과제셋(실패에서 뽑은 20~50개)을 고정하고, pass^k와 outcome grader로 채점하며, 하네스 변수는 한 번에 하나만 바꾼다.
- CORE-Bench 사례가 말해 주는 것: 점수가 낮은 원인이 모델이 아니라 하네스나 채점일 수 있다. 그래서 grader 자체의 품질 검증이 먼저다.

### Gaps
- CLAUDE.md를 통제된 A/B로 비교한 정량 결과를 공개한 1차 자료는 찾지 못했다.
- tbench.ai 리더보드의 하네스 간 공식 비교는 직접 확인하지 못했다.
- 사람 개입률이나 CI 재시도 분포를 장기 추적한 공개 사례는 찾지 못했다.
