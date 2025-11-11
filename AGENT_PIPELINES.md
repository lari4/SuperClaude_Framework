# SuperClaude Framework - Agent Pipelines Documentation

Этот документ описывает все пайплайны (workflows) работы агентов в SuperClaude Framework, включая схемы вызовов промптов, передачу данных и последовательность выполнения.

**Дата создания:** 2025-11-11
**Версия:** 4.1.6

---

## Содержание

1. [Task Execution Pipeline (Основной пайплайн SC Agent)](#1-task-execution-pipeline)
2. [Research Pipeline (Deep Research)](#2-research-pipeline)
3. [Repository Indexing Pipeline](#3-repository-indexing-pipeline)
4. [Confidence Check Pipeline](#4-confidence-check-pipeline)
5. [Self-Check & Validation Pipeline](#5-self-check--validation-pipeline)
6. [Reflexion Learning Pipeline](#6-reflexion-learning-pipeline)
7. [Parallel Execution Pipeline](#7-parallel-execution-pipeline)

---

## 1. Task Execution Pipeline

**Файл:** `plugins/superclaude/commands/agent.md`
**Назначение:** Основной пайплайн выполнения задачи от начала до завершения
**Тип:** Оркестрирующий пайплайн
**Время выполнения:** Зависит от сложности задачи (минуты - часы)

### Схема пайплайна

```
┌─────────────────────────────────────────────────────────────────┐
│                    SESSION START                                 │
│  Prompt: SC Agent Activation (agent.md)                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  STARTUP CHECKLIST                               │
│  1. git status --porcelain                                       │
│     └─> Output: Git status (clean | X files | not a repo)       │
│  2. Remind: /context for token budget                            │
│  3. Report: Core services available                              │
│     - confidence check                                           │
│     - deep research                                              │
│     - repository index                                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  WAIT FOR USER TASK                              │
│  Input: User describes task                                      │
│  Output: Task description stored in context                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              PHASE 1: CLARIFY SCOPE                              │
│  Prompt: Task Protocol Step 1                                    │
│  Actions:                                                        │
│   - Confirm success criteria                                     │
│   - Identify blockers                                            │
│   - Capture constraints                                          │
│   - Capture acceptance tests                                     │
│  Output: Clarified task context                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 2: PLAN INVESTIGATION                              │
│  Prompt: Task Protocol Step 2                                    │
│  Decision tree:                                                  │
│   ┌─> Need repository context? ──> Call @repo-index agent       │
│   ├─> Need external knowledge? ──> Call @deep-research agent    │
│   ├─> Ready to check confidence? -> Call @confidence-check      │
│   └─> Need validation after? ───> Plan @self-review             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│     PHASE 3: ITERATE UNTIL CONFIDENT (Confidence Loop)           │
│  Prompt: Task Protocol Step 3                                    │
│                                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │  Call: @confidence-check skill                 │             │
│  │  Input: {task_description, investigation_data} │             │
│  │  Output: confidence_score (0.0 - 1.0)          │             │
│  └────────────────────────────────────────────────┘             │
│                     │                                            │
│          ┌──────────┼──────────┐                                │
│          ▼          ▼          ▼                                 │
│    confidence   confidence confidence                            │
│      < 0.70     >= 0.70      >= 0.90                             │
│          │        < 0.90        │                                │
│          ▼          │           ▼                                 │
│      ❌ STOP       │       ✅ PROCEED                            │
│      Request       │       to Phase 4                            │
│      more          │                                             │
│      context       ▼                                             │
│          ▲    ⚠️ Present                                         │
│          │    alternatives                                       │
│          │    Ask questions                                      │
│          │         │                                             │
│          └─────────┘                                             │
│         (Loop back to investigation)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ confidence >= 0.90
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 4: IMPLEMENTATION WAVE                             │
│  Prompt: Task Protocol Step 4                                    │
│  Actions:                                                        │
│   1. Prepare edits (single checkpoint summary)                   │
│   2. Group changes (prefer batched apply_patch)                  │
│   3. Apply changes to files                                      │
│   4. Run agreed test command(s)                                  │
│                                                                  │
│  Input: Implementation plan with confidence >= 0.90              │
│  Output: Code changes + test results                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│      PHASE 5: SELF-REVIEW AND REFLEXION                          │
│  Prompt: Task Protocol Step 5                                    │
│                                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │  Call: @self-review agent                      │             │
│  │  Input: {                                      │             │
│  │    task_summary,                               │             │
│  │    implementation_diff,                        │             │
│  │    test_results                                │             │
│  │  }                                             │             │
│  │  Output: validation_report                     │             │
│  └────────────────────────────────────────────────┘             │
│                     │                                            │
│          ┌──────────┴──────────┐                                │
│          ▼                      ▼                                 │
│    Issues found           No issues                              │
│          │                      │                                │
│          ▼                      ▼                                 │
│   Report residual         ✅ COMPLETE                            │
│   risks to user           Share results                          │
│   Recommend                                                      │
│   follow-up                                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TASK COMPLETE                                 │
│  Output: Concise update with results                             │
│  Token Discipline: Short status messages, no redundancy          │
└─────────────────────────────────────────────────────────────────┘
```

### Передача данных между этапами

**1. Session Start → Startup Checklist:**
```
Context = {
  session_id: string,
  timestamp: datetime,
  git_available: boolean
}
```

**2. Startup Checklist → Wait for Task:**
```
SystemState = {
  git_status: "clean" | "X files" | "not a repo",
  confidence_check_available: boolean,
  deep_research_available: boolean,
  repo_index_available: boolean
}
```

**3. User Task → Clarify Scope:**
```
TaskInput = {
  user_description: string,
  context: string
}
```

**4. Clarify Scope → Plan Investigation:**
```
ClarifiedTask = {
  success_criteria: string[],
  blockers: string[],
  constraints: string[],
  acceptance_tests: string[]
}
```

**5. Plan Investigation → Confidence Loop:**
```
InvestigationPlan = {
  requires_repo_index: boolean,
  requires_external_research: boolean,
  investigation_tasks: Task[],
  data_collected: {
    repo_context?: RepoIndex,
    research_results?: ResearchFindings,
    official_docs?: Documentation
  }
}
```

**6. Confidence Loop → Implementation:**
```
ConfidenceAssessment = {
  score: number (0.0 - 1.0),
  checks: {
    no_duplicates: boolean,
    architecture_compliance: boolean,
    official_docs_verified: boolean,
    oss_reference: boolean,
    root_cause_identified: boolean
  },
  recommendation: "proceed" | "investigate" | "stop"
}
```

**7. Implementation → Self-Review:**
```
Implementation = {
  files_changed: string[],
  code_diff: string,
  test_commands_run: string[],
  test_results: {
    passed: boolean,
    output: string,
    failures?: string[]
  }
}
```

**8. Self-Review → Task Complete:**
```
ValidationReport = {
  passed: boolean,
  issues: string[],
  residual_risks: string[],
  follow_up_tasks: string[],
  reflexion_patterns: ReflexionEntry[]
}
```

### Используемые промпты

1. **SC Agent Activation** (`agent.md`) - Session start
2. **Task Protocol Steps 1-5** (`agent.md`) - Main workflow
3. **Confidence Check** (`confidence-check/SKILL.md` или `confidence.py`) - Confidence assessment
4. **Self Review** (`self-review.md`) - Post-implementation validation
5. **Repository Index** (`repo-index.md`) - Optional, for repo context
6. **Deep Research** (`deep-research.md`) - Optional, for external knowledge

### Token Budget

- **Startup:** ~50 tokens
- **Clarify Scope:** 100-200 tokens
- **Plan Investigation:** 200-500 tokens
- **Confidence Loop:** 100-200 tokens per iteration
- **Implementation:** 1,000-10,000 tokens (зависит от сложности)
- **Self-Review:** 200-500 tokens

**Total:** 1,650 - 11,450 tokens (зависит от сложности задачи)

### Условия успеха

- ✅ Confidence score ≥ 0.90 перед имплементацией
- ✅ Все тесты проходят после имплементации
- ✅ Self-review проходит с доказательствами
- ✅ Residual risks документированы

---

## 2. Research Pipeline

**Файл:** `plugins/superclaude/commands/research.md`
**Назначение:** Параллельный веб-поиск с синтезом на основе доказательств
**Тип:** Исследовательский пайплайн
**Время выполнения:** 2-20+ минут (зависит от depth level)

### Схема пайплайна

```
┌─────────────────────────────────────────────────────────────────┐
│                RESEARCH REQUEST                                  │
│  Input: User query + depth level (optional)                      │
│  Prompt: Deep Research Agent (research.md)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 1: UNDERSTAND (5-10% effort)                       │
│  Actions:                                                        │
│   - Parse user query                                             │
│   - Extract: primary topic, detail level, constraints            │
│   - Determine success criteria                                   │
│  Output: Parsed research context                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 2: PLAN (10-15% effort)                            │
│  Actions:                                                        │
│   - Identify key concepts                                        │
│   - Plan parallel search queries                                 │
│   - Select sources (official docs, GitHub, blogs)                │
│   - Estimate depth level:                                        │
│     • quick: 1-2 searches, 2-3 min                               │
│     • standard: 3-5 searches, 5-7 min (default)                  │
│     • deep: 5-10 searches, 10-15 min                             │
│     • exhaustive: 10+ searches, 20+ min                          │
│  Output: Search strategy with parallel queries                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 3: TODOWRITE (5% effort)                           │
│  Create task list:                                               │
│   □ Understanding phase                                          │
│   □ Search queries planned                                       │
│   □ Parallel searches executed                                   │
│   □ Results synthesized                                          │
│   □ Validation complete                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│       PHASE 4: EXECUTE (50-60% effort)                           │
│                                                                  │
│  ┌─────────────────────────────────────────┐                    │
│  │    WAVE 1: PARALLEL SEARCHES            │                    │
│  │  ┌──────────┬──────────┬──────────┐     │                    │
│  │  │ Tavily   │ Context7 │ WebFetch │     │                    │
│  │  │   MCP    │   MCP    │   Tool   │     │                    │
│  │  └──────────┴──────────┴──────────┘     │                    │
│  │  Execute simultaneously (parallel)       │                    │
│  │  Output: Search results 1-N              │                    │
│  └─────────────────────────────────────────┘                    │
│                    │                                             │
│                    ▼                                             │
│  ┌─────────────────────────────────────────┐                    │
│  │    CHECKPOINT: ANALYZE RESULTS          │                    │
│  │   - Verify source credibility           │                    │
│  │   - Extract key information             │                    │
│  │   - Identify information gaps           │                    │
│  │   Output: Analysis + gaps identified    │                    │
│  └─────────────────────────────────────────┘                    │
│                    │                                             │
│                    ▼                                             │
│  ┌─────────────────────────────────────────┐                    │
│  │    WAVE 2: FOLLOW-UP SEARCHES           │                    │
│  │   - Fill identified gaps                │                    │
│  │   - Verify conflicting information      │                    │
│  │   - Find code examples                  │                    │
│  │  Execute in parallel (if multiple)      │                    │
│  │  Output: Additional results             │                    │
│  └─────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│       PHASE 5: VALIDATE (10-15% effort)                          │
│  Quality checks:                                                 │
│   ✓ Official documentation cited?                                │
│   ✓ Multiple sources confirm findings?                           │
│   ✓ Code examples verified?                                      │
│   ✓ Confidence score ≥ 0.85?                                     │
│  Output: Validation report                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              PHASE 6: SYNTHESIZE                                 │
│  Format output:                                                  │
│   ## Research Summary                                            │
│   {2-3 sentence overview}                                        │
│                                                                  │
│   ## Key Findings                                                │
│   1. {Finding with source citation}                              │
│   2. {Finding with source citation}                              │
│   3. {Finding with source citation}                              │
│                                                                  │
│   ## Sources                                                     │
│   - 📚 Official: {url}                                           │
│   - 💻 GitHub: {url}                                             │
│   - 📝 Blog: {url}                                               │
│                                                                  │
│   ## Confidence: {score}/1.0                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Передача данных между этапами

**1. Research Request → Understand:**
```
ResearchInput = {
  query: string,
  depth_level?: "quick" | "standard" | "deep" | "exhaustive",
  time_constraints?: string
}
```

**2. Understand → Plan:**
```
ParsedResearch = {
  primary_topic: string,
  detail_level: string,
  time_constraints?: string,
  success_criteria: string[]
}
```

**3. Plan → Execute:**
```
SearchStrategy = {
  depth_level: "quick" | "standard" | "deep" | "exhaustive",
  parallel_queries: SearchQuery[],
  sources_selected: ("Tavily" | "Context7" | "WebFetch" | "WebSearch")[],
  estimated_time: string
}

SearchQuery = {
  query: string,
  source: string,
  priority: number
}
```

**4. Execute (Wave 1) → Checkpoint:**
```
SearchResults = {
  results: Result[],
  sources: Source[]
}

Result = {
  content: string,
  source: string,
  url: string,
  credibility: number,
  timestamp: string
}
```

**5. Checkpoint → Execute (Wave 2):**
```
AnalysisGaps = {
  gaps_identified: string[],
  follow_up_queries: SearchQuery[],
  conflicting_info: ConflictingInfo[]
}
```

**6. Execute (Wave 2) → Validate:**
```
CompleteResults = {
  initial_results: Result[],
  follow_up_results: Result[],
  total_sources: number
}
```

**7. Validate → Synthesize:**
```
ValidationReport = {
  official_docs_cited: boolean,
  multiple_sources: boolean,
  code_examples_verified: boolean,
  confidence_score: number,
  concerns: string[]
}
```

**8. Synthesize → Output:**
```
ResearchOutput = {
  summary: string,
  key_findings: Finding[],
  sources: Source[],
  confidence: number
}

Finding = {
  text: string,
  source_citation: string,
  evidence: string[]
}
```

### Используемые промпты

1. **Deep Research Agent** (`research.md`) - Main research protocol
2. **Tavily MCP** - Web search with extraction
3. **Context7 MCP** - Official documentation lookup
4. **Sequential MCP** - Reasoning support (optional)

### Token Budget

- **Understand:** 50-100 tokens
- **Plan:** 100-200 tokens
- **TodoWrite:** 50 tokens
- **Execute Wave 1:** 500-2,000 tokens (depends on # searches)
- **Checkpoint:** 200-500 tokens
- **Execute Wave 2:** 300-1,000 tokens
- **Validate:** 100-200 tokens
- **Synthesize:** 300-500 tokens

**Total by depth:**
- **Quick:** 1,600-4,550 tokens
- **Standard:** 2,000-6,000 tokens
- **Deep:** 3,000-10,000 tokens
- **Exhaustive:** 5,000-20,000 tokens

### Performance

- **Parallel vs Sequential:** 3-5x faster
- **Token Efficiency:** MCP servers reduce redundancy
- **Confidence Target:** ≥ 0.85

---

## 3. Repository Indexing Pipeline

**Файл:** `plugins/superclaude/commands/index-repo.md`
**Назначение:** Создание компактного индекса репозитория для 94% token reduction
**Тип:** Оптимизационный пайплайн
**Время выполнения:** 2-5 минут (единоразово)

### Схема пайплайна

```
┌─────────────────────────────────────────────────────────────────┐
│              INDEX-REPO COMMAND                                  │
│  Input: Repository path (default: current directory)             │
│  Prompt: Repository Index Creator (index-repo.md)                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│         PHASE 1: ANALYZE REPOSITORY STRUCTURE                    │
│         (Parallel analysis - 5 concurrent Glob searches)         │
│                                                                  │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐       │
│  │   Code   │   Docs   │  Config  │  Tests   │ Scripts  │       │
│  │Structure │          │          │          │  & Tools │       │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘       │
│       │          │          │          │          │             │
│       ▼          ▼          ▼          ▼          ▼             │
│  src/**/*.   docs/**/*.  *.toml   tests/**/*.  scripts/**/*    │
│  {ts,py,js}  md          *.yaml   {py,ts,js}   bin/**/*        │
│  lib/**/*.   *.md        *.json   **/*.test.*  tools/**/*      │
│  {ts,py,js}  README*.md           **/*.spec.*                  │
│                                                                  │
│  Output: 5 file lists (parallel)                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│            PHASE 2: EXTRACT METADATA                             │
│  For each file category:                                         │
│   - Entry points (main.py, index.ts, cli.py)                    │
│   - Key modules and exports                                      │
│   - API surface (public functions/classes)                       │
│   - Dependencies (imports, requires)                             │
│                                                                  │
│  Output: Metadata dict per category                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│          PHASE 3: GENERATE INDEX                                 │
│  Create PROJECT_INDEX.md with structure:                         │
│   📁 Project Structure (tree view)                               │
│   🚀 Entry Points (CLI, API, Tests)                              │
│   📦 Core Modules (with paths and descriptions)                  │
│   🔧 Configuration (config files)                                │
│   📚 Documentation (docs)                                        │
│   🧪 Test Coverage (unit, integration counts)                    │
│   🔗 Key Dependencies (with versions)                            │
│   📝 Quick Start (setup, run, test steps)                        │
│                                                                  │
│  Also create PROJECT_INDEX.json (machine-readable)               │
│                                                                  │
│  Output: Two files created                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│           PHASE 4: VALIDATION                                    │
│  Quality checks:                                                 │
│   □ All entry points identified?                                 │
│   □ Core modules documented?                                     │
│   □ Index size < 5KB?                                            │
│   □ Human-readable format?                                       │
│                                                                  │
│  Output: Validation report                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 INDEX CREATED                                    │
│  Files:                                                          │
│   - PROJECT_INDEX.md (3KB, human-readable)                       │
│   - PROJECT_INDEX.json (10KB, machine-readable)                 │
│                                                                  │
│  Token Efficiency:                                               │
│   Before: 58,000 tokens (full codebase read)                    │
│   After:  3,000 tokens (read index)                             │
│   Savings: 94% reduction                                         │
└─────────────────────────────────────────────────────────────────┘
```

### Передача данных между этапами

**1. Command → Phase 1:**
```
IndexInput = {
  repo_path: string,
  mode?: "create" | "update" | "quick"
}
```

**2. Phase 1 → Phase 2:**
```
FileStructure = {
  code_files: string[],
  docs_files: string[],
  config_files: string[],
  test_files: string[],
  script_files: string[]
}
```

**3. Phase 2 → Phase 3:**
```
ExtractedMetadata = {
  entry_points: EntryPoint[],
  core_modules: Module[],
  api_surface: API[],
  dependencies: Dependency[]
}

EntryPoint = {
  type: "CLI" | "API" | "Test",
  path: string,
  description: string
}

Module = {
  name: string,
  path: string,
  exports: string[],
  purpose: string
}
```

**4. Phase 3 → Phase 4:**
```
GeneratedIndex = {
  markdown_file: string,
  json_file: string,
  markdown_size: number,
  json_size: number
}
```

**5. Phase 4 → Output:**
```
ValidationResult = {
  all_entry_points_found: boolean,
  core_modules_documented: boolean,
  size_check: boolean,
  human_readable: boolean,
  issues: string[]
}
```

### Используемые промпты

1. **Repository Index Creator** (`index-repo.md`) - Main indexing protocol
2. **Glob searches** (5 parallel) - File discovery

### Token Budget

- **Phase 1 (5 parallel globs):** 200-500 tokens
- **Phase 2 (metadata extraction):** 500-1,000 tokens
- **Phase 3 (index generation):** 800-1,500 tokens
- **Phase 4 (validation):** 100-200 tokens

**Total (one-time):** 1,600-3,200 tokens

### ROI Calculation

**One-time cost:** 2,000 tokens (index creation)
**Per-session cost:**
- Without index: 58,000 tokens (full codebase read)
- With index: 3,000 tokens (index read)
- **Savings per session:** 55,000 tokens (94%)

**Break-even:** 1 session
**10 sessions savings:** 550,000 tokens
**100 sessions savings:** 5,500,000 tokens

---

## 4. Confidence Check Pipeline

**Файл:** `plugins/superclaude/skills/confidence-check/SKILL.md`, `src/superclaude/pm_agent/confidence.py`
**Назначение:** Pre-implementation confidence assessment
**Тип:** Валидационный пайплайн
**Время выполнения:** 1-3 минуты

### Схема пайплайна

```
┌──────────────────────────────────────┐
│     CONFIDENCE CHECK INVOCATION       │
│  Input: task_context                 │
│  Prompt: Confidence Check Skill      │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│   CHECK 1: No Duplicate              │
│   Implementations? (25%)             │
│   - Glob/Grep search codebase        │
│   - Check for similar functions      │
│   Output: duplicates_found (bool)    │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│   CHECK 2: Architecture              │
│   Compliance? (25%)                  │
│   - Read CLAUDE.md, PLANNING.md      │
│   - Verify tech stack alignment      │
│   Output: compliant (bool)           │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│   CHECK 3: Official Docs             │
│   Verified? (20%)                    │
│   - Use Context7 MCP / WebFetch      │
│   - Review official documentation    │
│   Output: docs_verified (bool)       │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│   CHECK 4: OSS Reference             │
│   Found? (15%)                       │
│   - Search GitHub / WebSearch        │
│   - Find working implementations     │
│   Output: oss_found (bool)           │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│   CHECK 5: Root Cause                │
│   Identified? (15%)                  │
│   - Analyze problem source           │
│   - Verify solution addresses cause  │
│   Output: root_cause_clear (bool)    │
└──────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│    CALCULATE CONFIDENCE SCORE        │
│  score = Sum of passed checks        │
│  (weighted by percentages)           │
└──────────────────────────────────────┘
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
    >= 0.90  >= 0.70  < 0.70
        │      < 0.90      │
        ▼        │         ▼
    ✅ PROCEED  │     ❌ STOP
                ▼
         ⚠️ INVESTIGATE
```

**Data Flow:**
- Input: `{task_description, investigation_data}`
- Output: `{score: 0.0-1.0, checks: [], recommendation: string}`

**Token Budget:** 100-200 tokens
**ROI:** 25-250x savings (spend 100-200, save 5,000-50,000)

---

## 5. Self-Check & Validation Pipeline

**Файл:** `plugins/superclaude/agents/self-review.md`, `src/superclaude/pm_agent/self_check.py`
**Назначение:** Post-implementation validation with evidence
**Тип:** Валидационный пайплайн
**Время выполнения:** 2-5 минут

### Схема пайплайна

```
┌────────────────────────────────────────┐
│     SELF-CHECK INVOCATION              │
│  Input: implementation details         │
│  Prompt: Self Review Agent             │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   QUESTION 1: All tests passing?       │
│   - Run tests                          │
│   - Show ACTUAL results                │
│   - IF any fail: NOT complete          │
│   Output: tests_passed + output        │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   QUESTION 2: Requirements met?        │
│   - Compare impl vs requirements       │
│   - List: ✅ Done, ❌ Missing          │
│   Output: requirements_status          │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   QUESTION 3: Assumptions verified?    │
│   - Review assumptions                 │
│   - Check official docs consulted      │
│   Output: assumptions_validated        │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   QUESTION 4: Evidence provided?       │
│   - Test results (actual output)       │
│   - Code changes (file list)           │
│   - Validation (lint, typecheck)       │
│   Output: evidence_complete            │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   DETECT HALLUCINATION RED FLAGS       │
│   7 checks:                            │
│   1. "Tests pass" without output       │
│   2. "Everything works" no evidence    │
│   3. "Complete" with failing tests     │
│   4-6. Skipping errors/warnings        │
│   7. Uncertainty language              │
│   Output: hallucinations_detected[]    │
└────────────────────────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
    Issues found      No issues
          │                 │
          ▼                 ▼
    Report issues    ✅ COMPLETE
    + follow-up      Share results
```

**Data Flow:**
- Input: `{task_summary, implementation_diff, test_results}`
- Output: `{passed: bool, issues: string[], residual_risks: string[]}`

**Token Budget:** 200-500 tokens
**Detection Rate:** 94% (Reflexion benchmark)

---

## 6. Reflexion Learning Pipeline

**Файл:** `src/superclaude/pm_agent/reflexion.py`, `src/superclaude/execution/self_correction.py`
**Назначение:** Error learning and prevention
**Тип:** Обучающий пайплайн
**Время выполнения:** <1 минута (cache hit), 2-5 минут (cache miss)

### Схема пайплайна

```
┌────────────────────────────────────────┐
│        ERROR DETECTED                  │
│  Input: error_info                     │
│  Prompt: Reflexion Pattern             │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   CREATE ERROR SIGNATURE               │
│   Combine:                             │
│   - Error type                         │
│   - Key message parts (nums → N)       │
│   - Test context                       │
│   Output: error_signature (string)     │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   SEARCH FOR KNOWN SOLUTION            │
│                                        │
│   ┌─────────────────────────┐         │
│   │ 1. Try Mindbase         │         │
│   │    (semantic search)    │         │
│   │    Token cost: 500      │         │
│   └─────────────────────────┘         │
│            │ not found                │
│            ▼                           │
│   ┌─────────────────────────┐         │
│   │ 2. Search local JSONL   │         │
│   │    (grep-based)         │         │
│   │    Token cost: 0        │         │
│   └─────────────────────────┘         │
│            │                           │
└────────────┼────────────────────────────┘
             │
    ┌────────┴────────┐
    ▼                 ▼
  Found           Not found
    │                 │
    ▼                 ▼
┌──────────┐    ┌──────────────┐
│  APPLY   │    │  INVESTIGATE │
│  KNOWN   │    │  ROOT CAUSE  │
│ SOLUTION │    │              │
│          │    │  1. Analyze  │
│ Token:   │    │  2. Identify │
│   0      │    │     category │
│          │    │  3. Generate │
│          │    │     prevention│
│          │    │                │
│          │    │  Token: 1-2K │
└──────────┘    └──────────────┘
    │                 │
    │                 ▼
    │           ┌──────────────┐
    │           │   RECORD     │
    │           │   SOLUTION   │
    │           │              │
    │           │  Store to:   │
    │           │  1. solutions│
    │           │     .jsonl   │
    │           │  2. mistakes/│
    │           │     .md      │
    │           └──────────────┘
    │                 │
    └─────────┬───────┘
              ▼
      ✅ ERROR RESOLVED
```

**Data Flow:**
- Input: `{error_type, error_message, test_name, traceback}`
- Output: `{solution, root_cause, prevention, timestamp}` or null

**Storage:**
- Primary: `docs/memory/solutions_learned.jsonl`
- Secondary: `docs/mistakes/[feature]-[date].md`

**Token Budget:**
- Cache hit: 0 tokens (instant)
- Cache miss: 1,000-2,000 tokens

**Performance:**
- Error recurrence: <10%
- Solution reuse: >90%

---

## 7. Parallel Execution Pipeline

**Файл:** `src/superclaude/execution/parallel.py`
**Назначение:** Automatic task parallelization
**Тип:** Оптимизационный пайплайн
**Время выполнения:** Зависит от задач (ожидаемо 3.5x быстрее sequential)

### Схема пайплайна

```
┌────────────────────────────────────────┐
│     PARALLEL EXECUTION REQUEST         │
│  Input: task_list                      │
│  Prompt: Parallel Executor             │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   BUILD DEPENDENCY GRAPH               │
│   - Analyze task dependencies          │
│   - Create directed acyclic graph      │
│   - Identify independent tasks         │
│   Output: dependency_graph             │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   GROUP TASKS BY WAVE                  │
│   Wave 1: Tasks with no dependencies   │
│   Wave 2: Tasks depending on Wave 1    │
│   Wave N: Tasks depending on Wave N-1  │
│   Output: waves[]                      │
└────────────────────────────────────────┘
                   │
                   ▼
        ┌──────────────────┐
        │   FOR EACH WAVE  │
        └──────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   EXECUTE WAVE TASKS IN PARALLEL       │
│                                        │
│   ┌──────────┬──────────┬──────────┐  │
│   │  Task 1  │  Task 2  │  Task 3  │  │
│   │  (Thread)│ (Thread) │ (Thread) │  │
│   └──────────┴──────────┴──────────┘  │
│                                        │
│   Execute simultaneously via           │
│   ThreadPoolExecutor                   │
│                                        │
│   Wait for all to complete            │
│   Output: wave_results                 │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│   CHECKPOINT: AGGREGATE RESULTS        │
│   - Collect all results                │
│   - Check for errors                   │
│   - Update completed_tasks set         │
│   - Prepare next wave inputs           │
│   Output: aggregated_results           │
└────────────────────────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
    More waves?         All done
          │                 │
          │ Yes             │
          └─────────────────┤
                   │        │
                   ▼        ▼
              (Loop back)  ✅ COMPLETE
              to wave      Return all
              execution    results
```

**Example - File Operations:**
```
Wave 1 (Parallel):
  - Read file1.py
  - Read file2.py
  - Read file3.py

Checkpoint:
  - Analyze all file contents
  - Plan edits for each file

Wave 2 (Parallel):
  - Edit file1.py
  - Edit file2.py
  - Edit file3.py

Result: 3.5x faster than sequential (read→edit→read→edit→read→edit)
```

**Data Flow:**
- Input: `{tasks: Task[], dependencies: TaskDependency[]}`
- Output: `{results: Result[], execution_time: number, speedup: number}`

**Token Budget:** Depends on tasks (parallelization itself adds minimal overhead)

**Performance:**
- **Expected speedup:** 3.5x vs sequential
- **Overhead:** <5% for dependency analysis

---

## Summary

**Total Pipelines Documented:** 7

1. **Task Execution Pipeline** - Main SC Agent workflow (5 phases)
2. **Research Pipeline** - Parallel web search (6 phases, Wave→Checkpoint→Wave)
3. **Repository Indexing Pipeline** - 94% token reduction (4 phases)
4. **Confidence Check Pipeline** - Pre-implementation validation (5 checks)
5. **Self-Check & Validation Pipeline** - Post-implementation evidence (4 questions + hallucination detection)
6. **Reflexion Learning Pipeline** - Error learning (<10% recurrence)
7. **Parallel Execution Pipeline** - Automatic parallelization (3.5x speedup)

**Key Patterns:**

- **Wave → Checkpoint → Wave:** Research, Parallel Execution
- **Confidence-First:** Task Execution, Confidence Check (≥90%)
- **Evidence-Based:** Self-Check, Validation (no speculation)
- **Learning-Based:** Reflexion, Self-Correction (<10% recurrence)
- **Parallel-First:** Research (3-5x faster), Parallel Execution (3.5x faster)

**Token Efficiency Summary:**

| Pipeline | Token Cost | ROI/Benefit |
|---|---|---|
| Task Execution | 1,650-11,450 | Complete workflow |
| Research | 1,600-20,000 | Evidence-based findings |
| Repository Index | 1,600-3,200 (one-time) | 94% reduction per session |
| Confidence Check | 100-200 | 25-250x savings |
| Self-Check | 200-500 | 94% detection rate |
| Reflexion (hit) | 0 | Instant solution |
| Reflexion (miss) | 1,000-2,000 | <10% recurrence |
| Parallel Execution | Minimal overhead | 3.5x speedup |

---

*Документация пайплайнов завершена. Все схемы, передачи данных и промпты задокументированы.*

