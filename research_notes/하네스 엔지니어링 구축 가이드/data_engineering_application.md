# 데이터 엔지니어링 / Analytics Engineering에 하네스 엔지니어링 적용하기

조사일은 2026-11-11입니다. 벤더 수치는 방향성 참고용입니다.

## Q1. 공식 에이전트용 툴링(MCP·에이전트)에는 무엇이 있고, 무엇을 노출하나

### Takeaway
주요 벤더(dbt, Google, ClickHouse, Dagster, Snowflake)가 모두 공식 MCP 서버를 냅니다. 구성은 비슷합니다. 메타데이터 조회, SQL 실행, (dbt는) CLI 실행을 노출하고, 기본은 read-only이며 쓰기는 opt-in 플래그로 켭니다. 다만 서버 측 가드는 best-effort이고, 실제 경계는 DB 권한(grant/IAM)입니다.

### Cited Findings
**dbt-mcp** — https://github.com/dbt-labs/dbt-mcp
- 도구 카테고리:
  - SQL: `execute_sql`, `text_to_sql`
  - Semantic Layer: `list_metrics`, `query_metrics`, `get_dimensions`, `get_metrics_compiled_sql`
  - Discovery: `get_all_models`, `get_mart_models`, `get_lineage`, `get_model_health`, `get_node_details`
  - dbt CLI: `build`, `compile`, `run`, `test`, `show`, `list`, `parse`, `clone`, `docs`
  - Admin API: `trigger_job_run`, `retry_job_run`, `cancel_job_run`, `get_job_run_error`
  - Codegen: `generate_source`, `generate_staging_model`, `generate_model_yaml`
  - LSP/Fusion: `fusion.compile_sql`, `fusion.get_column_lineage`
- README 경고문은 CLI 도구가 "could modify your data models, sources, and warehouse objects"라고 하고 "Proceed only if you trust the client"라고 적었습니다. prod 타깃을 어떻게 다루는지는 언급이 없습니다.

**dbt Agents / Wizard**
- Coalesce 2025(2025-10)에서 Analyst agent(베타), Developer agent와 Observability agent(coming soon)가 발표됐고 remote MCP와 연동됩니다. — https://www.getdbt.com/blog/dbt-agents-remote-dbt-mcp-server-trusted-ai-for-analytics
- Developer Agent는 2026-05에 Preview가 됐습니다. 이후 "dbt Wizard"라는 이름으로 제공된다는 보도가 있지만 확인이 필요합니다. — https://courses.getdbt.com/blog/the-dbt-developer-agent-is-now-in-preview
- Wizard는 subagent 4개로 나뉩니다. — https://docs.getdbt.com/blog/wizard-agent-harness (2026-10-14)
  - explorer: read-only로 lineage를 탐색
  - worker: 파일 수정
  - validation: `dbt run --defer`, prod-vs-dev 비교, impact analysis
  - test_writer: schema test 작성

**BigQuery remote MCP** — https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp
- 엔드포인트는 `https://bigquery.googleapis.com/mcp`입니다.
- 도구: `list_dataset_ids`, `list_table_ids`, `get_dataset_info`, `get_table_info`, `execute_sql`(DML/DDL 가능), `execute_sql_readonly`
- IAM: `roles/mcp.toolUser`, `roles/bigquery.jobUser`, `roles/bigquery.dataViewer`
- `execute_sql`은 deny policy로 막을 수 있습니다.
- 기본 timeout은 3분, 결과는 최대 3,000행입니다.
- 에이전트 전용 identity를 권장합니다.
- `execute_sql`에는 `dryRun` 파라미터가 있고 bytes processed를 반환합니다. 다만 레퍼런스 페이지 판본끼리 "SELECT만 허용"과 "모든 쿼리 실행"으로 서술이 충돌해 확인이 필요합니다. — https://docs.cloud.google.com/bigquery/docs/reference/mcp/tools_list/execute_sql

**MCP Toolbox (genai-toolbox)** — https://googleapis.github.io/genai-toolbox/resources/sources/bigquery
- `writeMode`는 `allowed`/`blocked`/`protected` 중 하나이고 기본값은 `allowed`입니다.
  - `blocked`이면 `bigquery-execute-sql`에 SELECT만 허용됩니다.
  - `bigquery-sql`(사전 정의 SQL)은 이 설정과 무관합니다.
- `allowedDatasets`로 접근 dataset을 제한할 수 있습니다.
- `maximumBytesBilled`는 PR #2724에서 제안된 것만 확인했고, 릴리스됐는지는 확인이 필요합니다.

