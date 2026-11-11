# Harness Engineering: Concept, Definition, Origins

> Researched 2026-11-11. Pages read directly (primary): mitchellh.com, martinfowler.com, Anthropic long-running harnesses, LangChain ×2, Latent Space. **openai.com returned 403**, so every OpenAI-post detail comes from secondary summaries (InfoQ, The Neuron, etc.) and is marked as such.

## 1. What is an "agent harness"? Canonical definitions

### Takeaway
The dominant definition works by subtraction: the harness is **everything in an agent except the model**. That covers the system prompt, tools/MCP/skills, sandbox and filesystem, orchestration (loop, subagents, routing), hooks and middleware (compaction, lint checks), and feedback and verification. Böckeler (Thoughtworks) separates two layers:
- the **inner harness** that ships with the agent product
- the **outer or user harness** a team builds around it

### Cited Findings
- **LangChain** (Vivek Trivedy, "The Anatomy of an Agent Harness", 2026-03-10) — https://www.langchain.com/blog/the-anatomy-of-an-agent-harness
  - "A harness is every piece of code, configuration, and execution logic that isn't the model itself." Summary formula: **Agent = Model + Harness**.
  - Also: "If you're not the model, you're the harness." and "The model contains the intelligence and the harness makes that intelligence useful."
  - Components:
    - system prompts
    - tools, skills and MCP servers, with their descriptions
    - bundled infrastructure: filesystem, sandbox, browser
    - orchestration: subagents, handoffs, model routing
    - hooks and middleware: compaction, continuation, lint checks
  - Context management is part of the harness too: compaction, offloading tool output to files, progressive disclosure of skills.
- **LangChain** (2026-02-17): "The goal of a harness is to mold the inherently spiky intelligence of a model for tasks we care about." — https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering
- **Anthropic** (Justin Young, "Effective harnesses for long-running agents", 2025-11-26): no formal definition. It calls the Claude Agent SDK "a powerful, general-purpose agent harness" with tools and context management such as compaction. — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- **Böckeler** ("Harness engineering for coding agent users", martinfowler.com, 2026-04-02) — https://martinfowler.com/articles/harness-engineering.html
  - The term is used for "everything in an AI agent except the model itself". Her focus is the outer harness that users build.
  - **Guides** (feedforward) steer the agent before it acts. **Sensors** (feedback) let it self-correct after it acts.
  - Both can be **computational** (tests, linters, type checkers; deterministic and cheap) or **inferential** (LLM-as-judge or AI review; slower and non-deterministic).
  - The targets they regulate are maintainability, architecture fitness and behaviour.
- **Farrelly** (quoted by Latent Space): a harness is "the layer that connects, protects, and orchestrates components — without doing the work itself." — https://www.latent.space/p/ainews-is-harness-engineering-real (2026-03-05)
- **OpenAI's view, per secondary sources**: the harness is the environment, tooling, checks and feedback loops that let an agent work reliably in a real codebase. — https://www.infoq.com/news/2026/02/openai-harness-engineering-codex ; https://www.turingpost.com/p/bolincodex

### Inferences
- There are two layers.
  - **(a) Product or runtime harness**: the loop, tool execution, compaction and permissions inside Claude Code, Codex or deepagents. LangChain's benchmark work is mostly about this layer.
  - **(b) Project or user harness**: AGENTS.md/CLAUDE.md, a map of the docs, custom linters, structural tests, verification scripts, hooks. Hashimoto and OpenAI mostly mean this layer.
- The five-part list "loop / tools / context / permissions / feedback" appears in no single source. It is a synthesis of the LangChain and Böckeler lists.

### Gaps
- OpenAI's original wording could not be checked (403).

## 2. Who coined or popularized the term, and when?

### Takeaway
The term spread in **February 2026**.
- **Mitchell Hashimoto** used it on **2026-02-05** and said he was adopting a term, not coining one.
- **OpenAI's Ryan Lopopolo** published his post on **2026-02-11**, which took it mainstream.
- LangChain (2026-02-17 and 03-10) and Böckeler (a February memo, the full article 2026-04-02) consolidated it.
- Anthropic had used "harness" for long-running agents since November 2025, but not the compound term.

