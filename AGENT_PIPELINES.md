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