**ClickHouse mcp-clickhouse** — https://github.com/ClickHouse/mcp-clickhouse
- 도구는 `run_query`(파라미터 바인딩, `EXPLAIN ESTIMATE` 지원), `list_databases`, `list_tables`, `run_chdb_select_query`입니다. 구버전과 포크에서는 이름이 `run_select_query`이니 버전별로 확인이 필요합니다.
- 쓰기 제어:
  - `CLICKHOUSE_ALLOW_WRITE_ACCESS=false`가 기본값이고, 이때 `readonly=1`로 실행합니다.
  - DROP/DELETE/UPDATE를 하려면 `CLICKHOUSE_ALLOW_DROP=true`도 추가로 켜야 합니다.
  - `CLICKHOUSE_MCP_QUERY_TIMEOUT` 기본값은 30초이고, 넘으면 KILL QUERY를 시도합니다.
- 서버 측 가드에 대한 README의 표현은 "best-effort guard, not a security boundary"입니다. 최소 권한 전용 user를 쓰라고 권합니다.
- 파라미터 값이 `system.query_log`에 남고, native 9000 포트는 안 되고 HTTP만 됩니다.

**Dagster**
- `dg[mcp]`를 설치하고 `dg mcp configure`를 실행하는 dev-time 서버로, 스캐폴딩 요청을 `dg` CLI로 매핑합니다(2025-08). — https://www.dagster.io/blog/dagsters-mcp-server
- Dagster+ hosted 서버는 `https://mcp.agent.dagster.cloud/mcp`(Labs)이고, OAuth 사용 시 사용자 권한을 그대로 씁니다. — https://docs.dagster.io/guides/labs/dagster-mcp
- 커뮤니티 ops 서버는 `DAGSTER_READ_ONLY`가 기본 true입니다. — https://pypi.org/project/dagster-mcp

**Snowflake** — https://www.snowflake.com/en/developers/blog/coding-agent-hallucinating-table-columns/ (updated 2026-09-16)
- Cortex Code(CoCo: VS Code 확장/CLI/Desktop), managed MCP, semantic models로 "account context"를 제공합니다.
- CREATE TABLE문을 instruction 파일에 붙여넣지 말라고 권합니다. 내용이 낡고 컨텍스트를 낭비하며 스키마가 노출되기 때문입니다.

### Inferences
- 방어는 2중으로 겁니다. MCP 플래그가 1차, 전용 read-only DB user/IAM이 최종 방어입니다.
- price-integrity에 적용한다면 ClickHouse MCP를 기본값(write off)으로 쓰고, 별도로 readonly 프로파일 user를 만드는 구성입니다.

### Gaps
- dbt-mcp에서 도구 그룹을 끄는 env var는 이번에 검증하지 못했습니다.
- BigQuery MCP의 GA 여부와 출시일은 확인하지 못했습니다.
- Kafka 공식 MCP는 조사하지 못했습니다.

## Q2. 데이터 특화 피드백 루프(back-pressure)

### Takeaway
데이터 작업에서는 컴파일 성공이 시작에 불과합니다. inner loop(compile/static analysis 결과인 구조화된 에러를 다시 넣어줌)와 outer loop(범위를 제한한 build+test, prod-vs-dev data diff, 사람 리뷰)를 겹쳐 씁니다. 가장 비싼 결함은 "CI는 통과했는데 숫자가 틀린" 경우입니다.

### Cited Findings
- Wizard 글의 정의: "The LLM is the reasoning engine. The harness is everything else". 구성 레이어보다 루프가 핵심이라고 봅니다. — https://docs.getdbt.com/blog/wizard-agent-harness
- inner loop는 컴파일 에러를 "exact line and suggested fix" 형태로 다시 넣어줍니다. outer loop는 validation 범위(compile+test부터 prod-vs-dev 전체 비교까지)를 제안하고, 실패하면 재주입합니다.
- dbt를 셸 대신 전용 도구로 돌리고 JSON 로그로 실패 노드만 보고하게 해서 출력이 약 150 토큰이 됐습니다. 일반 출력은 약 1,300, 터미널은 약 21,000 토큰이었습니다.
- 에이전트는 "liked to compile and build against the full dev schema to verify each change" 경향이 있었습니다. `--defer`로 변경된 객체만 빌드하게 해서 해결했습니다.
- 측정 데이터: dbt Labs 직원 개인 플랫폼(Dagster+dbt+BigQuery), 2026-03-01~10-03 기간입니다. 벤더가 단일 프로젝트에서 낸 수치라 방향성 참고용입니다.
  - 모델 174개, DQ check 1,114개, merged PR 405개 중 57%가 fix였습니다.
  - 탐지 기간 중앙값은 loud 결함 1일, silent 결함 65일(최대 361일)입니다.
  - 1,000배 틀린 지표가 210일간 방치됐습니다.
  - 에이전트 PR의 CI 1회 통과율은 약 90%입니다.
  - 인용: "The defects that cost the most passed CI and code review."
