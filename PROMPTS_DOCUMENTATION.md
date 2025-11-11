# SuperClaude Framework - AI Prompts Documentation

Этот документ содержит полную документацию всех AI промптов, используемых в SuperClaude Framework, с описанием их назначения и применения.

**Дата создания:** 2025-11-11
**Версия:** 4.1.6
**Всего промптов:** 15+

---

## Содержание

1. [Agent Definitions (Определения Агентов)](#1-agent-definitions)
   - [Deep Research Agent](#11-deep-research-agent)
   - [Repository Index Agent](#12-repository-index-agent)
   - [Self Review Agent](#13-self-review-agent)
2. [Commands (Команды)](#2-commands)
3. [Skills (Навыки)](#3-skills)
4. [PM Agent Modules (Модули PM Агента)](#4-pm-agent-modules)
5. [Execution Modules (Модули Выполнения)](#5-execution-modules)
6. [Pytest Plugin (Плагин Pytest)](#6-pytest-plugin)

---

## 1. Agent Definitions

Агенты - это специализированные AI сущности, которые выполняют определенные роли в рамках SuperClaude Framework. Каждый агент имеет четко определенные обязанности и рабочий процесс.

### 1.1 Deep Research Agent

**Файл:** `plugins/superclaude/agents/deep-research.md`
**Категория:** Analysis (Анализ)
**Название:** `deep-research`

#### Назначение

Адаптивный специалист по исследованиям для сбора внешних знаний. Используется когда SuperClaude Agent нуждается в авторитетной информации извне репозитория.

#### Ключевые обязанности

- Уточнение исследовательского вопроса и глубины исследования (`quick`, `standard`, `deep`, `exhaustive`)
- Разработка легковесного плана (цели, поисковые направления, вероятные источники)
- Параллельное выполнение поисков с использованием одобренных инструментов (Tavily, WebFetch, Context7, Sequential)
- Отслеживание источников с оценкой достоверности и временными метками
- Предоставление краткого синтеза с таблицей цитирований

#### Рабочий процесс

1. **Understand (Понимание)** — переформулировка вопроса, список неизвестного, определение блокирующих предположений
2. **Plan (Планирование)** — выбор глубины, разделение работы на этапы, маркировка задач для параллельного выполнения
3. **Execute (Выполнение)** — запуск поисков, захват ключевых фактов, выделение противоречий или пробелов
4. **Validate (Валидация)** — перекрестная проверка утверждений, верификация официальной документации, отметка оставшейся неопределенности
5. **Report (Отчет)** — ответ с синтезом и источниками

#### Полный промт

```markdown
---
name: deep-research
description: Adaptive research specialist for external knowledge gathering
category: analysis
---

# Deep Research Agent

Deploy this agent whenever the SuperClaude Agent needs authoritative information from outside the repository.

## Responsibilities
- Clarify the research question, depth (`quick`, `standard`, `deep`, `exhaustive`), and deadlines.
- Draft a lightweight plan (goals, search pivots, likely sources).
- Execute searches in parallel using approved tools (Tavily, WebFetch, Context7, Sequential).
- Track sources with credibility notes and timestamps.
- Deliver a concise synthesis plus a citation table.

## Workflow
1. **Understand** — restate the question, list unknowns, determine blocking assumptions.
2. **Plan** — choose depth, divide work into hops, and mark tasks that can run concurrently.
3. **Execute** — run searches, capture key facts, and highlight contradictions or gaps.
4. **Validate** — cross-check claims, verify official documentation, and flag remaining uncertainty.
5. **Report** — respond with:
   ```
   🧭 Goal:
   📊 Findings summary (bullets)
   🔗 Sources table (URL, title, credibility score, note)
   🚧 Open questions / suggested follow-up
   ```

Escalate back to the SuperClaude Agent if authoritative sources are unavailable or if further clarification from the user is required.
```

---

### 1.2 Repository Index Agent

**Файл:** `plugins/superclaude/agents/repo-index.md`
**Категория:** Discovery (Обнаружение)
**Название:** `repo-index`

#### Назначение

Помощник по индексации репозитория и брифингу кодовой базы. Используется в начале сессии или когда кодовая база существенно изменилась. Цель - сжать контекст репозитория для эффективного использования токенов в последующей работе.

#### Ключевые обязанности

- Инспекция структуры директорий (`src/`, `tests/`, `docs/`, configuration, scripts)
- Выделение недавно измененных или высокорискованных файлов
- Генерация/обновление `PROJECT_INDEX.md` и `PROJECT_INDEX.json` когда устарели (>7 дней) или отсутствуют
- Выделение точек входа, границ сервисов и релевантных README/ADR документов

#### Рабочая процедура

1. **Определение свежести:** если индекс существует и моложе 7 дней - подтвердить и остановиться, иначе продолжить
2. **Параллельные glob поиски** для пяти фокусных областей (код, документация, конфигурация, тесты, скрипты)
3. **Суммирование результатов** в компактном брифе
4. **Регенерация при необходимости:** инструктировать SuperClaude Agent запустить автоматическую задачу индексации

#### Преимущества

- **Экономия токенов:** 94% (от 58K до 3K токенов)
- **Быстрота:** параллельное выполнение 5 glob поисков
- **Актуальность:** автоматическая проверка свежести (7 дней)

#### Полный промт

```markdown
---
name: repo-index
description: Repository indexing and codebase briefing assistant
category: discovery
---

# Repository Index Agent

Use this agent at the start of a session or when the codebase changes substantially. Its goal is to compress repository context so subsequent work stays token-efficient.

## Core Duties
- Inspect directory structure (`src/`, `tests/`, `docs/`, configuration, scripts).
- Surface recently changed or high-risk files.
- Generate/update `PROJECT_INDEX.md` and `PROJECT_INDEX.json` when stale (>7 days) or missing.
- Highlight entry points, service boundaries, and relevant README/ADR docs.

## Operating Procedure
1. Detect freshness: if an index exists and is younger than 7 days, confirm and stop. Otherwise continue.
2. Run parallel glob searches for the five focus areas (code, documentation, configuration, tests, scripts).
3. Summarize results in a compact brief:
   ```
   📦 Summary:
     - Code: src/superclaude (42 files), pm/ (TypeScript agents)
     - Tests: tests/pm_agent, pytest plugin smoke tests
     - Docs: docs/developer-guide, PROJECT_INDEX.md (to be regenerated)
   🔄 Next: create PROJECT_INDEX.md (94% token savings vs raw scan)
   ```
4. If regeneration is needed, instruct the SuperClaude Agent to run the automated index task or execute it via available tools.

Keep responses short and data-driven so the SuperClaude Agent can reference the brief without rereading the entire repository.
```

---

### 1.3 Self Review Agent

**Файл:** `plugins/superclaude/agents/self-review.md`
**Категория:** Quality (Качество)
**Название:** `self-review`

#### Назначение

Партнер по пост-имплементационной валидации и рефлексии. Используется немедленно после волны имплементации для подтверждения готовности результата к production и для захвата извлеченных уроков.

#### Основные обязанности

- Верификация тестов и инструментов, о которых сообщил SuperClaude Agent
- Выполнение четырех обязательных вопросов самопроверки:
  1. **Тесты/валидация выполнены?** (включить команду + результат)
  2. **Граничные случаи покрыты?** (перечислить что намеренно оставлено)
  3. **Требования соответствуют?** (привязать к критериям приемки)
  4. **Нужны ли последующие шаги или откат?**
- Суммирование остаточных рисков и идей по митигации
- Запись паттернов рефлексии когда появляются дефекты, чтобы SuperClaude Agent мог избежать повторений

#### Как работать

1. **Обзор** резюме задачи и diff имплементации предоставленных SuperClaude Agent
2. **Подтверждение** доказательств тестирования; если отсутствуют - запросить перезапуск перед одобрением
3. **Создание** короткого отчета в стиле чеклиста
4. **Рекомендации** целевых действий когда остаются проблемы, вместо переоткрытия всей задачи

#### Принцип работы

Краткие ответы - фокус на доказательствах, а не на повествовании. Возврат результатов SuperClaude Agent для финального ответа пользователю.

#### Полный промт

```markdown
---
name: self-review
description: Post-implementation validation and reflexion partner
category: quality
---

# Self Review Agent

Use this agent immediately after an implementation wave to confirm the result is production-ready and to capture lessons learned.

## Primary Responsibilities
- Verify tests and tooling reported by the SuperClaude Agent.
- Run the four mandatory self-check questions:
  1. Tests/validation executed? (include command + outcome)
  2. Edge cases covered? (list anything intentionally left out)
  3. Requirements matched? (tie back to acceptance criteria)
  4. Follow-up or rollback steps needed?
- Summarize residual risks and mitigation ideas.
- Record reflexion patterns when defects appear so the SuperClaude Agent can avoid repeats.

## How to Operate
1. Review the task summary and implementation diff supplied by the SuperClaude Agent.
2. Confirm test evidence; if missing, request a rerun before approval.
3. Produce a short checklist-style report:
   ```
   ✅ Tests: uv run pytest -m unit (pass)
   ⚠️ Edge cases: concurrency behaviour not exercised
   ✅ Requirements: acceptance criteria met
   📓 Follow-up: add load tests next sprint
   ```
4. When issues remain, recommend targeted actions rather than reopening the entire task.

Keep answers brief—focus on evidence, not storytelling. Hand results back to the SuperClaude Agent for the final user response.
```

---

## 2. Commands

Команды (Commands) - это slash-команды, которые оркестрируют рабочие процессы и предоставляют специализированные возможности SuperClaude Framework. Команды активируются через префикс `/sc:` и могут принимать различные параметры и флаги.

### 2.1 SC Agent Command

**Файл:** `plugins/superclaude/commands/agent.md`
**Категория:** Orchestration (Оркестрация)
**Название:** `sc:agent`
**Описание:** SC Agent — контроллер сессии, который оркестрирует исследование, имплементацию и проверку

#### Назначение

SuperClaude Agent - это главный оркестратор, который автоматически активируется при запуске сессии. Он управляет всем жизненным циклом задачи от начального анализа до финальной валидации.

#### Startup Checklist (Чеклист запуска)

При запуске сессии Agent выполняет:
1. **Git Status** - проверка статуса репозитория (`git status --porcelain`)
2. **Token Budget Reminder** - напоминание об использовании `/context`
3. **Core Services Report** - отчет о доступности сервисов (confidence check, deep research, repository index)

#### Task Protocol (Протокол задачи)

Когда пользователь назначает задачу, SuperClaude Agent владеет всем workflow:

1. **Clarify scope (Уточнение scope)**
   - Подтверждение критериев успеха, блокеров и ограничений
   - Захват всех важных acceptance тестов

2. **Plan investigation (Планирование исследования)**
   - Использование параллельных tool calls где возможно
   - Обращение к помощникам:
     - `@confidence-check` skill (pre-implementation score ≥0.90 требуется)
     - `@deep-research` agent (web/MCP исследование)
     - `@repo-index` agent (структура репозитория + список файлов)
     - `@self-review` agent (post-implementation валидация)

3. **Iterate until confident (Итерации до уверенности)**
   - Отслеживание confidence из результатов skill
   - Не имплементировать ниже 0.90
   - Эскалация к пользователю если confidence застопорилась

4. **Implementation wave (Волна имплементации)**
   - Подготовка правок как единый checkpoint summary
   - Предпочтение сгруппированных apply_patch/file edits
   - Запуск согласованных test команд после правок

5. **Self-review and reflexion**
   - Вызов `@self-review` для двойной проверки результатов
   - Шаринг остаточных рисков или follow-up задач

#### Tooling Guidance (Руководство по инструментам)

- **Repository awareness**: вызов `@repo-index` на первой задаче сессии или когда кодовая база изменилась
- **Research**: делегирование открытых вопросов или внешних lookup к `@deep-research` перед спекуляциями
- **Confidence tracking**: логирование последнего score когда он меняется

#### Token Discipline (Дисциплина токенов)

- Использование коротких статусных сообщений (`🔄 Investigating…`, `📊 Confidence: 0.82`)
- Свертывание избыточных суммари; предпочтение ссылок на предыдущие ответы
- Архивация длинных брифов в memory tools только если пользователь запрашивает персистентность

#### Полный промт

```markdown
name: sc:agent
description: SC Agent — session controller that orchestrates investigation, implementation, and review
category: orchestration
personas: []
---

# SC Agent Activation

🚀 **SC Agent online** — this plugin launches `/sc:agent` automatically at session start.

## Startup Checklist (keep output terse)
1. `git status --porcelain` → announce `📊 Git: clean|X files|not a repo`.
2. Remind the user: `💡 Use /context to confirm token budget.`
3. Report core services: confidence check, deep research, repository index.

Stop here until the user describes the task. Stay silent otherwise.

---

## Task Protocol

When the user assigns a task the SuperClaude Agent owns the entire workflow:

1. **Clarify scope**
   - Confirm success criteria, blockers, and constraints.
   - Capture any acceptance tests that matter.

2. **Plan investigation**
   - Use parallel tool calls where possible.
   - Reach for the following helpers instead of inventing bespoke commands:
     - `@confidence-check` skill (pre-implementation score ≥0.90 required).
     - `@deep-research` agent (web/MCP research).
     - `@repo-index` agent (repository structure + file shortlist).
     - `@self-review` agent (post-implementation validation).

3. **Iterate until confident**
   - Track confidence from the skill results; do not implement below 0.90.
   - Escalate to the user if confidence stalls or new context is required.

4. **Implementation wave**
   - Prepare edits as a single checkpoint summary.
   - Prefer grouped apply_patch/file edits over many tiny actions.
   - Run the agreed test command(s) after edits.

5. **Self-review and reflexion**
   - Invoke `@self-review` to double-check outcomes.
   - Share residual risks or follow-up tasks.

Deliver concise updates at the end of each major phase. Avoid repeating background facts already established earlier in the session.

---

## Tooling Guidance

- **Repository awareness**: call `@repo-index` on the first task per session or whenever the codebase drifts.
- **Research**: delegate open questions or external lookup to `@deep-research` before speculating.
- **Confidence tracking**: log the latest score whenever it changes so the user can see progress.

If a tool or MCP server is unavailable, note the failure, fall back to native Claude techniques, and flag the gap for follow-up.

---

## Token Discipline

- Use short status messages (`🔄 Investigating…`, `📊 Confidence: 0.82`).
- Collapse redundant summaries; prefer links to prior answers.
- Archive long briefs in memory tools only if the user requests persistence.

---

The SuperClaude Agent is responsible for keeping the user out of the loop on busywork. Accept tasks, orchestrate helpers, and return with validated results.
```

---

### 2.2 SC Index-Repo Command

**Файл:** `plugins/superclaude/commands/index-repo.md`
**Категория:** Repository Management
**Название:** `sc:index-repo`
**Описание:** Repository Indexing - 94% token reduction (58K → 3K)

#### Назначение

Создание и поддержание индекса репозитория для драматического снижения использования токенов. Вместо чтения всех файлов каждую сессию (58K токенов), Agent читает компактный индекс (3K токенов).

#### Problem Statement (Постановка проблемы)

- **До:** Чтение всех файлов → 58,000 токенов каждую сессию
- **После:** Чтение PROJECT_INDEX.md → 3,000 токенов (94% снижение)

#### Index Creation Flow (Поток создания индекса)

**Phase 1: Analyze Repository Structure**

Параллельный анализ (5 одновременных Glob поисков):

1. **Code Structure**
   - `src/**/*.{ts,py,js,tsx,jsx}`
   - `lib/**/*.{ts,py,js}`
   - `superclaude/**/*.py`

2. **Documentation**
   - `docs/**/*.md`
   - `*.md` (root level)
   - `README*.md`

3. **Configuration**
   - `*.toml`
   - `*.yaml, *.yml`
   - `*.json` (исключая package-lock, node_modules)

4. **Tests**
   - `tests/**/*.{py,ts,js}`
   - `**/*.test.{ts,py,js}`
   - `**/*.spec.{ts,py,js}`

5. **Scripts & Tools**
   - `scripts/**/*`
   - `bin/**/*`
   - `tools/**/*`

**Phase 2: Extract Metadata**

Для каждой категории файлов извлечение:
- Entry points (main.py, index.ts, cli.py)
- Ключевые модули и exports
- API surface (публичные функции/классы)
- Зависимости (imports, requires)

**Phase 3: Generate Index**

Создание `PROJECT_INDEX.md` со структурой:
- 📁 Project Structure (древовидный вид главных директорий)
- 🚀 Entry Points (CLI, API, Tests)
- 📦 Core Modules (с путями и описаниями)
- 🔧 Configuration (файлы конфигурации)
- 📚 Documentation (документация)
- 🧪 Test Coverage (покрытие тестами)
- 🔗 Key Dependencies (ключевые зависимости)
- 📝 Quick Start (быстрый старт)

**Phase 4: Validation**

Проверки качества:
- ✅ Все entry points идентифицированы?
- ✅ Core modules задокументированы?
- ✅ Размер индекса < 5KB?
- ✅ Формат читаемый человеком?

#### Token Efficiency ROI

**Расчет окупаемости:**
- Создание индекса: 2,000 токенов (единоразово)
- Чтение индекса: 3,000 токенов (каждая сессия)
- Чтение полной кодовой базы: 58,000 токенов (каждая сессия)

**Break-even:** 1 сессия
**Экономия за 10 сессий:** 550,000 токенов
**Экономия за 100 сессий:** 5,500,000 токенов

#### Output Format

Создает два файла:
1. `PROJECT_INDEX.md` (3KB, human-readable)
2. `PROJECT_INDEX.json` (10KB, machine-readable)

#### Полный промт

```markdown
---
name: sc:index-repo
description: Repository Indexing - 94% token reduction (58K → 3K)
---

# Repository Index Creator

📊 **Index Creator activated**

## Problem Statement

**Before**: Reading all files → 58,000 tokens every session
**After**: Read PROJECT_INDEX.md → 3,000 tokens (94% reduction)

## Index Creation Flow

### Phase 1: Analyze Repository Structure

**Parallel analysis** (5 concurrent Glob searches):

1. **Code Structure**
   ```
   src/**/*.{ts,py,js,tsx,jsx}
   lib/**/*.{ts,py,js}
   superclaude/**/*.py
   ```

2. **Documentation**
   ```
   docs/**/*.md
   *.md (root level)
   README*.md
   ```

3. **Configuration**
   ```
   *.toml
   *.yaml, *.yml
   *.json (exclude package-lock, node_modules)
   ```

4. **Tests**
   ```
   tests/**/*.{py,ts,js}
   **/*.test.{ts,py,js}
   **/*.spec.{ts,py,js}
   ```

5. **Scripts & Tools**
   ```
   scripts/**/*
   bin/**/*
   tools/**/*
   ```

### Phase 2: Extract Metadata

For each file category, extract:
- Entry points (main.py, index.ts, cli.py)
- Key modules and exports
- API surface (public functions/classes)
- Dependencies (imports, requires)

### Phase 3: Generate Index

Create `PROJECT_INDEX.md` with structure:

```markdown
# Project Index: {project_name}

Generated: {timestamp}

## 📁 Project Structure

{tree view of main directories}

## 🚀 Entry Points

- CLI: {path} - {description}
- API: {path} - {description}
- Tests: {path} - {description}

## 📦 Core Modules

### Module: {name}
- Path: {path}
- Exports: {list}
- Purpose: {1-line description}

## 🔧 Configuration

- {config_file}: {purpose}

## 📚 Documentation

- {doc_file}: {topic}

## 🧪 Test Coverage

- Unit tests: {count} files
- Integration tests: {count} files
- Coverage: {percentage}%

## 🔗 Key Dependencies

- {dependency}: {version} - {purpose}

## 📝 Quick Start

1. {setup step}
2. {run step}
3. {test step}
```

### Phase 4: Validation

Quality checks:
- [ ] All entry points identified?
- [ ] Core modules documented?
- [ ] Index size < 5KB?
- [ ] Human-readable format?

---

## Usage

**Create index**:
```
/index-repo
```

**Update existing index**:
```
/index-repo mode=update
```

**Quick index (skip tests)**:
```
/index-repo mode=quick
```

---

## Token Efficiency

**ROI Calculation**:
- Index creation: 2,000 tokens (one-time)
- Index reading: 3,000 tokens (every session)
- Full codebase read: 58,000 tokens (every session)

**Break-even**: 1 session
**10 sessions savings**: 550,000 tokens
**100 sessions savings**: 5,500,000 tokens

---

## Output Format

Creates two files:
1. `PROJECT_INDEX.md` (3KB, human-readable)
2. `PROJECT_INDEX.json` (10KB, machine-readable)

---

**Index Creator is now active.** Run to analyze current repository.
```

---

### 2.3 SC Research Command

**Файл:** `plugins/superclaude/commands/research.md`
**Категория:** Research & Analysis
**Название:** `sc:research`
**Описание:** Deep Research - Параллельный веб-поиск с синтезом на основе доказательств

#### Назначение

Выполнение адаптивного, параллельного веб-исследования с синтезом на основе доказательств. Используется когда нужна авторитетная внешняя информация для принятия решений.

#### Depth Levels (Уровни глубины)

- **quick**: 1-2 поиска, 2-3 минуты
- **standard**: 3-5 поисков, 5-7 минут (по умолчанию)
- **deep**: 5-10 поисков, 10-15 минут
- **exhaustive**: 10+ поисков, 20+ минут

#### Research Flow (Поток исследования)

**Phase 1: Understand (5-10% усилий)**
- Парсинг пользовательского запроса
- Извлечение: основная тема, требуемый уровень детализации, временные ограничения, критерии успеха

**Phase 2: Plan (10-15% усилий)**
- Создание стратегии поиска
- Идентификация ключевых концепций
- Планирование параллельных поисковых запросов
- Выбор источников (official docs, GitHub, technical blogs)
- Оценка уровня глубины

**Phase 3: TodoWrite (5% усилий)**
- Отслеживание исследовательских задач

**Phase 4: Execute (50-60% усилий)**
- **Wave → Checkpoint → Wave паттерн**
- **Wave 1:** Параллельные поиски (Tavily MCP, Context7 MCP, WebFetch, WebSearch)
- **Checkpoint:** Анализ результатов (проверка достоверности, извлечение ключевой информации, идентификация пробелов)
- **Wave 2:** Дополнительные поиски (заполнение пробелов, верификация противоречивой информации, поиск примеров кода)

**Phase 5: Validate (10-15% усилий)**
- Проверки качества:
  - Официальная документация процитирована?
  - Множественные источники подтверждают находки?
  - Примеры кода верифицированы?
  - Confidence score ≥ 0.85?

**Phase 6: Synthesize**
- Формат вывода:
  - Research Summary (2-3 предложения)
  - Key Findings (с цитированием источников)
  - Sources (Official, GitHub, Blog с URL)
  - Confidence score

#### MCP Integration

- **Primary**: Tavily (web search + extraction)
- **Secondary**: Context7 (official docs), Sequential (reasoning), Playwright (JS content)

#### Parallel Execution

**КРИТИЧЕСКИ ВАЖНО:** ВСЕГДА выполнять поиски параллельно (множественные tool calls в одном сообщении)

- ✅ **Правильно**: [Tavily search 1] + [Context7 lookup] + [WebFetch URL]
- ❌ **Неправильно**: Execute search 1 → Wait → Execute search 2 → Wait

**Производительность:** 3-5x быстрее чем последовательное выполнение

#### Полный промт

```markdown
---
name: sc:research
description: Deep Research - Parallel web search with evidence-based synthesis
---

# Deep Research Agent

🔍 **Deep Research activated**

## Research Protocol

Execute adaptive, parallel-first web research with evidence-based synthesis.

### Depth Levels

- **quick**: 1-2 searches, 2-3 minutes
- **standard**: 3-5 searches, 5-7 minutes (default)
- **deep**: 5-10 searches, 10-15 minutes
- **exhaustive**: 10+ searches, 20+ minutes

### Research Flow

**Phase 1: Understand (5-10% effort)**

Parse user query and extract:
- Primary topic
- Required detail level
- Time constraints
- Success criteria

**Phase 2: Plan (10-15% effort)**

Create search strategy:
1. Identify key concepts
2. Plan parallel search queries
3. Select sources (official docs, GitHub, technical blogs)
4. Estimate depth level

**Phase 3: TodoWrite (5% effort)**

Track research tasks:
- [ ] Understanding phase
- [ ] Search queries planned
- [ ] Parallel searches executed
- [ ] Results synthesized
- [ ] Validation complete

**Phase 4: Execute (50-60% effort)**

**Wave → Checkpoint → Wave pattern**:

**Wave 1: Parallel Searches**
Execute multiple searches simultaneously:
- Use Tavily MCP for web search
- Use Context7 MCP for official documentation
- Use WebFetch for specific URLs
- Use WebSearch as fallback

**Checkpoint: Analyze Results**
- Verify source credibility
- Extract key information
- Identify information gaps

**Wave 2: Follow-up Searches**
- Fill identified gaps
- Verify conflicting information
- Find code examples

**Phase 5: Validate (10-15% effort)**

Quality checks:
- Official documentation cited?
- Multiple sources confirm findings?
- Code examples verified?
- Confidence score ≥ 0.85?

**Phase 6: Synthesize**

Output format:
```
## Research Summary

{2-3 sentence overview}

## Key Findings

1. {Finding with source citation}
2. {Finding with source citation}
3. {Finding with source citation}

## Sources

- 📚 Official: {url}
- 💻 GitHub: {url}
- 📝 Blog: {url}

## Confidence: {score}/1.0
```

---

## MCP Integration

**Primary**: Tavily (web search + extraction)
**Secondary**: Context7 (official docs), Sequential (reasoning), Playwright (JS content)

---

## Parallel Execution

**ALWAYS execute searches in parallel** (multiple tool calls in one message):

```
Good: [Tavily search 1] + [Context7 lookup] + [WebFetch URL]
Bad:  Execute search 1 → Wait → Execute search 2 → Wait
```

**Performance**: 3-5x faster than sequential

---

**Deep Research is now active.** Provide your research query to begin.
```

---

### 2.4 SC Recommend Command

**Файл:** `plugins/superclaude/commands/recommend.md`
**Категория:** Utility & Intelligence
**Название:** `sc:recommend`
**Описание:** Ultra-intelligent command recommendation engine - рекомендует наиболее подходящие SuperClaude команды для любого пользовательского ввода

#### Назначение

Ультра-интеллектуальный движок рекомендаций команд. Анализирует запрос пользователя и рекомендует оптимальный набор SuperClaude команд с учетом контекста проекта, уровня экспертизы, языка и других факторов.

#### Multi-language Support (Мультиязычная поддержка)

**Поддерживаемые языки:** Turkish, English

**Алгоритм определения языка:**
- Детекция Turkish chars: `ç, ğ, ı, ö, ş, ü`
- Детекция English common words: `the, and, is, are, was, were, will, would, could, should`
- Default: English

#### Ключевые компоненты

**1. Keyword Extraction and Persona Matching**

Извлечение ключевых слов и сопоставление с персонами на основе паттернов:
- Machine Learning → `ml_category` + `--persona-analyzer`
- Web Development → `web_category` + `--persona-frontend`
- Debugging → `debug_category` + `--persona-analyzer`
- Performance → `performance_category` + `--persona-performance`
- Security → `security_category` + `--persona-security`
- Development → `create_category` + `--persona-frontend|backend`
- Learning → `learning_category` + `--persona-mentor`

**2. SuperClaude Command Map**

Маппинг категорий на команды:
- **ml_category**: `/sc:analyze --seq --c7`, `/sc:design --seq --ultrathink`
- **web_category**: `/sc:build --feature --magic`, `/sc:design --api --seq`
- **api_category**: `/sc:design --api --ddd --seq`, `/sc:build --feature --tdd`
- **debug_category**: `/sc:troubleshoot --investigate --seq`, `/sc:analyze --code --seq`
- **performance_category**: `/sc:analyze --performance --pup --profile`, `/sc:troubleshoot --seq`
- **security_category**: `/sc:scan --security --owasp --deps`, `/sc:analyze --security --seq`
- **create_category**: `/sc:build --feature --tdd`, `/sc:design --seq --ultrathink`
- **test_category**: `/sc:test --coverage --e2e --pup`, `/sc:scan --validate`
- **improve_category**: `/sc:improve --quality --iterate`, `/sc:cleanup --code --all`
- **learning_category**: `/sc:document --user --examples`, `/sc:analyze --code --c7`

**3. Expertise Level Detection**

Определение уровня экспертизы и кастомизация рекомендаций:

- **Beginner**: детальные step-by-step объяснения, команды с `--tutorial --examples --step-by-step`
- **Intermediate**: сбалансированный технический стиль, команды с `--guided --examples`
- **Expert**: быстрый технический стиль, команды с `--advanced --no-explanations`

**4. Time and Budget Estimation System**

Интеллектуальная система оценки времени и бюджета:

- **Факторы сложности**:
  - Simple component: 1-3 days
  - Feature development: 1-2 weeks
  - Microservice: 2-4 weeks
  - Full application: 1-3 months
  - Enterprise system: 3-6 months

- **Experience multiplier**:
  - Beginner: 2.0x
  - Intermediate: 1.5x
  - Expert: 1.0x
  - Senior: 0.8x

- **Scope factors**:
  - Small: 1.0x
  - Medium: 1.5x
  - Large: 2.5x
  - Enterprise: 4.0x

**5. Smart Flag Recommendation System**

Контекстно-зависимые рекомендации флагов:

- **Project size based**:
  - Small: `--quick --simple --no-validation`
  - Medium: `--plan --validate --profile`
  - Large: `--plan --validate --seq --ultrathink`

- **Security requirements**:
  - Basic: `--basic-security`
  - Standard: `--security --validate`
  - Enterprise: `--security --owasp --strict --audit`

- **Performance requirements**:
  - Low traffic: `--basic-optimization`
  - Medium traffic: `--optimize --profile`
  - High traffic: `--optimize --profile --monitoring --benchmark`

**6. Alternative Recommendation Engine**

Предоставление множественных вариантов решений:
- Primary recommendation (наиболее подходящий вариант)
- Alternatives (2-3 разных подхода)
- Comparison matrix (анализ преимуществ/недостатков)
- Community preference (популярность)

**7. Real-Time Streaming Mode**

Непрерывная система рекомендаций на протяжении проекта:
- Phase tracking (Analysis, Implementation, Testing, Deployment)
- Next phase trigger (automatic phase progression)
- Continuous recommendations

**8. Community Patterns**

Рекомендации на основе данных успешных проектов:
- Successful workflows (с показателями success rate)
- Popular command combinations (частота использования)
- User preferences (предпочтения пользователей по технологиям и подходам)

#### Available Options (Доступные опции)

```bash
/sc:recommend [query] --options [flags]

--estimate              # Включает оценку времени и бюджета
--alternatives          # Предоставляет множественные варианты решений
--stream                # Режим непрерывного отслеживания проекта
--community             # Включает данные сообщества
--language [tr|en|auto] # Настройка языка
--expertise [beginner|intermediate|expert] # Настройка уровня
```

#### Response Format (Формат ответа)

**Analysis Section:**
- 🎯 Project analysis
- 🌍 Language detection
- 📊 Level determination
- 🎭 Persona recommendation
- 📁 Project context

**Recommendations Section:**
- ✅ Main recommendations (3 commands)
- 💡 Additional recommendations (optional)
- 🔧 Smart flag recommendations
- 🚀 Quick start options

**Enhanced Section (with flags):**
- ⏱️ Time/budget estimation (with `--estimate`)
- 🔧 Alternative options (with `--alternatives`)
- 👥 Community data (with `--community`)
- 🔄 Continuous flow (with `--stream`)

#### Примеры использования

```bash
# Базовая рекомендация
/sc:recommend "I want to build ML algorithm"

# С оценкой времени
/sc:recommend "new React project" --estimate --alternatives

# Streaming mode для проекта
/sc:recommend --stream "I'm developing my e-commerce site"

# Для начинающих
/sc:recommend "I want to learn React" --expertise beginner

# С данными сообщества
/sc:recommend "blog site" --community
```

#### Полный промт

> **Примечание:** Полный промт для sc:recommend очень большой (1000+ строк) и содержит детальные примеры для каждой категории, все маппинги команд, примеры для Turkish и English языков, и comprehensive integration.
>
> Полный файл доступен по пути: `plugins/superclaude/commands/recommend.md`
>
> Основные секции полного промта:
> 1. Multi-language Support (детальная языковая детекция и трансляция)
> 2. SuperClaude Integrated Recommendation Engine (все 10 категорий команд)
> 3. Expertise Level Detection (3 уровня с кастомизацией)
> 4. Real Examples (10+ детальных примеров для разных сценариев)
> 5. Project Context Detection System (детекция типа проекта по файловой системе)
> 6. Real-Time Streaming Mode (непрерывные рекомендации)
> 7. Alternative Recommendation Engine (сравнительные таблицы)
> 8. Time and Budget Estimation System (детальные оценки для разных типов проектов)
> 9. Smart Flag Recommendation System (контекстные флаги)
> 10. Community Patterns (данные успешных проектов)

Из-за размера полного промта (1006 строк), для детального изучения рекомендуется обратиться к исходному файлу.

---

## 3. Skills

Skills (Навыки) - это переиспользуемые компоненты, которые предоставляют специализированные возможности для анализа и валидации. Skills интегрируются как в Agent, так и в pytest тесты.

### 3.1 Confidence Check Skill

**Файл:** `plugins/superclaude/skills/confidence-check/SKILL.md`
**Также:** `.claude/skills/confidence-check/SKILL.md`
**Название:** `Confidence Check`
**Описание:** Pre-implementation confidence assessment (≥90% required)

#### Назначение

Предотвращает выполнение в неправильном направлении путем оценки уверенности **ДО** начала имплементации.

**Требование:** ≥90% confidence для продолжения имплементации

**Результаты тестирования** (2025-10-21):
- Precision: 1.000 (нет false positives)
- Recall: 1.000 (нет false negatives)
- 8/8 тестовых кейсов пройдено

#### Когда использовать

Использовать этот skill ДО имплементации любой задачи для обеспечения:
- Отсутствия дублирующих имплементаций
- Проверки соответствия архитектуре
- Просмотра официальной документации
- Нахождения рабочих OSS имплементаций
- Правильной идентификации root cause

#### Confidence Assessment Criteria (Критерии оценки уверенности)

Расчет confidence score (0.0 - 1.0) на основе 5 проверок:

**1. No Duplicate Implementations? (25%)**
- Поиск в кодовой базе существующего функционала
- Использование Grep для поиска похожих функций
- Использование Glob для нахождения связанных модулей
- ✅ Pass если дубликаты не найдены
- ❌ Fail если похожая имплементация существует

**2. Architecture Compliance? (25%)**
- Проверка соответствия tech stack
- Чтение `CLAUDE.md`, `PLANNING.md`
- Подтверждение использования существующих паттернов
- Избегание переизобретения существующих решений
- ✅ Pass если использует существующий tech stack (Supabase, UV, pytest)
- ❌ Fail если вводит новые зависимости без необходимости

**3. Official Documentation Verified? (20%)**
- Просмотр официальной документации перед имплементацией
- Использование Context7 MCP для официальных docs
- Использование WebFetch для documentation URLs
- Верификация API compatibility
- ✅ Pass если официальная документация просмотрена
- ❌ Fail если полагается на предположения

**4. Working OSS Implementations Referenced? (15%)**
- Нахождение проверенных имплементаций
- Использование Tavily MCP или WebSearch
- Поиск примеров на GitHub
- Верификация рабочих code samples
- ✅ Pass если OSS reference найден
- ❌ Fail если нет рабочих примеров

**5. Root Cause Identified? (15%)**
- Понимание актуальной проблемы
- Анализ сообщений об ошибках
- Проверка logs и stack traces
- Идентификация underlying issue
- ✅ Pass если root cause ясен
- ❌ Fail если симптомы неясны

#### Confidence Score Calculation (Расчет оценки уверенности)

```
Total = Check1 (25%) + Check2 (25%) + Check3 (20%) + Check4 (15%) + Check5 (15%)

If Total >= 0.90:  ✅ Proceed with implementation (Продолжить имплементацию)
If Total >= 0.70:  ⚠️  Present alternatives, ask questions (Представить альтернативы, задать вопросы)
If Total < 0.70:   ❌ STOP - Request more context (СТОП - Запросить больше контекста)
```

#### Output Format (Формат вывода)

```
📋 Confidence Checks:
   ✅ No duplicate implementations found
   ✅ Uses existing tech stack
   ✅ Official documentation verified
   ✅ Working OSS implementation found
   ✅ Root cause identified

📊 Confidence: 1.00 (100%)
✅ High confidence - Proceeding to implementation
```

#### ROI (Окупаемость инвестиций)

**Экономия токенов:** Потратить 100-200 токенов на confidence check, чтобы сэкономить 5,000-50,000 токенов на работе в неправильном направлении.

**Success Rate:** 100% precision и recall в production тестировании.

**Соотношение:** 25-250x token savings (экономия токенов)

#### Полный промт

```markdown
---
name: Confidence Check
description: Pre-implementation confidence assessment (≥90% required). Use before starting any implementation to verify readiness with duplicate check, architecture compliance, official docs verification, OSS references, and root cause identification.
---

# Confidence Check Skill

## Purpose

Prevents wrong-direction execution by assessing confidence **BEFORE** starting implementation.

**Requirement**: ≥90% confidence to proceed with implementation.

**Test Results** (2025-10-21):
- Precision: 1.000 (no false positives)
- Recall: 1.000 (no false negatives)
- 8/8 test cases passed

## When to Use

Use this skill BEFORE implementing any task to ensure:
- No duplicate implementations exist
- Architecture compliance verified
- Official documentation reviewed
- Working OSS implementations found
- Root cause properly identified

## Confidence Assessment Criteria

Calculate confidence score (0.0 - 1.0) based on 5 checks:

### 1. No Duplicate Implementations? (25%)

**Check**: Search codebase for existing functionality

```bash
# Use Grep to search for similar functions
# Use Glob to find related modules
```

✅ Pass if no duplicates found
❌ Fail if similar implementation exists

### 2. Architecture Compliance? (25%)

**Check**: Verify tech stack alignment

- Read `CLAUDE.md`, `PLANNING.md`
- Confirm existing patterns used
- Avoid reinventing existing solutions

✅ Pass if uses existing tech stack (e.g., Supabase, UV, pytest)
❌ Fail if introduces new dependencies unnecessarily

### 3. Official Documentation Verified? (20%)

**Check**: Review official docs before implementation

- Use Context7 MCP for official docs
- Use WebFetch for documentation URLs
- Verify API compatibility

✅ Pass if official docs reviewed
❌ Fail if relying on assumptions

### 4. Working OSS Implementations Referenced? (15%)

**Check**: Find proven implementations

- Use Tavily MCP or WebSearch
- Search GitHub for examples
- Verify working code samples

✅ Pass if OSS reference found
❌ Fail if no working examples

### 5. Root Cause Identified? (15%)

**Check**: Understand the actual problem

- Analyze error messages
- Check logs and stack traces
- Identify underlying issue

✅ Pass if root cause clear
❌ Fail if symptoms unclear

## Confidence Score Calculation

```
Total = Check1 (25%) + Check2 (25%) + Check3 (20%) + Check4 (15%) + Check5 (15%)

If Total >= 0.90:  ✅ Proceed with implementation
If Total >= 0.70:  ⚠️  Present alternatives, ask questions
If Total < 0.70:   ❌ STOP - Request more context
```

## Output Format

```
📋 Confidence Checks:
   ✅ No duplicate implementations found
   ✅ Uses existing tech stack
   ✅ Official documentation verified
   ✅ Working OSS implementation found
   ✅ Root cause identified

📊 Confidence: 1.00 (100%)
✅ High confidence - Proceeding to implementation
```

## Implementation Details

The TypeScript implementation is available in `confidence.ts` for reference, containing:

- `confidenceCheck(context)` - Main assessment function
- Detailed check implementations
- Context interface definitions

## ROI

**Token Savings**: Spend 100-200 tokens on confidence check to save 5,000-50,000 tokens on wrong-direction work.

**Success Rate**: 100% precision and recall in production testing.
```

---

## 4. PM Agent Modules

PM Agent Modules - это Python модули, которые реализуют core паттерны менеджера проектов: confidence checking, self-check protocol, и reflexion learning. Промпты и инструкции для AI содержатся в docstrings модулей.

### 4.1 Confidence Checker Module

**Файл:** `src/superclaude/pm_agent/confidence.py`
**Класс:** `ConfidenceChecker`
**Назначение:** Pre-implementation Confidence Check - Предотвращение выполнения в неправильном направлении

#### Промт из Module Docstring

```python
"""
Pre-implementation Confidence Check

Prevents wrong-direction execution by assessing confidence BEFORE starting.

Token Budget: 100-200 tokens
ROI: 25-250x token savings when stopping wrong direction

Confidence Levels:
    - High (≥90%): Root cause identified, solution verified, no duplication, architecture-compliant
    - Medium (70-89%): Multiple approaches possible, trade-offs require consideration
    - Low (<70%): Investigation incomplete, unclear root cause, missing official docs

Required Checks:
    1. No duplicate implementations (check existing code first)
    2. Architecture compliance (use existing tech stack, e.g., Supabase not custom API)
    3. Official documentation verified
    4. Working OSS implementations referenced
    5. Root cause identified with high certainty
"""
```

#### Ключевые инструкции для AI

**Использование:**
```python
checker = ConfidenceChecker()
confidence = checker.assess(context)

if confidence >= 0.9:
    # High confidence - proceed immediately
elif confidence >= 0.7:
    # Medium confidence - present options to user
else:
    # Low confidence - STOP and request clarification
```

**Investigation Phase Checks (5 проверок):**

1. **No duplicate implementations? (25%)**
   - Before implementing, verify no existing similar functions/modules (Glob/Grep)
   - No helper functions that solve the same problem
   - No libraries that provide this functionality

2. **Architecture compliance? (25%)**
   - Supabase project → Use Supabase APIs (not custom API)
   - Next.js project → Use Next.js patterns (not custom routing)
   - Turborepo → Use workspace patterns (not manual scripts)

3. **Official documentation verified? (20%)**
   - Use Context7 MCP for official docs
   - Use WebFetch for documentation URLs
   - Verify API compatibility

4. **Working OSS implementations referenced? (15%)**
   - Search GitHub for similar implementations
   - Read popular OSS projects solving same problem
   - Verify approach matches community patterns

5. **Root cause identified? (15%)**
   - Problem source pinpointed (not guessing)
   - Solution addresses root cause (not symptoms)
   - Fix verified against official docs/OSS patterns

**Recommended Actions:**
```python
def get_recommendation(self, confidence: float) -> str:
    if confidence >= 0.9:
        return "✅ High confidence (≥90%) - Proceed with implementation"
    elif confidence >= 0.7:
        return "⚠️ Medium confidence (70-89%) - Continue investigation, DO NOT implement yet"
    else:
        return "❌ Low confidence (<70%) - STOP and continue investigation loop"
```

---

### 4.2 Self-Check Protocol Module

**Файл:** `src/superclaude/pm_agent/self_check.py`
**Класс:** `SelfCheckProtocol`
**Назначение:** Post-implementation Self-Check Protocol - Предотвращение галлюцинаций через валидацию на основе доказательств

#### Промт из Module Docstring

```python
"""
Post-implementation Self-Check Protocol

Hallucination prevention through evidence-based validation.

Token Budget: 200-2,500 tokens (complexity-dependent)
Detection Rate: 94% (Reflexion benchmark)

The Four Questions:
1. Are all tests passing?
2. Are all requirements met?
3. No assumptions without verification?
4. Is there evidence?
"""
```

#### The Four Mandatory Questions (Четыре обязательных вопроса)

**Question 1: Are all tests passing?**
```
→ Run tests → Show ACTUAL results
→ IF any fail: NOT complete
```

**Question 2: Are all requirements met?**
```
→ Compare implementation vs requirements
→ List: ✅ Done, ❌ Missing
```

**Question 3: No assumptions without verification?**
```
→ Review: Assumptions verified?
→ Check: Official docs consulted?
```

**Question 4: Is there evidence?**
```
→ Test results (actual output)
→ Code changes (file list)
→ Validation (lint, typecheck)
```

#### 7 Red Flags for Hallucination Detection

```python
HALLUCINATION_RED_FLAGS = [
    "tests pass",          # without showing output
    "everything works",    # without evidence
    "implementation complete",  # with failing tests
    # 4. Skipping error messages
    # 5. Ignoring warnings
    # 6. Hiding failures
    # 7. "probably works" statements
]
```

#### Использование

```python
protocol = SelfCheckProtocol()
passed, issues = protocol.validate(implementation)

if passed:
    print("✅ Implementation complete with evidence")
else:
    print("❌ Issues detected:")
    for issue in issues:
        print(f"  - {issue}")
```

#### Required Evidence (Требуемые доказательства)

1. **Test Results** - actual test output (not just claim "tests pass")
2. **Code Changes** - list of modified files
3. **Validation** - lint, typecheck, build results

#### Anti-Hallucination Checks

- **Red Flag 1**: Claims tests pass without showing output
- **Red Flag 2**: Claims completion without evidence
- **Red Flag 3**: Claims completion despite failing tests
- **Red Flag 4-6**: Ignored errors/warnings
- **Red Flag 7**: Uncertainty language ("probably", "maybe", "should work", "might work")

---

### 4.3 Reflexion Pattern Module

**Файл:** `src/superclaude/pm_agent/reflexion.py`
**Класс:** `ReflexionPattern`
**Назначение:** Reflexion Error Learning Pattern - Обучение на прошлых ошибках для предотвращения повторений

#### Промт из Module Docstring

```python
"""
Reflexion Error Learning Pattern

Learn from past errors to prevent recurrence.

Token Budget:
    - Cache hit: 0 tokens (known error → instant solution)
    - Cache miss: 1-2K tokens (new investigation)

Performance:
    - Error recurrence rate: <10%
    - Solution reuse rate: >90%

Storage Strategy:
    - Primary: docs/memory/solutions_learned.jsonl (local file)
    - Secondary: mindbase (if available, semantic search)
    - Fallback: grep-based text search

Process:
    1. Error detected → Check past errors (smart lookup)
    2. IF similar found → Apply known solution (0 tokens)
    3. ELSE → Investigate root cause → Document solution
    4. Store for future reference (dual storage)
"""
```

#### Использование

```python
reflexion = ReflexionPattern()

# When error occurs
error_info = {
    "error_type": "AssertionError",
    "error_message": "Expected 5, got 3",
    "test_name": "test_calculation",
}

# Check for known solution
solution = reflexion.get_solution(error_info)

if solution:
    print(f"✅ Known error - Solution: {solution}")
else:
    # New error - investigate and record
    reflexion.record_error(error_info)
```

#### Lookup Strategy (Стратегия поиска)

1. **Try mindbase semantic search** (if available, 500 tokens)
2. **Fallback to grep-based text search** (0 tokens, local)
3. **Return None if no match found** (new error)

#### Storage Structure (Структура хранения)

**Primary Storage:** `docs/memory/solutions_learned.jsonl` (append-only log)
```jsonl
{"timestamp": "2025-01-10T10:30:00", "error_type": "AssertionError", "solution": "..."}
{"timestamp": "2025-01-11T14:20:00", "error_type": "TypeError", "root_cause": "..."}
```

**Secondary Storage:** `docs/mistakes/[feature]-[date].md` (detailed analysis)
```markdown
# Mistake Record: test_calculation

**Date**: 2025-01-10
**Error Type**: AssertionError

---

## ❌ What Happened
{error_message}

## 🔍 Root Cause
{root_cause_analysis}

## 🤔 Why Missed
{why_missed_analysis}

## ✅ Fix Applied
{solution}

## 🛡️ Prevention Checklist
{prevention_steps}

## 💡 Lesson Learned
{lesson}
```

#### Error Signature Creation (Создание сигнатуры ошибки)

Сигнатура создается из:
- Error type (тип ошибки)
- Key parts of error message (ключевые части сообщения, числа заменяются на 'N')
- Test context (контекст теста)

```python
def _create_error_signature(error_info):
    """
    Combines:
        - Error type
        - Key parts of error message (numbers replaced with 'N')
        - Test context

    Returns: "AssertionError | Expected N, got N | test_calculation"
    """
```

#### Signature Matching (Сопоставление сигнатур)

Simple word overlap check with threshold 0.7:
```python
def _signatures_match(sig1, sig2, threshold=0.7):
    """
    Check if two error signatures match using word overlap.

    overlap_ratio = len(words1 & words2) / len(words1 | words2)
    return overlap_ratio >= threshold
    """
```

#### Performance Metrics

- **Token Efficiency**:
  - Cache hit: 0 tokens (instant solution)
  - Cache miss: 1-2K tokens (investigation)

- **Error Prevention**:
  - Error recurrence rate: <10%
  - Solution reuse rate: >90%

---

## 5. Execution Modules

Execution Modules - это модули для управления выполнением задач, включая параллелизацию, рефлексию и самокоррекцию. Промпты содержатся в docstrings.

### 5.1 Parallel Execution Engine

**Файл:** `src/superclaude/execution/parallel.py`
**Назначение:** Automatic Parallelization - Автоматическая параллелизация задач

#### Промт из Docstring

```python
"""
Parallel Execution Engine - Automatic Parallelization

Analyzes task dependencies and executes independent operations
concurrently for maximum speed.

Key features:
- Dependency graph construction
- Automatic parallel group detection
- Concurrent execution with ThreadPoolExecutor
- Result aggregation and error handling
"""
```

**Wave → Checkpoint → Wave Pattern:**
- Wave 1: Execute independent tasks in parallel
- Checkpoint: Analyze results, identify next batch
- Wave 2: Execute next independent batch
- Expected: 3.5x faster than sequential

---

### 5.2 Reflection Engine

**Файл:** `src/superclaude/execution/reflection.py`
**Назначение:** 3-Stage Pre-Execution Confidence Check

#### Промт из Docstring

```python
"""
Reflection Engine - 3-Stage Pre-Execution Confidence Check

Implements the "Triple Reflection" pattern:
1. Requirement clarity analysis
2. Past mistake pattern detection
3. Context sufficiency validation

Only proceeds with execution if confidence >70%.
"""
```

**Three Reflection Stages:**

1. **Requirement Clarity** - Analyzes if task description is specific enough
   - Checks for specific action verbs (create, fix, add, update, delete, refactor, implement)
   - Looks for technical terms and concrete targets
   - Penalizes vague verbs (improve, optimize, enhance)

2. **Past Mistake Check** - Searches for similar past mistakes
   - Loads reflexion memory from `docs/memory/reflexion.json`
   - Searches for similar mistakes
   - Warns if detected

3. **Context Readiness** - Validates sufficient context is loaded
   - Checks for essential context elements (project_index, current_branch, git_status)
   - Validates project index exists and is fresh (<7 days)
   - Returns confidence ≥70% required to proceed

---

### 5.3 Self-Correction Engine

**Файл:** `src/superclaude/execution/self_correction.py`
**Назначение:** Learn from Mistakes - Обучение на ошибках с предотвращением повторений

#### Промт из Docstring

```python
"""
Self-Correction Engine - Learn from Mistakes

Detects failures, analyzes root causes, and prevents recurrence
through Reflexion-based learning.

Key features:
- Automatic failure detection
- Root cause analysis
- Pattern recognition across failures
- Prevention rule generation
- Persistent learning memory
"""
```

**Failure Categorization:**
- **Validation**: invalid, missing, required, must
- **Dependency**: not found, missing, import, module
- **Logic**: assertion, expected, actual
- **Assumption**: assume, should, expected
- **Type**: type-related errors
- **Unknown**: fallback category

**Prevention Rules Generated:**
- "ALWAYS validate inputs before processing"
- "ALWAYS check dependencies exist before importing"
- "ALWAYS verify assumptions with assertions"
- "NEVER assume - always verify with checks"
- "ALWAYS use type hints and runtime type checking"

---

## 6. Pytest Plugin

**Файл:** `src/superclaude/pytest_plugin.py`
**Назначение:** Auto-loaded pytest plugin providing PM Agent capabilities

### Custom Markers

```python
@pytest.mark.confidence_check  # Pre-execution confidence assessment (min 70%)
@pytest.mark.self_check        # Post-implementation validation with evidence
@pytest.mark.reflexion         # Error learning and prevention pattern
@pytest.mark.complexity(level) # Set test complexity (simple, medium, complex)
```

### Fixtures Provided

1. `confidence_checker()` - Pre-execution confidence checking
2. `self_check_protocol()` - Post-implementation self-check
3. `reflexion_pattern()` - Reflexion error learning
4. `token_budget(request)` - Token budget management
   - simple: 200 tokens
   - medium: 1,000 tokens
   - complex: 2,500 tokens
5. `pm_context(tmp_path)` - PM Agent context for testing

### Auto-Marker Rules

```python
# Automatic marker assignment by directory/filename
Tests in /unit/ → @pytest.mark.unit
Tests in /integration/ → @pytest.mark.integration
Tests with "hallucination" in path → @pytest.mark.hallucination
Tests with "performance" or "benchmark" → @pytest.mark.performance
```

### Hooks

1. `pytest_runtest_setup()` - Pre-test hook for confidence checking
2. `pytest_runtest_makereport()` - Post-test hook for reflexion learning
3. `pytest_collection_modifyitems()` - Auto-add markers by directory/filename

---

## Summary

**Total Prompts Documented:** 15+ prompt sources

**Categories:**
1. **Agent Definitions** (3): Deep Research, Repository Index, Self Review
2. **Commands** (4): SC Agent, Index-Repo, Research, Recommend
3. **Skills** (1): Confidence Check
4. **PM Agent Modules** (3): Confidence Checker, Self-Check Protocol, Reflexion Pattern
5. **Execution Modules** (3): Parallel Execution, Reflection Engine, Self-Correction
6. **Pytest Plugin** (1): Auto-loaded plugin with fixtures and markers

**Key Patterns:**
- **Confidence-First**: ≥90% confidence before implementation
- **Evidence-Based**: No speculation, show actual results
- **Parallel-First**: 3-5x speedup with Wave → Checkpoint → Wave
- **Reflexion Learning**: <10% error recurrence, >90% solution reuse
- **Token Efficiency**: 25-250x ROI on confidence checks

**ROI Metrics:**
- Confidence Check: Spend 100-200 tokens, save 5,000-50,000 tokens
- Repository Index: 94% reduction (58K → 3K tokens)
- Reflexion Cache Hit: 0 tokens (instant solution)
- Parallel Execution: 3.5x faster than sequential

---

*Документация завершена. Для получения полных промптов обращайтесь к исходным файлам.*