### Cited Findings
- **Hashimoto, "My AI Adoption Journey", 2026-02-05** — https://mitchellh.com/writing/my-ai-adoption-journey
  - Six steps: Drop the Chatbot → Reproduce Your Own Work → End-of-Day Agents → Outsource the Slam Dunks → **Engineer the Harness** → Always Have an Agent Running.
  - "agents are much more efficient when they produce the right result the first time", so you "give the agent fast, high quality tools to automatically tell it when it is wrong."
  - He says he *adopted* the term, doesn't need to coin one, and would switch if an established term exists.
  - Two forms of the practice:
    - AGENTS.md: "Each line in that file is based on a bad agent behavior, and it almost completely resolved them all."
    - Programmed tools: "scripts to take screenshots, run filtered tests, etc", usually paired with an AGENTS.md update.
  - "whenever I see an agent do a Bad Thing to prevent it from ever doing that bad thing again." He also wants agents to "verify they're doing a Good Thing."
  - The often-quoted line "Anytime you find an agent makes a mistake… never makes that mistake again" comes from search summaries. Its exact wording is unconfirmed.
- **OpenAI, "Harness engineering: leveraging Codex in an agent-first world", Ryan Lopopolo, 2026-02-11.** URL: https://openai.com/index/harness-engineering/ (403). Date and author are confirmed by several secondary sources.
  - Sources: InfoQ 2026-02-21; The Neuron 2026-03-12 (https://www.theneuron.ai/explainer-articles/openais-harness-engineering-playbook-how-to-ship-1m-lines-of-code-without-writing-any/); rywalker.com/research/openai-harness; gu-log.
  - **Reported numbers (all secondary)**:
    - about 1M lines of code, none of it hand-written
    - about 5 months, starting around late August 2025
    - about 1,500 PRs merged
    - team grew from 3 to 7 engineers, averaging about 3.5 PRs per engineer per day
  - **Reported practices (all secondary)**:
    - AGENTS.md is kept to about 100 lines and acts as a map into a structured `docs/` directory. One giant instruction file failed because it crowded out the task context.
    - "From the agent's point of view, anything it can't access in-context while running effectively doesn't exist."
    - Docs are enforced by linters and CI.
    - Layered dependencies Types → Config → Repo → Service → Runtime → UI are checked by structural tests.
    - Codex wrote its own custom ESLint rules.
    - "If you can articulate what it is about the code you don't like, the next step is to write that down."
    - **Garbage collection**: a weekly Friday cleanup of "AI slop" was replaced by recurring agent tasks that open cleanup PRs.
  - **Excluded as unreliable**: an InfoQ quote attributed to Lopopolo ("We built Harness to provide a consistent and reliable way to run large-scale AI workloads…") looks like a mix-up with Harness.io.
- **Near-simultaneous publication**: Hashimoto and OpenAI published six days apart. — Pragmatic Engineer; https://wangtian24.github.io/tsuki-journal/harness/six-weeks-to-consensus
- **Böckeler** also appeared on a Thoughtworks podcast, "What is harness engineering?".
- **Anthropic's earlier usage (2025-11-26)**: an initializer agent, `init.sh`, `claude-progress.txt`, a JSON feature list of 200+ features with a `passes` flag, and git commits.
- **Attribution is disputed** (Hashimoto vs. Viv Trivedy). One source says the term became a standard category in about 7 weeks. — https://www.heyuan110.com/posts/ai/2026-05-08-harness-engineering-window-of-opportunity/

### Inferences
- "Harness" is an old word (eval harness, test harness). What is new is "harness engineering" as the name of a discipline. Safe phrasing: "Hashimoto (Feb 5) and OpenAI (Feb 11, 2026) popularized it almost at the same time; Hashimoto disclaimed coining it."

### Gaps
- No confirmed use of the exact phrase before February 2026.
- The 3→7 engineers and 3.5 PRs/day figures rest on secondary sources only.

## 3. How it differs from prompt engineering and context engineering

### Takeaway
The terms nest inside each other:
- **Prompt engineering** is about the words you send.
- **Context engineering** is about what the model sees at each step.
- **Harness engineering** is about the whole environment and its control loops: what the system prevents, measures and corrects, and how each failure becomes a permanent fix.

The core philosophy is Hashimoto's ratchet: every agent mistake becomes a permanent guide or sensor.

### Cited Findings
- **Böckeler**:
  - "Engineering a user harness for a coding agent is a specific form of context engineering."
  - It is "an ongoing engineering practice, not a one-time configuration."
  - The goal is to get it right the first time and catch problems before a human reviews.
- **LangChain**:
  - "Harnesses today are largely delivery mechanisms for good context engineering."
  - The system prompt, which is where prompt engineering lives, is one component of the harness, and "prompt engineering continues to be valuable today".
  - "The purpose of the harness engineer: prepare and deliver context so agents can autonomously complete work."
- **A secondary framing**: context engineering asks "what should the agent see?"; harness engineering asks "what should the system prevent, measure, and correct?"
- **InfoQ**: lists "context engineering, architectural constraints, and garbage collection" as the parts of a harness, attributed to Fowler (the attribution is unclear).
- **OpenAI on the human role (secondary)**: humans design environments, specify intent and build feedback loops, under the slogan "humans steer, agents execute" (exact wording unconfirmed). — ZenML LLMOps database

### Inferences
- In common usage, harness ⊃ context ⊃ prompt. In Böckeler's taxonomy, though, the user harness sits inside context engineering, so the boundary depends on whose definition you use.
- The real difference is **deterministic enforcement plus feedback**: linters, structural tests, hooks, CI, verification middleware.
- A data analogy: it is the move from documenting rules to dbt tests, contracts and CI that block bad data.

### Gaps
- No major source gives a formal side-by-side taxonomy of the three terms.

## 4. Evidence that harness quality matters as much as the model

### Takeaway
- The strongest primary evidence is LangChain's: with the same model and only the harness changed, **Terminal-Bench 2.0 went from 52.8% to 66.5%**.
- Anthropic found that **infrastructure configuration alone moves Terminal-Bench 2.0 by about 6 points**.
- Counter-evidence from Scale's SWE-Atlas and from METR says that, between mature harnesses on frontier models, the difference is at noise level.

### Cited Findings
- **LangChain deepagents-cli**: model fixed at gpt-5.2-codex, **52.8% → 66.5% (+13.7)**, moving from outside the Top 30 to the Top 5. (2026-02-17)
  - Changes:
    - a build-verify prompt
    - `PreCompletionChecklistMiddleware`
    - `LocalContextMiddleware`
    - testability prompting
    - time-budget warnings
    - `LoopDetectionMiddleware`
    - a "reasoning sandwich" (xhigh → high → xhigh)
    - a trace-analyzer skill
  - Running at xhigh throughout scored 53.9% because of timeouts, versus 63.6% at high.
  - Opus 4.6 scored 59.6% on an earlier version of the harness.
  - "Models are biased towards their first plausible solution."
- **Anthropic, "Quantifying infrastructure noise in agentic coding evals" (~Feb 2026)** — https://www.anthropic.com/engineering/infrastructure-noise
  - A 6-point gap on Terminal-Bench 2.0 between the most- and least-resourced setups (p < 0.01).
  - A 3x resource ceiling cut infrastructure errors from 5.8% to 2.1%, with the score change at noise level (p = 0.40).
  - A smaller effect also showed up on SWE-bench.
  - These numbers come from secondary coverage (Gigazine 2026-02-06), not the primary page.
- **Terminal-Bench 4.0** calibrated its resources using Anthropic's methodology. — tbench.ai
- **Scale SWE-Atlas** (via Latent Space): Opus 4.6 scored about 2.5 points higher in Claude Code than in SWE-Agent, and GPT-5.2 showed the reverse. Latent Space called this "essentially noise within the margin of error".
- **METR** (second-hand): Claude Code and Codex did not beat a basic scaffold.
- **Community result** (unverified, r/LocalLLaMA): adding "verify after every edit" moved Qwen3.5-35B-A3B on SWE-bench Verified Hard from 22% to 37.8%.
- **OpenAI's 1M-LOC experiment** is an anecdote from practice, not a controlled benchmark.

### Inferences
- The claim holds conditionally. It is strong when the starting harness is weak, when the model is small or open-weight, and under benchmark constraints such as timeouts. It is weak between mature harnesses on frontier models.
- Leaderboards are confounded by both harness and infrastructure. The measurement setup is part of the metric's definition, which is itself a data-integrity point.

### Gaps
- No primary comparison table for SWE-bench scaffolds.
- The METR and Scale primary reports were not read.

## 5. Criticisms, debates and limits

### Takeaway
The criticism falls into three groups:
- **"Big Model" / bitter-lesson camp**: scaffolding will be absorbed into the model. Anthropic's Claude Code team and OpenAI's Noam Brown lean this way.
- **"Rebranded good engineering"**: none of the techniques are new.
- **Böckeler's own limits**: specification gaps, unreliable inferential sensors, legacy code, harnesses drifting out of date.

Several pieces call it a "window of opportunity, not a moat".

### Cited Findings
- **Anthropic's Claude Code team** (via Latent Space)
  - Boris Cherny: "the thinnest possible wrapper over the model". The secret sauce is the model, and they rewrite the harness every 3–4 weeks.
  - Cat Wu: "very much the simplest thing I think by design."
- **Noam Brown (OpenAI)**: scaffolds "will also just be replaced by the reasoning models", and complex scaffolds can make results "worse".
- **On the pro-harness side**:
  - Jerry Liu: "the biggest barrier to getting value from AI is your own ability to context and workflow engineer the models."
  - The Latent Space editorial concludes the practice has real value, while noting that both camps have commercial incentives.
- **"Rebranding" criticism**: "simply good engineering practice", "almost no novel techniques" but a stopgap. These are low-authority blogs read from snippets only (BestHub, InnerLoop).
- **"Window of opportunity, not a forever moat"**: the strongest objection is that stronger models absorb the harness. The author is also suspicious of how fast the term spread (7 weeks). (heyuan110, 2026-05-08)
- **Agno**: "Harness engineering vs systems engineering: the mistake killing agentic software". Title only.
- **Böckeler's limits**:
  - How easily a codebase can be harnessed varies. Types, module boundaries and frameworks help; legacy code is the hardest case.
  - "No sensor can ensure correctness" if the spec is unclear.
  - Inferential sensors are non-deterministic.
  - A harness can capture organisational context and accountability only partly.
  - Harness templates drift out of date.
  - Behaviour verification is "not good enough yet".
  - Open questions: whether guides and sensors stay coherent, how to measure coverage, how to resolve signals that conflict.
  - The goal is to spend human effort where it matters, not to eliminate it.
- **LangChain**: changes that overfit to one task cause regressions elsewhere, and each model needs its own harness tuning.
- **Anthropic**: agents declared victory early, marked features done without end-to-end tests and left messy state. The fixes were all in the harness: one feature at a time, a JSON feature list, a progress file, `init.sh`, and the rule "It is unacceptable to remove or edit tests".

### Inferences
- The two sides partly talk past each other. The thin-harness camp means the runtime layer. Hashimoto, OpenAI and Böckeler mean the project layer.
- The project layer encodes the spec and taste of a specific codebase, so it plausibly keeps its value as models improve.

### Gaps
- No direct data from Hacker News threads.
- No quantitative study of the ROI or maintenance cost of a harness.

---
**Reliability notes:**
- (1) None of the OpenAI post's numbers could be checked against the original (403).
- (2) The InfoQ quote attributed to Lopopolo is excluded as a likely Harness.io mix-up.
- (3) The METR, Scale and Qwen numbers are second-hand via Latent Space.
- (4) The exact wording of Hashimoto's "never makes that mistake again" line is unconfirmed.