- Fusion static analysis는 logical plan을 검증하고 컬럼 lineage, 타입 오류, 함수 시그니처 오류를 실행 전에 잡습니다. 권장 설정은 개발 `strict`, 배포 `baseline`(기본값)이고, 일부 문서에는 아직 preview로 표기돼 있습니다. — https://docs.getdbt.com/docs/build/about-static-analysis ; https://docs.getdbt.com/best-practices/optimize-static-analysis-for-development-and-deployment
- Datafold는 PR마다 dev-vs-prod data diff를 돌립니다(두 manifest 비교). Data Diff는 MCP로 노출돼 에이전트가 자기 결과를 검증할 수 있습니다. AI Code Review는 opt-in 기능입니다. — https://docs.datafold.com/deployment-testing/how-it-works ; https://www.datafold.com/ai-agents/
- 서드파티 `mcp-bigquery`는 dry-run 전용 서버입니다. — https://pypi.org/project/mcp-bigquery/0.4.0/
- Clarivant(2026-01-16): "reconciliation 결과를 첨부하라"는 규칙을 넣자 행동이 "immediately" 바뀌었습니다. 그전에는 전체 기간을 확인하기 전에 PASS를 선언했습니다. — https://clarivant-site.pages.dev/en/insights/ai-assisted-analytics-engineering-claude-code-dbt

### Inferences
- 계층은 싼 것에서 비싼 순서로 쌓입니다.
  1. sqlfluff / Fusion
  2. `dbt compile`
  3. `bq --dry_run` / `EXPLAIN ESTIMATE`
  4. `dbt build -s state:modified+ --defer`
  5. data diff / reconciliation
  6. 사람 리뷰
- 증거 첨부를 강제하는 것이 silent 결함 대응의 핵심입니다. price-integrity의 replay 검증(stg 동일, spread_pct 합계가 소수 10자리까지 동일)이 정확히 이런 형태입니다.
- 출력 압축은 `run_results.json` 요약 래퍼로 싸게 구현할 수 있을 것으로 추정합니다.

### Gaps
- sqlfluff를 hook으로 연동한 사례와 수치는 찾지 못했습니다.
- unit test나 contract를 back-pressure로 썼을 때의 효과를 측정한 자료가 없습니다.
- Datafold MCP의 도구 목록은 확인하지 못했습니다.

## Q3. 가드레일

### Takeaway
CLAUDE.md 규칙은 soft 규칙입니다. 팀들은 결정론적 hook(PreToolUse, exit 2)과 DB 측 권한·상한(read-only user, IAM deny, `maximum_bytes_billed`)을 겹쳐서 hard 규칙으로 만듭니다. 대표적인 차단 대상은 `--full-refresh`, `--select` 없는 run, prod 타깃입니다.

### Cited Findings
- Wizard의 안전장치:
  - 셸은 기본이 read-only sandbox입니다.
  - `--full-refresh`와 `git reset --hard`는 항상 승인을 받습니다.
  - validation agent는 범위 확대, 타깃 변경, full refresh를 하지 않습니다.
  - 모드는 Plan / Ask / Auto 3가지입니다.
  - 채팅마다 repo와 웨어하우스를 격리합니다.
- Clarivant(Snowflake, 모델 69개, 9일 프로젝트):
  - "항상 `--select`" 규칙
  - "Never use FLOAT or DOUBLE for financial columns. Always NUMBER(38,9)."
  - revenue mart를 만들기 전에 사람 확인
  - pre-commit hook이 `models/` 안의 DROP/TRUNCATE를 차단
  - PreToolUse hook이 `macros/fiscal/` 편집을 차단
  - 저자 평가: hook은 "run at the OS level and don't forget"
