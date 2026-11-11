# AI 코딩 에이전트 하네스의 구성요소와 설계 패턴

> 조사일: 2026-11-11.
>
> 1차 출처를 우선했습니다: Anthropic Engineering, OpenAI, martinfowler.com, Claude Code docs, Cognition, LangChain. OpenAI "Harness engineering" 원문(openai.com)은 403으로 열리지 않았습니다. 그래서 OpenAI 수치는 미러(ericfode.github.io 위키)와 검색 스니펫을 근거로 했고, 확인 필요로 표시합니다.
>
> 전체 프레임은 Böckeler(2026-04-02)를 씁니다.
> - **Guides(feedforward)**: AGENTS.md, skills, codemods
> - **Sensors(feedback)**: linter, 구조 테스트, 리뷰 에이전트
>
> 각각은 다시 두 가지로 나뉩니다. **Computational**은 결정적인 것(테스트·린터·타입체커)이고, **Inferential**은 의미 판단에 기대는 것(AI 리뷰, LLM-as-judge)입니다. — [Böckeler, martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

## 1. 컨텍스트 계층: AGENTS.md / CLAUDE.md, docs-as-system-of-record, skills, memory

### Takeaway
루트 지침 파일은 짧은 "지도(목차)"로 둡니다. OpenAI는 약 100줄, HumanLayer는 60줄 미만이고, 실무 합의선은 300줄 미만입니다. 세부 내용은 레포 안의 구조화된 `docs/`와 skills로 옮겨 progressive disclosure로 불러오게 합니다. 레포에 없는 지식은 에이전트에게 존재하지 않는 것과 같습니다.

### Cited Findings
- **OpenAI(2026-02-11, Ryan Lopopolo): AGENTS.md는 백과사전이 아니라 목차다.**
  - 약 100줄 분량으로 구조화된 `docs/`를 가리킵니다.
  - 거대한 단일 파일은 커버리지·신선도·소유자·교차링크를 기계적으로 점검할 수 없어 drift가 불가피하다고 봅니다.
  - 큰 파일은 task·코드·문서가 들어갈 자리를 밀어냅니다.
  - [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering); [원문](https://openai.com/index/harness-engineering/)(직접 확인 불가)
- **OpenAI 레포 구조**
  - 최상위: `AGENTS.md`, `ARCHITECTURE.md`
  - `docs/design-docs/`(`core-beliefs.md` 포함)
  - `docs/exec-plans/{active,completed}/`, `tech-debt-tracker.md`
  - `generated/db-schema.md`
  - `product-specs/`
  - `references/`(LLM이 읽을 수 있는 레퍼런스)
  - DESIGN, FRONTEND, PLANS, QUALITY_SCORE 문서
  - [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
- **"Codex가 레포 안에서 접근할 수 없는 것은 사실상 존재하지 않는다."** Slack에서 내린 결정도 레포에 Markdown으로 남깁니다. — [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
- **(확인 필요) 2차 출처에만 있는 수치 두 가지**
  - OpenAI가 서브시스템별로 AGENTS.md를 88개 두었다는 주장
  - Codex의 AGENTS.md 합산 크기 상한이 32 KiB(`project_doc_max_bytes`)라는 주장
  - 둘 다 1차 출처로 확인하지 못했습니다. — [Daniel Vaughan](https://codex.danielvaughan.com/2026/06/22/natural-language-agent-harnesses-nlah-agents-md-codex-cli-cross-harness-portability/)
- **HumanLayer(2025-11-25): WHAT/WHY/HOW 구성.**
  - WHAT: 스택·구조·지도
  - WHY: 각 부분의 목적
  - HOW: 테스트·typecheck·빌드 실행법
  - 길이는 300줄 미만이 합의선이고 짧을수록 좋습니다. 자사 파일은 60줄 미만입니다. — [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- **HumanLayer의 instruction budget 논리**
  - frontier thinking 모델이 일관되게 따르는 지시는 약 150~200개입니다.
  - Claude Code 시스템 프롬프트가 이미 약 50개를 씁니다.
  - 작은 모델일수록 지시가 늘면 성능이 빨리 떨어집니다. — [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- **HumanLayer의 작성 원칙**
  - 모든 작업에 해당하는 내용만 넣습니다. Claude Code가 이 파일을 "관련 없을 수도 있다"고 안내하므로, 일부 작업에만 해당하는 내용은 무시되기 쉽습니다.
  - 특정 문제를 막으려고 넣는 hotfix성 지시는 피합니다.
  - 세부 사항은 `agent_docs/*.md`로 분리하고 링크와 한 줄 설명만 남깁니다.
  - 코드 스니펫 대신 `file:line` 포인터를 씁니다.
  - `/init` 자동 생성은 쓰지 않습니다. 이 파일이 하네스의 최고 레버리지 지점이기 때문입니다. — [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- **Anthropic context engineering(2025-09-29)**
  - 목표는 원하는 결과를 낼 확률이 가장 높은 "가장 작은 high-signal 토큰 집합"입니다.
  - 시스템 프롬프트는 "right altitude"로 씁니다. 하드코딩한 if-else도, 모호한 지침도 피합니다.
  - 최소 프롬프트에서 시작해 관찰된 실패에 맞춰 지시를 추가합니다.
  - 엣지케이스 규칙을 나열하기보다 다양하고 정형적인 예시 몇 개를 줍니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Context rot**: 토큰이 늘면 모든 모델에서 recall이 떨어집니다. 어텐션이 n² 쌍 관계이기 때문입니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Hybrid just-in-time retrieval**
  - Claude Code는 CLAUDE.md를 선로드합니다.
  - 나머지는 glob·grep으로 그때그때 찾고, head·tail로 필요한 부분만 봅니다.
  - 경로·이름·크기·타임스탬프 같은 메타데이터가 관련성 신호 역할을 합니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Skills(2025-10-16)**
  - 구조: 디렉터리 + `SKILL.md`. YAML frontmatter의 `name`·`description`이 필수입니다.
  - 3단계 progressive disclosure:
    1. 시작 시 모든 skill의 metadata만 로드합니다.
    2. 관련이 있으면 `SKILL.md` 본문을 읽습니다.
    3. 연결된 파일(예: `forms.md`)은 필요할 때만 읽습니다.
  - 번들 스크립트는 컨텍스트에 로드하지 않고 실행해 결정적인 결과를 얻습니다.
  - 모범 사례: 평가로 약점을 찾은 뒤 skill을 만듭니다. 커지면 파일을 분리합니다. 트리거 정확도는 name·description이 좌우합니다.
  - 보안: 신뢰할 수 있는 출처의 skill만 쓰고, 스크립트는 감사합니다. — [Anthropic Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- **Memory / note-taking**
  - 에이전트가 컨텍스트 밖에 노트(NOTES.md, to-do)를 쓰고 다시 읽는 방식입니다.
  - Pokémon 플레이 예시에서는 리셋을 넘어 1,234 step 동안 진행 상황을 추적했습니다.
  - Claude Developer Platform의 memory tool은 public beta입니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### Inferences
- 세 곳이 독립적으로 같은 3분할에 수렴합니다(OpenAI·HumanLayer·Anthropic).
  - 루트 파일: 지도 + 불변 규칙 + 실행 명령
  - 도메인 지식: `docs/`·skills
  - 결정적 규칙: 린터·hook
- docs를 system of record로 쓰려면 문서 자체에도 sensor(신선도·링크·소유자 점검)가 필요합니다.

### Gaps
- Anthropic 공식 CLAUDE.md 길이 상한은 없습니다. 줄 수 권고는 전부 경험칙입니다.
- 88개 AGENTS.md와 32 KiB 상한은 확인하지 못했습니다.

## 2. 피드백 루프 / Back-pressure

### Takeaway
에이전트가 스스로 고치게 하는 핵심은 두 가지입니다.
- 결정적 sensor의 실패 메시지 자체가 교정 지시문이 되게 합니다(remediation을 담은 린트 에러).
- 아키텍처 불변식을 구조 테스트로 기계적으로 강제합니다.

스타일 같은 규칙은 LLM 지시가 아니라 도구로 처리합니다.

### Cited Findings
- **OpenAI의 아키텍처 강제 방식**
  - 의존 방향을 Types → Config → Repo → Service → Runtime → UI로 고정합니다.
  - Codex가 만든 커스텀 린터와 구조 테스트가 불법 의존 엣지를 막습니다.
  - 명명·파일 크기 제한·구조화 로깅 같은 "taste" 불변식도 정적으로 강제합니다.
  - 린터 에러 메시지에 에이전트를 겨냥한 remediation 지시를 넣습니다. — [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
- **OpenAI "Ralph Wiggum Loop"**
  - 로컬 자기 리뷰 → 로컬·클라우드 에이전트 리뷰 요청 → 피드백 대응을 리뷰어가 만족할 때까지 반복합니다.
  - 사람에게는 판단이 필요한 부분만 넘깁니다.
  - 엔지니어 1인당 하루 약 3.5 PR입니다. 팀은 3명에서 7명으로 늘었고, 5개월간 약 100만 줄 전부를 에이전트가 작성했습니다. — [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
- **Böckeler "keep quality left"**
  - 빠른 sensor는 통합 전에 돌립니다.
  - mutation testing처럼 비싼 sensor는 통합 후에 돌립니다.
  - drift·런타임 sensor는 변경 lifecycle과 별개로 지속 실행합니다.
  - ArchUnit 같은 fitness function을 씁니다.
  - steering loop: 같은 이슈가 반복되면 사람이 guide·sensor를 개선합니다. — [Böckeler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- **Böckeler가 지적한 한계**
  - inferential sensor는 느리고 비싸고 비결정적입니다.
  - maintainability sensor는 오진단·과잉설계·지시 오해를 잡지 못합니다.
  - behaviour harness가 "elephant in the room"입니다. AI가 생성한 테스트는 "not good enough yet"입니다.
  - legacy 코드는 harnessability가 낮습니다. — [Böckeler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- **HumanLayer: "LLM을 linter로 쓰지 말라."**
  - Stop hook에서 formatter·linter를 실행합니다.
  - Biome 같은 auto-fix 도구를 씁니다.
  - 구현과 포매팅 단계를 분리합니다. — [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- **Claude Code hooks의 차단 동작**
  - `Stop`/`PreToolUse`에서 exit 2를 반환하면 동작이 차단되고 stderr가 Claude에게 전달됩니다.
  - `PostToolUse`는 도구가 이미 실행된 뒤라 경고로만 전달됩니다.
  - exit 1은 차단하지 않습니다.
  - JSON `decision:"block"` + `reason`으로도 차단할 수 있습니다. — [hooks docs](https://code.claude.com/docs/en/hooks)
- **Anthropic 장기 실행 에이전트**: 세션을 시작하면 `init.sh`와 기본 E2E 테스트를 먼저 돌립니다. 깨진 상태를 먼저 고친 다음 새 기능으로 넘어갑니다. — [Anthropic long-running](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

### Inferences
- 실무 레시피는 세 단계입니다.
  1. 반복된 실수는 문장이 아니라 린트 규칙이나 구조 테스트로 만듭니다.
  2. 에러 메시지에 "왜 막혔는지 + 어떻게 고치는지"를 씁니다.
  3. Stop hook·pre-commit에 연결합니다.
- 데이터 맥락에서는 dbt test·contract·레이어 참조 규칙이 같은 역할을 합니다(추정).

### Gaps
- OpenAI 린트 메시지 실제 예문은 확보하지 못했습니다.
- pre-commit·CI 효과를 정량화한 1차 연구는 찾지 못했습니다.

## 3. 도구와 행동 공간

### Takeaway
도구는 적게, 겹치지 않게, 워크플로 단위로 묶습니다. 응답은 high-signal 필드로 구성하고 토큰 상한을 둡니다. MCP 비용 대부분은 도구 정의를 처음에 전부 로드하는 데서 나옵니다. 해법은 tool search, code-execution(파일시스템 API), CLI입니다.

### Cited Findings
- **Anthropic "Writing effective tools for agents"(2025-09-11): 도구 고르기**
  - 모든 엔드포인트를 감싸지 말고 고영향 워크플로만 도구로 만듭니다.
  - 여러 단계를 하나로 합칩니다. 예: list_users + list_events + create_event → `schedule_event`
  - 전체 덤프 대신 search를 줍니다.
  - 겹치는 도구는 피합니다. — [Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **같은 글: 이름과 응답 형식**
  - 서비스·리소스 기준으로 namespacing합니다(`asana_search`, `asana_projects_search`). 접두사냐 접미사냐는 모델마다 달라 평가로 정합니다.
  - uuid·mime_type보다 name·file_type을 돌려줍니다. ID를 이름으로 풀면 환각이 줄어듭니다.
  - `response_format`에 `concise`/`detailed`를 둡니다. 예시에서 72 대 206 토큰이었습니다. — [Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **같은 글: 토큰과 에러 처리**
  - pagination·필터·truncation에 합리적인 기본값을 둡니다.
  - Claude Code는 도구 응답을 기본 25,000 토큰으로 제한합니다.
  - truncation할 때는 더 좁은 검색 방법을 안내합니다.
  - 에러는 opaque한 코드나 traceback이 아니라 "무엇을 고칠지"를 알려줍니다. — [Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **같은 글: 설명과 평가**
  - 설명은 신입 온보딩하듯 씁니다.
  - 파라미터 이름은 모호하지 않게 짓습니다(`user_id` > `user`).
  - 파괴적이거나 외부 세계에 영향을 주는 도구에는 MCP annotation을 붙입니다.
  - 설명만 정제해 Sonnet 3.5가 SWE-bench Verified에서 SOTA를 달성했습니다.
  - 평가: 검증 가능한 다단계 과제 수십 개를 만들고, 정확도·시간·호출 수·토큰·에러를 측정합니다. held-out 세트를 쓰고, 트랜스크립트는 에이전트가 분석하게 합니다. — [Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **선택 가능성 원칙**: "사람이 어느 도구를 쓸지 고를 수 없다면 에이전트도 못 고른다." — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Code execution with MCP(2025-11-04)**
  - 문제 1: 도구 정의를 처음에 전부 로드합니다.
  - 문제 2: 중간 결과가 모델을 거칩니다. 2시간 회의록을 복사하면 약 5만 토큰이 듭니다.
  - 해법: MCP 서버를 `./servers/google-drive/getDocument.ts` 같은 코드 API 파일 트리로 노출합니다.
  - 효과: 약 150,000 → 약 2,000 토큰(98.7% 감소). Cloudflare "Code Mode"도 같은 결론에 도달했습니다.
  - 부가 효과: 코드 단계에서 필터링할 수 있고, PII를 토큰화할 수 있고, 상태를 파일로 둘 수 있고, skill로 승격할 수 있습니다.
  - 비용: sandbox·리소스 제한·모니터링을 운영해야 합니다. — [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)
- **CLI vs MCP(실무자·벤더 블로그, 추정치)**
  - GitHub MCP 서버는 도구가 약 43~93개이고 약 55k 토큰입니다.
  - MCP 서버 3개가 200k 중 143k(72%)를 차지했다는 일화가 있습니다.
  - "4~32배" 같은 배수는 검증되지 않았습니다.
  - 도구가 5~8개면 오버헤드는 미미하고, tool search로 격차가 줄어듭니다.
  - [Checkly](https://www.checklyhq.com/blog/mcp-vs-cli-token-efficiency/), [Mario Zechner 2025-08-15](https://mariozechner.at/posts/2025-08-15-mcp-vs-cli/), [Apideck](https://www.apideck.com/blog/mcp-server-eating-context-window-cli-alternative.md), [Firecrawl](https://firecrawl.dev/blog/mcp-vs-cli)

### Inferences
- 표준 CLI(git·gh·bq·dbt)는 CLI로 쓰는 편이 유리합니다.
- 인증·원격 상태·거버넌스가 필요하면 도구 수가 적은 MCP가 낫습니다.
- 도구가 많아지면 tool search나 code-execution으로 갑니다.

### Gaps
- 공식 "최대 도구 수"는 없습니다.
- Zechner 벤치마크의 결과 수치는 확보하지 못했습니다.

## 4. 통제와 가드레일

### Takeaway
통제는 세 겹으로 쌓습니다.
1. 선언적 권한 규칙(deny > ask > allow)
2. PreToolUse hook
3. OS 수준 sandbox(파일시스템·네트워크)

규칙 매칭은 보안 경계가 아닙니다. 경계 역할은 sandbox가 합니다. sandbox는 승인 피로를 줄여 안전성도 높입니다.

### Cited Findings
- **Claude Code permission 모드**
  - `acceptEdits`: 작업 디렉터리 안의 편집과 mkdir/mv/cp를 자동 승인합니다.
  - `plan`: 읽기와 read-only 명령만 실행합니다.
  - `dontAsk`: 프롬프트가 떴을 호출을 자동 거부합니다.
  - `bypassPermissions`: 컨테이너나 VM에서만 쓰라고 안내합니다.
  - auto 모드: classifier가 사람 대신 검토합니다.
  - managed settings의 `disableBypassPermissionsMode`/`disableAutoMode`로 위 모드를 막을 수 있습니다. — [permissions docs](https://code.claude.com/docs/en/permissions)
- **권한 규칙 평가 방식**
  - deny → ask → allow 순서로 보고, 처음 걸리는 규칙이 결정합니다. 구체성은 우선순위에 영향을 주지 않습니다. 그래서 allow로 deny에 예외를 만들 수 없습니다.
  - 도구 이름만 쓴 deny(예: `Bash`)는 그 도구를 컨텍스트에서 제거합니다. 패턴 deny는 해당 호출만 막습니다.
  - Bash 규칙은 보안 경계가 아닙니다. 경로 호출이나 `sh -c`로 우회할 수 있습니다. 그래서 sandbox 네트워크 allowlist와 함께 씁니다.
  - `Read(./.env)` deny로 민감 파일 접근을 막을 수 있습니다. — [permissions docs](https://code.claude.com/docs/en/permissions)
- **Hooks**
  - 주요 이벤트: SessionStart/End, UserPromptSubmit, Stop, Pre/PostToolUse(+Failure), PermissionRequest/Denied, SubagentStart/Stop, Pre/PostCompact, WorktreeCreate/Remove 등
  - PreToolUse의 `permissionDecision`은 allow/deny/ask/defer와 이유를 받습니다.
  - matcher는 이름이나 정규식(`mcp__memory__.*`)이고, `"if": "Bash(git *)"`로 조건을 붙일 수 있습니다. — [hooks docs](https://code.claude.com/docs/en/hooks)
- **Sandboxing(2025-10-20)**
  - 파일시스템: 작업 디렉터리에서만 읽고 쓸 수 있습니다.
  - 네트워크: Unix socket을 거쳐 외부 프록시로 나가며, 도메인 allowlist를 적용하고 새 도메인은 확인을 받습니다.
  - OS 기반: Linux bubblewrap / macOS seatbelt
  - 내부 사용에서 permission 프롬프트가 84% 줄었습니다.
  - 근거는 승인 피로입니다. 프롬프트가 많으면 사람이 제대로 보지 않고 승인하게 됩니다.
  - prompt injection에 당해도 SSH 키 유출이나 시스템 파일 변조로 이어지지 않게 하려면 두 격리가 모두 필요합니다. — [Anthropic sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)
- **사람의 역할**: 하네스는 사람의 입력을 없애는 것이 아니라 가장 중요한 지점으로 보내는 것입니다([Böckeler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)). OpenAI도 판단이 필요한 부분만 사람에게 넘깁니다([mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)).

### Inferences
- 기본값 제안:
  - 읽기는 허용합니다.
  - 쓰기는 sandbox 안에서 허용합니다.
  - 운영 DB 쓰기·시크릿·비용이 드는 API는 deny나 ask로 둡니다.
  - 파티션 필터가 빠진 쿼리 같은 위험 패턴은 PreToolUse hook으로 잡습니다.
  - bypass는 일회용 컨테이너에서만 씁니다.

### Gaps
- Codex의 approval·sandbox 모드는 1차 문서로 확인하지 못했습니다.

## 5. 장기 실행 에이전트

### Takeaway
compaction만으로는 부족합니다. 상태는 환경(파일·git)이 들고 있어야 합니다. initializer가 feature list(JSON), progress 파일, `init.sh`, 첫 커밋을 만들고, 이후 세션은 기능 하나 → 커밋 → 노트 갱신을 반복합니다. multi-agent는 병렬 탐색에만 이득이 있습니다. 코딩은 단일 스레드 + context 압축이 기본입니다.

### Cited Findings
- **Anthropic 장기 실행 하네스(2025-11-26)**
  - initializer와 coding agent는 초기 user prompt만 다르고 시스템 프롬프트·도구·하네스는 같습니다.
  - initializer가 만드는 것: `init.sh`, `claude-progress.txt`, feature list, 첫 커밋 — [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Feature list**
  - 형식은 JSON이고 필드는 `category`/`description`/`steps`/`passes`입니다.
  - claude.ai 클론 예시에서 200개 이상의 기능을 처음에 모두 failing으로 두었습니다.
  - coding agent는 `passes`만 바꿀 수 있습니다.
  - JSON을 쓴 이유는 Markdown보다 덮어쓰기 위험이 낮기 때문입니다. — [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **세션 루틴**
  1. `pwd`
  2. git log·progress 파일 읽기
  3. feature list 읽기
  4. 최우선 미완료 기능 선택
  5. `init.sh`
  6. E2E 테스트
  7. 종료 시 설명적인 커밋과 노트 갱신
  - git은 되돌리기용 체크포인트입니다. — [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **실패 모드와 대응**
  - 조기 완료 선언 → feature list로 한 번에 하나씩 진행
  - 검증 없이 완료 표시 → 자기 검증 후에만 `passes` 변경
  - 실행 방법 탐색에 시간 낭비 → `init.sh`
  - 진행 기록 누락 → git + progress 파일 — [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Compaction**
  - 무엇을 남기나: 아키텍처 결정, 미해결 버그, 구현 세부
  - 무엇을 버리나: 중복된 도구 출력
  - 최근 접근한 파일 5개는 유지합니다.
  - 순서: 먼저 recall을 확보하고, 그다음 precision을 높입니다.
  - 가장 가벼운 형태는 오래된 도구 결과를 지우는 것입니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **기법별 용도**
  - compaction: 긴 대화
  - note-taking: 마일스톤이 있는 반복 작업
  - multi-agent: 병렬 탐색
  - subagent는 수만 토큰을 탐색하고 1,000~2,000 토큰짜리 요약을 돌려줍니다. — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Anthropic multi-agent research(2025-06-13)**
  - orchestrator-worker 구조(Opus 4 lead + Sonnet 4)가 단일 Opus 4보다 내부 평가에서 90.2% 높았습니다.
  - 토큰은 일반 agent가 chat의 약 4배, multi-agent가 약 15배입니다.
  - BrowseComp 성능 분산의 80%를 토큰 사용량이 설명합니다.
  - "대부분의 코딩 작업은 연구보다 병렬화할 여지가 적다." — [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
- **Cognition "Don't build multi-agents"(2025-06-12, Walden Yan)**
  - 원칙 1: 개별 메시지가 아니라 전체 trace를 공유합니다.
  - 원칙 2: 행동에는 암묵적 결정이 담겨 있습니다.
  - Flappy Bird 실패 사례: Mario 배경에 엉뚱한 새가 붙었습니다.
  - 권고: 단일 스레드 선형 에이전트 + 압축 모델(작은 모델을 fine-tune). — [Cognition](https://cognition.com/blog/dont-build-multi-agents)
- **LangChain Deep Agents(2025-07-30)**
  - 구성 4요소: planning 도구(no-op이어도 효과가 큼), sub-agents, 파일시스템, 상세한 프롬프트
  - v0.2(2025-10)는 storage backend와 큰 출력 처리를 다룹니다. 다만 1차 출처는 확인하지 못했습니다. — [LangChain](https://www.langchain.com/blog/deep-agents); [changelog](https://changelog.langchain.com/announcements/ann_pWXxsnnAwHqAt)
- **Garbage collection(OpenAI)**
  - "golden principles" 예: 공유 유틸 우선, 경계에서 typed SDK로 검증
  - 백그라운드 Codex 작업이 정기적으로 원칙 위반을 스캔해 리팩터링 PR을 엽니다.
  - exec-plans(active/completed/tech-debt-tracker)는 버전 관리되는 산출물입니다. — [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
  - Böckeler는 이를 drift sensor로 분류합니다. — [Böckeler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

### Inferences
- Anthropic(장기 실행)과 Cognition의 결론은 같습니다. 쓰기는 단일 스레드로 하고, subagent는 읽기·탐색·요약에 씁니다.
- 90.2%는 연구 작업 수치라 코딩에 일반화하면 안 됩니다.
- progress·feature list에서 `passes`만 바꾸게 한 것은 데이터 contract와 같은 발상입니다(추정).

### Gaps
- GC 작업의 실행 주기와 구현 세부는 확인하지 못했습니다.
- worktree 병렬 격리는 Claude Code hook 이벤트로 존재만 확인했습니다. OpenAI mirror에는 언급이 없습니다.

## 6. 관측성

### Takeaway
에이전트는 볼 수 없는 것을 검증할 수 없습니다.
- 브라우저: CDP나 Puppeteer/Playwright로 DOM과 스크린샷을 보게 합니다.
- 로그·메트릭·트레이스: 쿼리할 수 있는 로컬 스택으로 노출합니다.

그다음 정량 목표를 주고 에이전트가 스스로 검증하게 합니다.

### Cited Findings
- **OpenAI**
  - Chrome DevTools Protocol을 런타임에 연결해 DOM 스냅샷·스크린샷으로 버그를 재현하고 검증합니다.
  - 작업마다 일회용 로컬 관측 스택을 띄우고 LogQL/PromQL/TraceQL로 조회합니다.
  - 6시간 이상 실행하면서 "기동 800ms 미만" 같은 목표를 스스로 검증합니다.
  - 버그 영상 → 수정 → 수정 후 영상 → PR → 머지까지 진행합니다. — [mirror](https://ericfode.github.io/agent-harness-wiki/raw/articles/openai-harness-engineering)
- **Anthropic**
  - Puppeteer MCP로 사람처럼 E2E 테스트를 해서, 코드만 봐서는 안 보이는 버그를 잡았습니다.
  - 한계: 브라우저 네이티브 alert 모달은 보지 못해서, 이에 의존하는 기능에 버그가 더 많았습니다. — [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **도구 응답도 같은 원리**: 사람이 읽을 수 있는 필드, truncation 시 다음 행동 안내, 실행 가능한 에러. — [Anthropic tools](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **Böckeler**: 런타임 건강 sensor를 지속적으로 돌립니다. — [Böckeler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

### Inferences
- 데이터 파이프라인에 적용하면(추정):
  - dbt `run_results.json`/`manifest.json`, Kafka lag, ClickHouse `system.query_log`를 CLI나 스크립트로 노출합니다.
  - "lag 0, grain 중복 0" 같은 정량 수용 기준을 명시합니다.

### Gaps
- Playwright MCP vs Chrome DevTools MCP 비교와 에이전트 트레이싱 도구는 1차 자료를 확보하지 못했습니다.
- Factory.ai와 HumanLayer "12-factor agents" 원문은 조회 예산 때문에 보지 못했습니다. 인용 전에 확인이 필요합니다.