- 실무자 노트: PreToolUse hook으로 prod `--full-refresh`를 exit 2로 차단합니다. Claude Code 밖에서 실행하면 우회된다는 한계가 있습니다. 검색 스니펫 기준이라 확인이 필요합니다. — https://adriennevermorel-astro.pages.dev/articles/claude-hooks-custom-commands-for-analytics-engineers
- Claude Code hook은 exit 2 또는 `{"decision":"block"}`일 때만 차단하고, 다른 exit code는 경고만 남깁니다. — https://code.claude.com/docs/en/hooks-guide
- dbt-bigquery `maximum_bytes_billed`(정수 bytes)를 넘으면 "Query exceeded limit for bytes billed: 1000000000."로 실패하며, 실행 전에 막혀서 과금이 없습니다. 기본값은 무제한이라 target별 상한을 권장합니다(개인 블로그 출처). — https://next.docs.getdbt.com/reference/warehouse-setups/bigquery-setup ; https://adriennevermorel-astro.pages.dev/notes/bigquery-cost-governance-guardrails/
- BigQuery는 `execute_sql`을 deny할 수 있고 에이전트 전용 identity와 Model Armor를 씁니다.
- Toolbox는 `writeMode: blocked`와 `allowedDatasets`를 씁니다.
- ClickHouse는 readonly와 2단계 플래그, 최소 권한 user를 씁니다. 파라미터가 query_log에 남으므로 PII에 주의해야 합니다.

### Inferences
- 권장 스택은 다섯 층입니다.
  1. 에이전트 전용 SA/user: prod는 read-only, dev만 write
  2. DB 상한: `maximum_bytes_billed`, `job_execution_timeout_seconds`, CH `max_execution_time`
  3. MCP write off
  4. PreToolUse hook: `--full-refresh`, `--target prod`, `--select` 누락, `bq query`의 `--dry_run` 누락, DDL/DML 차단. substring 매칭은 우회될 수 있어서 보안 경계가 아니라 실수 방지용입니다.
  5. 핵심 mart와 contract 변경은 사람 승인
- 사용자 CLAUDE.md의 dry-run, full-refresh, read-only 규칙은 지금 soft 규칙입니다. 4번 hook으로 옮기면 hard 규칙이 됩니다.

### Gaps
- `maximum_bytes_billed` 원문을 dbt 공식 configs 페이지에서 직접 인용하지 못했습니다.
- PII 마스킹(policy tag 등)을 에이전트 identity에 적용한 사례는 없었습니다.
- hook 우회를 정량적으로 평가한 자료가 없습니다.

## Q4. 데이터 에이전트용 컨텍스트

### Takeaway
에이전트 정확도는 모델보다 인터페이스에 더 크게 좌우됩니다. 문서를 "읽을 수 있게" 두는 것만으로는 효과가 없고 반드시 읽게 강제해야 합니다. 핵심 지표는 semantic layer로 고정하는 것이 가장 정확하고 쌉니다. 정적 DDL이나 거대한 AGENTS.md보다는 구조화된 메타데이터 도구와 on-demand skill이 낫습니다.

### Cited Findings
- Fivetran 벤치마크(2026-09-24): 인터페이스 5종을 비교했습니다(raw SQL / 문서 available / 문서 required / manifest tools(조회 전 SQL 차단) / Semantic Layer). Haiku 4.5와 Opus 5로 각 3회 실행했습니다. — https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent
  - Haiku에 raw SQL을 주면 "average order total"을 $255.33(정답 $512.03)으로 냈고, 3번 모두 의심 없이 grain을 틀렸습니다.
  - 문서를 required로 하자 Haiku 오답이 0/150이었습니다. optional일 때는 런당 0.09회만 읽었습니다.
  - Opus는 raw SQL에서 정책 해석 차이로 11번 틀렸고, Semantic Layer에서는 0/75였습니다.
  - scoping을 하자 Fable 5 오답률이 7.0%에서 3.3%로 내려갔고, Opus 비용은 절반 이하가 됐습니다.
  - 한계: "why" 추론은 개선되지 않았고, 테스트·contract는 실험하지 않았으며, 데모 데이터입니다.
- Wizard는 dbt Information Schema(manifest·catalog·run_results 위의 DuckDB view)를 조회해 "precise, structured context instead of raw file contents"를 얻습니다.
- dbt-agent-skills는 AE와 semantic layer skill을 Agent Skills 포맷으로 제공합니다. 설치는 Claude Code plugin 또는 `npx skills add dbt-labs/dbt-agent-skills`입니다. dbt는 "there's a ceiling to how big an AGENTS.md can get"이라며, 핵심만 AGENTS.md에 두고 나머지는 skill로 두라고 합니다. — https://docs.getdbt.com/blog/dbt-agent-skills
- M1 Finance: 카탈로그를 통째로 주자 "incorrect queries or invented column names"가 나왔고, Semantic Layer의 metric 목록에서 고르게 바꿨습니다. — https://getdbt.com/blog/m1-finance-ai-self-service-claude-dbt
- Snowflake: repo context는 있는데 account context가 없어서 `order_total` 같은 가짜 컬럼이 나옵니다.
- Clarivant의 CLAUDE.md 구성은 아키텍처 규칙, 하드 리밋, 도메인 컨텍스트, 웨어하우스 제약 네 가지입니다. "MCP는 도구 접근만 주고 도메인 컨텍스트는 안 준다"고 평가했습니다.

### Inferences
- 컨텍스트는 3층으로 나눕니다.
  - (a) 구조 메타데이터: 라이브 도구로 조회
  - (b) 비즈니스 정의: semantic layer와 컬럼 description
  - (c) 팀 규칙·함정: 짧은 CLAUDE.md와 skill
- "읽기 강제"는 PreToolUse hook으로 구현할 수 있을 것으로 추정합니다. 메타데이터 도구를 호출하기 전에는 SQL을 차단하는 방식입니다.
- 카탈로그와 컬럼 문서의 품질이 곧 에이전트 정확도로 이어집니다. 메타데이터 거버넌스 커리어 서사의 근거로 쓸 수 있습니다.

### Gaps
- 공개 dbt 프로젝트의 AGENTS.md 전문 예시는 수집하지 못했습니다.
- dbt Core와 로컬 MetricFlow만으로 비용 대비 효과를 비교한 자료가 없습니다.

## Q5. 사례와 실패 모드

### Takeaway
핵심 위험은 컴파일 에러가 아니라 조용히 틀린 숫자입니다. grain이나 fan-out, 정책 해석 차이, 타입 손실, 잘못된 partition이 원인입니다. 대응은 규칙 문서화, hook, 증거 첨부, 세션 분할입니다.

### Cited Findings
- Clarivant에서 관찰된 실패:
  - window PARTITION BY 안의 매크로 때문에 Q1~Q3 FY26 ARR이 사라졌습니다.
  - multiplier를 엉뚱한 제품군에 적용할 뻔했습니다.
  - correlated subquery가 런타임에 실패했습니다.
  - seed "00123"이 123으로 바뀌었습니다.
  - 기간을 확인하기 전에 PASS를 선언했습니다.
  - 컨텍스트 사용량이 약 60%를 넘자 품질이 떨어졌습니다.
  - 문서화되지 않은 118% 인상이 DB 검증에서야 발견됐습니다.
- Wizard 글이 꼽은 실패 모드는 full-schema 재빌드, silent error, upstream 벤더 DQ, context bloat, 병렬 충돌입니다. 인용: "A run that succeeds with the wrong number is a different story."
- 잘못된 join 이중 집계와 임의 metric 정의 때문에 revenue가 $3.5M 틀렸습니다. 본문은 검증하지 못했습니다. — https://www.getdbt.com/blog/aws-dbt-semantic-layer-ai-agent-revenue-accuracy
- 에이전트 PR의 CI 1회 통과율은 약 90%였고, Wizard+GLM 5.3의 14일 follow-up fix율은 5%였습니다. 벤더 수치이고 정의가 부족합니다.

### Inferences
- 실패 유형과 감지 수단을 짝지으면 다음과 같습니다.

| 실패 유형 | 감지 수단 |
|---|---|
| 가짜 컬럼 | static analysis + 메타데이터 도구 |
| fan-out 이중 집계 | unique 테스트, row count reconciliation, data diff |
| 정책 해석 차이 | semantic metric |
| 타입 손실 | `contract: enforced`, seed `column_types` |
| 기간 누락 | 기간별 count를 증거로 강제 |
| 비용 폭주 | `--defer`, `maximum_bytes_billed`, dry-run hook |

- price-integrity의 "유입 정지 → build 1회 → 스냅샷" 순서(view와 table의 시점 차이)는 skill이나 체크리스트로 하네스에 고정해야 할 지식입니다. 에이전트가 기본적으로 고려하지 않을 가능성이 높다고 추정합니다.

### Gaps
- Locally Optimistic 등 커뮤니티의 Cursor/Codex 독립 사례는 수집하지 못했습니다.
- Kafka/스트리밍(offset, replay)을 에이전트로 다룬 사례가 없습니다.
- 수치 대부분이 벤더 발표이고 독립적으로 재현한 연구가 없습니다.

---
**요약:** 가장 무게 있는 1차 출처는 dbt Wizard Harness 글(2026-10)과 Fivetran 벤치마크(2026-09)입니다. 다만 둘 다 벤더 실험이라 수치는 방향성 참고용입니다. 확인이 필요한 항목은 다섯 가지입니다.
- dbt-mcp 비활성화 env var
- BigQuery MCP의 GA 여부
- Toolbox `maximumBytesBilled` 릴리스 여부
- ClickHouse 도구 이름(`run_query`와 `run_select_query`)
- Vermorel hook 노트 세부 내용
