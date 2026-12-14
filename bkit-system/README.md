# bkit System Architecture

> Architecture guide documenting bkit plugin's internal structure and trigger system — **v2.1.13 GA (Sprint Management major feature + tech debt cleanup on top of v2.1.11 4 Sprints × 20 FRs Integrated Enhancement; v2.1.12 hotfix between)**.
>
> **Version history is maintained in a single source of truth**: see [CHANGELOG.md](../CHANGELOG.md) for the full release history (v1.0.0 → v2.1.13).
>
> Post-v2.1.13 maintenance releases (v2.1.14 → v2.1.42, latest: v2.1.42 — the design system skill and template pin shadcn to 4.23.0. v2.1.41 — PDCA state release: each PDCA state value now has one writer, and Stop moves a phase only on a measured verdict. matchRate had no automatic writer and depended on the model copying a number by hand; SubagentStop now parses the gap-detector report strictly (one `Analysis Target` line, one `Overall Match Rate` row, 0-100) or writes nothing, and metric M1 mirrors `status.matchRate`. Stop stopped firing plan/design/do/report events every turn; check and qa move on the gate, act moves to qa only on a pending QA retry and back to check only after gap-detector re-measures, because a subagent cannot start another agent and `pdca-iterator`'s own re-run never happened. Four Stop handlers that returned on their first line whenever `unified-stop` loaded them were removed (scripts 63 → 59), with seven helpers only they called and `lib/pdca/circuit-breaker.js`. The release also ships the #161 heredoc guard fix and the #162 subagent re-wake fix. Previous v2.1.40 — method release: three methods adapted from gstack (MIT) into components that already shipped, so no skill, agent, hook or gate was added and the counts hold at 44 skills / 34 agents / 2 commands. `/plan-plus` gained a Phase 1.5 Premise Challenge that asks up to four forcing questions (demand, status quo, smallest useful version, cost of inaction) and closes on premises the user confirms, a Phase 3 scope mode chosen before the YAGNI review, and a Phase 4 failure map that forces every new entry point to declare what the user sees when it fails. `qa-lead` maps changed files to the pages they serve and tests those first, then walks each one exploratorily — forms, empty and error states, navigation — reading the console after every action rather than once per page, and summarizes the result as a weighted 0-100 Health Score that is reported next to the gate metrics but does not decide anything: `GATE_DEFINITIONS.qa` still owns the verdict, so nothing that passed at v2.1.39 fails at v2.1.40. `security-architect` gained an ordered audit procedure and an evidence bar — a finding is *supported* only with an attacker-controlled entry point, a path across a boundary, a concrete impact, and a check that existing protections do not already stop it; anything less is reported as *unconfirmed*, and every report opens with its own coverage. Previous v2.1.39 — status continuity release: a finished PDCA phase that `/pdca status` could not see. Six Stop handlers passed an `agentOutput` field nothing read, so the feature resolved to an empty `primaryFeature` and the phase was never recorded; `plan-plus-stop` also scanned the hook envelope, which never carries the assistant text. The phase is now also derivable from the documents on disk, so a lost write no longer empties the progress surface. `hooks.json` dropped a `$schema` key whose URL 404s and which Claude Code ≤2.1.268 reported as unknown once per session. Previous v2.1.38 — QA measurement release: the QA phase had been reporting success while producing nothing the quality gate could read. Six Stop handlers never saw their hook payload at all — `unified-stop` reads stdin with a reader that destroys it (deliberately, issue #139) and then dispatches handlers with `require()` in the same process, so the parent saw the payload and every child saw `{}`; the payload is now handed on, and handlers resolve it to the assistant's reported text instead of regexing the hook envelope or their own guidance string. The `qa` gate had required `qaCriticalCount === 0` since v2.1.1 with no metric ID producing that name, so it could never return `pass` and QA could not advance to Report regardless of test results — M16 supplies the metric and the gate is unchanged. Chrome MCP detection read `MCP_SERVERS`, which Claude Code does not set, so L3-L5 browser tests were skipped on 100% of runs while the docs described that skip as normal fallback. `act → qa` (QA_RETRY) was defined and never emitted, and its retry counter never advanced, so the escape hatch from the qa ↔ act loop could not fire. An unmeasured match rate defaulted to 0, which `isMeasured()` accepts as real, turning a parse failure into a recorded regression. Previous v2.1.37 — permission-mode awareness + the Claude Code v2.1.228–v2.1.232 response (Breaking 0, 171 consecutive compatible; fork mode is on by default from v2.1.232 and a subagent reports back on a later turn, so sprint gates report "not measured" rather than a score). The permission-mode half: Claude Code sends `permission_mode` on every hook event and bkit read it in zero places, so a session started with `--dangerously-skip-permissions` was interrupted exactly as often as one that had asked to be. A confirmation is only worth raising where someone can answer it, and in an unattended run nobody can — the agent stalls rather than fails. bkit now stands its ask tier down in `bypassPermissions`, `dontAsk` and `acceptEdits`; `critical` refusals and the user's own written directives hold in every mode, measured across 7 modes x 21 commands with every negative control intact. Five defects in the same code path shipped with it, including a regression guard that had never fired since v2.1.10 because it read a payload field Claude Code does not send, and a `grep` for a dangerous string being graded as performing one. 148 test files that ran in neither the local runner nor CI were adopted. Previous v2.1.36 — guardrail precision release: every Destructive Detector rule is written as one command's shape but was matched against the whole input, so `.*` ran past `&&`, `;` and newlines and tokens belonging to other commands in a chain were read as operands of the dangerous one. Rules are now matched per command segment. That closed 12 measured false positives down to 1 (an intended grading change: a scoped find-delete asks instead of denying, matching G-001) and, from the same root cause in the other direction, three false negatives — `chmod 777 / ; ls` had been detected by nothing at all. Reported by external dogfooder @Sinclair-Seo (issue #148) with a reproduction harness whose negative controls caught a regression introduced while fixing it. ADR 0016 records that guardrail rules are immutable at runtime, deliberately, and the refusal message now says so instead of pointing at a bkit.config.json setting the module never read. Config drift closed in both directions: five getConfig() paths that never resolved down to one (verified benign), and 27 keys read by nobody down to 13, each documented in the file with its reason. Previous v2.1.35 was a correction release: bkit's hooks were measured firing normally inside a git worktree, retiring an advisory that had told users otherwise and cited a closed-as-not-planned issue; a subdirectory of a plain checkout is no longer misread as a worktree (git reports `--git-dir` absolute and `--git-common-dir` relative to CWD, and the old code resolved both against toplevel); every shipped `child_process` call now passes argv rather than a shell string, enforced by contract. Previous v2.1.34 was a reachability release: hook events 22 → 21 after FileChanged was retired for never having fired; hook timeouts corrected from milliseconds to seconds (issue #139 root cause); `once` removed; Edit paths covered; host-integration tests now prove dispatch. Previous v2.1.33 was an enforcement release: defenses that detected correctly but never acted now act; CI can fail again; bkit no longer names your session. Previous: CC v2.1.219/220 compatibility: Claude Code v2.1.219 reversed v2.1.217 and made subagents spawn nested subagents at depth 3 by default, so the main turn now ends while subagents are still alive. Stop-family roster cleanup is gated on the `background_tasks` payload field, roster rows key on CC's per-instance `agent_id` instead of a display name, teammate models resolve from agent frontmatter rather than defaulting every row to `sonnet`, and roster writes are serialised under a file lock. SessionStart CC-version detection is repaired — a 200 ms budget could never beat a ~305 ms native-binary spawn and the failure was cached as valid for an hour, so the version advisory had never rendered; a `~/.local/bin/claude` symlink read now resolves it in 0 ms. Recommended Claude Code runtime bumped to v2.1.220) are tracked in CHANGELOG.md; the component counts below reflect the current tree.
>
> Current release highlights (v2.1.13 over v2.1.12):
> - **Sprint Management (NEW v2.1.13 GA)**: 8-phase meta-container (`prd → plan → design → do → iterate → qa → report → archived`) — 16 sub-actions, 4 Auto-Pause Triggers (QUALITY_GATE_FAIL/ITERATION_EXHAUSTED/BUDGET_EXCEEDED/PHASE_TIMEOUT), Trust Level scope L0-L4 via `SPRINT_AUTORUN_SCOPE`, 7-Layer S1 dataFlowIntegrity QA, 4 sprint agents, 1 skill, 7 templates, 13 application-layer modules, 9 infrastructure adapters, 3 MCP tools, 1 L3 contract test (8 SC-01~08), 2 Korean guides, 2 ADRs (0006 + 0007)
> - **Tech Debt Cleanup**: net −2,333 LOC removed (7 legacy `templates/infra/*` removed)
> - **4 Sprints × 20 FRs** (v2.1.11 foundation): α Onboarding Revolution, β Discoverability, γ Trust Foundation, δ Port + Governance
> - **Clean Architecture 4-Layer with 7 Port↔Adapter pairs**: Domain (ports 7 + guards 4 + rules) / Application (cc-regression + pdca + pdca-lifecycle + **sprint-lifecycle** v2.1.13 + team) / Infrastructure (cc-bridge + telemetry + docs-code-scanner + mcp-port-registry + mcp-test-harness + cc-version-checker + branding + **sprint** v2.1.13) / Presentation (hooks + scripts)
> - **Defense-in-Depth 4-Layer**: CC Built-in → bkit PreToolUse → audit-logger sanitizer → Token Ledger NDJSON
> - **Invocation Contract L1~L5**: 226 CI-gated assertions + L2 smoke + L3 MCP stdio + L5 E2E shell + 8 v2.1.13 contract SC-01~08
> - **3-Layer Orchestration**: `lib/orchestrator/` 5 modules (intent-router + next-action-engine + team-protocol + workflow-state-machine + index) — v2.1.13 extended with sprint phase transition routing
> - **Guard Registry 21**: `lib/cc-regression/registry.js` with `expectedFix` auto-release via `lifecycle.reconcile()`
> - **BKIT_VERSION 5-location invariant**: `bkit.config.json` single SoT → `plugin.json` + `hooks.json` + `session-start.js` + `README.md` + `CHANGELOG.md` (F9-120 closure 9-streak PASS)
> - **One-Liner SSoT 5/5 (v2.1.11 α2)**: `lib/infra/branding.js` → `plugin.json` + `README.md` + `README-FULL.md` + `session-context.js` + `CHANGELOG.md`
> - **Quality Gates M1-M10 (v2.1.11 δ2)** + **Sprint S1 (v2.1.13)**: catalog `docs/reference/quality-gates-m1-m10.md` + invariant `scripts/check-quality-gates-m1-m10.js`
> - **i18n (v2.1.11 β3/β6)**: `lib/i18n/translator.js` + `detector.js` (KO/EN full + 6-lang fallback)
> - **Docs=Code CI**: `scripts/docs-code-sync.js` — counts (44 Skills · 34 Agents · 21:24 Hooks · 19 MCP Tools · 190 Lib · 61 Scripts) + 5-location version + One-Liner invariant, 0 drift enforced
> - **ACTION_TYPES 20** (v2.1.13: +sprint_paused/sprint_resumed/master_plan_created/task_created) + **CATEGORIES 11** (+sprint)

## Purpose of This Document

1. **Predictability**: Understand what features trigger based on user actions
2. **Testability**: Verify expected behavior per scenario
3. **Contributor Guide**: Understand relationships when adding new features

## Quick Links

- [[_GRAPH-INDEX]] - Obsidian graph hub (visualize all relationships)
- [[philosophy/core-mission]] - Core mission & 3 philosophies
- [[philosophy/context-engineering]] - Context Engineering principles ⭐ NEW
- [[triggers/trigger-matrix]] - Trigger matrix (core reference)
- [[scenarios/scenario-write-code]] - Code write flow

## Context Engineering Overview (v1.4.1)

bkit is a practical implementation of **Context Engineering**. Context Engineering is the discipline of optimally curating context tokens for LLM reasoning.

```
┌─────────────────────────────────────────────────────────────────┐
│              bkit Context Engineering Architecture              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Domain Knowledge │  │ Behavioral Rules │  │ State Mgmt   │  │
│  │    (44 Skills)   │  │   (34 Agents)    │  │(22 subdirs)  │  │
│  │                  │  │                  │  │              │  │
│  │ • 9-Phase Guide  │  │ • Role Def.      │  │ • PDCA v2.0  │  │
│  │ • 3 Levels       │  │ • Constraints    │  │ • Multi-Feat │  │
│  │ • 8 Languages    │  │ • Few-shot       │  │ • Caching    │  │
│  └────────┬─────────┘  └────────┬─────────┘  └──────┬───────┘  │
│           │                     │                    │          │
│           └─────────────────────┼────────────────────┘          │
│                                 ▼                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                Unified Hook System (v1.4.4)               │  │
│  │  L1: hooks.json (21 events - all hooks centralized)      │  │
│  │  L2: Unified Scripts (stop, bash-pre, write-post, etc.)  │  │
│  │  L3: Agent Frontmatter (constraints only)                │  │
│  │  L4: Description Triggers (keyword matching)             │  │
│  │  L5: Scripts (43 Node.js modules)                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                 │                               │
│                                 ▼                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │         Dynamic Context Injection                         │  │
│  │  • Task Size → PDCA Level                                │  │
│  │  • User Intent → Agent/Skill Auto-Trigger                │  │
│  │  • Ambiguity Score → Clarifying Questions                │  │
│  │  • Match Rate → Check-Act Iteration                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Core Context Engineering Patterns

| Pattern | Implementation | Purpose |
|---------|----------------|---------|
| **Role Definition** | Agent frontmatter | Specify expertise, responsibility scope, level |
| **Structured Instructions** | Skill SKILL.md | Structure knowledge with checklists, tables, diagrams |
| **Few-shot Examples** | Agent/Skill prompts | Code patterns, output templates, conversation examples |
| **Constraint Specification** | Hook + Permission Mode | Tool restrictions, score thresholds, workflow rules |
| **State Injection** | SessionStart + Scripts | PDCA state, feature context, iteration counters |
| **Adaptive Guidance** | `lib/pdca/`, `lib/intent/` | Level-based branching, language-specific triggers, ambiguity handling |

Details: [[philosophy/context-engineering]]

## v1.4.7 Architecture

### Component Diagram (6-Layer)

```mermaid
flowchart TB
    subgraph UserLayer["User Request"]
        UR[User Input]
    end

    subgraph SkillLayer["Skill Layer"]
        PDCA["/pdca"]
        ENT["/enterprise"]
        P8["/phase-8-review"]
    end

    subgraph Orchestrator["skill-orchestrator.js"]
        GAA["getAgentForAction()"]
    end

    subgraph AgentLayer["Agent Layer (11)"]
        GD["gap-detector"]
        PI["pdca-iterator"]
        RG["report-generator"]
    end

    subgraph StopHooks["Stop Hooks Layer"]
        SSH["subagent-stop-handler.js<br/>(records gap-detector matchRate + M1)"]
    end

    subgraph StateLayer["State Management"]
        PDS[".pdca-status.json"]
        TASK["Task System"]
    end

    UR --> SkillLayer
    SkillLayer --> Orchestrator
    Orchestrator --> AgentLayer
    AgentLayer --> StopHooks
    StopHooks --> StateLayer
```

### Data Flow (PDCA Cycle with Task Integration v1.4.7)

```mermaid
flowchart LR
    A["/pdca plan"] --> T["Task Chain Auto-Creation"]
    T --> B["/pdca analyze"]
    B --> C["gap-detector"]
    C --> D{"matchRate?"}
    D -->|"< 90%"| E["[Act] Task"]
    D -->|">= 90%"| F["[Report] Task"]
    E --> G["/pdca iterate"]
    G --> H["pdca-iterator"]
    H --> B
    F --> I["/pdca report"]
```

**v1.4.7 Task Chain Features:**
- Task Chain Auto-Creation: Plan→Design→Do→Check→Report tasks created on `/pdca plan`
- Task ID Persistence: Task IDs stored in `.pdca-status.json`
- Check↔Act Iteration: Max 5 iterations, 90% threshold
- Full-Auto Mode: manual/semi-auto/full-auto levels

### Component Dependencies (v1.4.7)

| Component | Depends On | Purpose |
|-----------|-----------|---------|
| `skill-orchestrator.js` | `lib/pdca/`, `lib/task/` | PDCA state + Task management |
| `subagent-stop-handler.js` | `lib/quality/match-rate.js`, `lib/pdca/status` | Records gap-detector matchRate and metric M1 |
| `pdca` skill | `templates/*.md` | Template imports |
| `agents/*.md` | `skills` | `skills` frontmatter field (preloads the full skill content at subagent startup) |

**Library Module Structure (v1.4.7):**
```
lib/
├── common.js              # Migration Bridge (re-exports all)
├── core/                  # Platform, cache, debug, config (7 files)
├── pdca/                  # PDCA phase, status, automation (6 files)
├── intent/                # Language, trigger, ambiguity (4 files)
└── task/                  # Classification, context, creator, tracker (5 files)
```

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                bkit Trigger System (v2.1.13)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Skills     │───▶│   Agents     │───▶│   Scripts    │      │
│  │  (44)        │    │  (34)        │    │  (51)        │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         │                   │                   │               │
│         ▼                   ▼                   ▼               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │                    Hooks Layer (21 events)            │      │
│  │  SessionStart │ UserPromptSubmit │ PreToolUse │       │      │
│  │  PostToolUse  │ PreCompact │ Stop │ SubagentStart │   │      │
│  │  SubagentStop │ TaskCompleted │ TeammateIdle │        │      │
│  │  PostCompact │ StopFailure │ SessionEnd │             │      │
│  │  PostToolUseFailure │ InstructionsLoaded │            │      │
│  │  ConfigChange │ PermissionRequest │ Notification │    │      │
│  │  CwdChanged │ TaskCreated │                           │      │
│  └──────────────────────────────────────────────────────┘      │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────┐      │
│  │              Claude Code Runtime                       │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Component Summary

| Component | Count | Role | Details |
|-----------|-------|------|---------|
| Skills | 43 | Domain knowledge + Slash commands (v2.1.11 added bkit-evals, bkit-explore, pdca-watch, pdca-fast-track) | [[components/skills/_skills-overview]] |
| Agents | 34 | Specialized task execution (6 fable / 10 opus / 16 sonnet / 2 haiku; v2.1.26 verifier cost retune; 6 pdca-eval-* registry-tombstoned per ADR 0014) | [[components/agents/_agents-overview]] |
| Commands | DEPRECATED | Migrated to Skills (v1.4.4) | - |
| Hooks | 21 events (24 blocks) | Event-based triggers (unified) | [[components/hooks/_hooks-overview]] |
| Scripts | 49 | Actual logic execution | [[components/scripts/_scripts-overview]] |
| Lib | 22 subdirectories, 190 modules | Clean Architecture 4-Layer with 7 Port↔Adapter pairs (Domain / Application / Infrastructure / Presentation) | See [CHANGELOG](../CHANGELOG.md#architecture-snapshot) |
| Evals | 28 | Skill evaluation definitions | Skill Creator + A/B Testing |
| Config | 1 | Centralized settings | `bkit.config.json` (BKIT_VERSION SSoT) |
| Templates | 18 | Document templates | PDCA + Pipeline + Shared |
| MCP Servers | 2 | Runtime tools for Claude Code | `bkit-pdca` + `bkit-analysis` (16 tools) |
| Output Styles | 4 | Response formatting | bkit-learning / bkit-pdca-guide / bkit-enterprise / bkit-pdca-enterprise |

## v2.1.11 Features

| Feature | Components | Discovery Mechanism |
|---------|-----------|---------------------|
| Onboarding Revolution (Sprint α) | `lib/infra/branding.js` + `lib/infra/cc-version-checker.js` + `hooks/startup/preflight.js` + `hooks/startup/first-run.js` | First-run AskUserQuestion tutorial; design anchor at `docs/02-design/styles/bkit-v2111-alpha-tutorial.design-anchor.md` |
| Discoverability (Sprint β) | `lib/discovery/explorer.js` + `lib/evals/runner-wrapper.js` + `lib/dashboard/watch.js` + `lib/control/fast-track.js` + `lib/i18n/{detector,translator}.js` | `/bkit explore` + `/bkit evals run` + `/pdca watch` + `/pdca fast-track` |
| Trust Foundation (Sprint γ) | `lib/control/trust-engine.js` (`reconcile()` + `syncToControlState()`) + `lib/application/pdca-lifecycle/{index,phases,transitions}.js` | `scripts/check-trust-score-reconcile.js` CI invariant; ADR 0004 + 0005 |
| Port + Governance (Sprint δ) | `lib/domain/ports/mcp-tool.port.js` + `lib/infra/mcp-port-registry.js` + `lib/pdca/token-report.js` + `docs/reference/quality-gates-m1-m10.md` + `scripts/release-plugin-tag.sh` | 7th Port↔Adapter pair; `scripts/check-quality-gates-m1-m10.js`; CAND-004 OTEL 3-attr |
| Clean Architecture 4-Layer | `lib/domain/` (ports 7 + guards 4 + rules) + `lib/application/` + `lib/infra/` + `lib/cc-regression/` + hooks/scripts | Auto-enforced by `scripts/check-domain-purity.js` (0 forbidden imports) |
| Defense-in-Depth 4-Layer | `scripts/pre-write.js` + `unified-bash-pre.js` + defense-coordinator + audit-logger + Token Ledger | `docs/03-analysis/security-architecture.md` |
| Invocation Contract L1~L5 | `test/contract/baseline/` (94+ JSON) + L2 smoke + L3 MCP stdio + L5 E2E shell | CI gate `contract-check.yml` (226 assertions) |
| 3-Layer Orchestration | `lib/orchestrator/` 5 modules (intent-router + next-action-engine + team-protocol + workflow-state-machine + index) | Used by `cto-lead` + Stop-family hooks |
| Guard Registry 21 | `lib/cc-regression/registry.js` | Daily cron `cc-regression-reconcile.yml` |
| Output Styles | 4 style files in `output-styles/` | Auto-suggested at SessionStart based on level |
| Agent Teams | `lib/team/` module (9 files) | Announced at SessionStart, suggested for major features |
| Agent Memory | `memory:` frontmatter in all 34 agents | Auto-active, mentioned at SessionStart |

## Trigger Layers

bkit triggers occur across 6 layers:

```
Layer 1: hooks.json (Global) → 21 events (24 blocks): SessionStart, UserPromptSubmit,
                                PreCompact, PostCompact, PreToolUse, PostToolUse,
                                Stop, StopFailure, SessionEnd, SubagentStart, SubagentStop,
                                TaskCompleted, TeammateIdle, Notification, ConfigChange,
                                PermissionRequest, InstructionsLoaded, CwdChanged,
                                TaskCreated, PostToolUseFailure + more
Layer 2: Unified Scripts     → unified-stop.js, unified-bash-pre.js, unified-write-post.js,
                                session-end-handler.js, subagent-stop-handler.js, etc.
Layer 3: Agent Frontmatter   → Constraints and role definitions (frontmatter hooks deprecated v1.4.4)
Layer 4: Description Triggers → "Triggers:" keyword matching (8 languages)
Layer 5: Scripts             → Actual Node.js logic execution (61 modules)
Layer 6: Lib Modules         → 22 subdirectories, 190 modules (Clean Architecture 4-Layer with 7 Port↔Adapter pairs)
```

> **Note (v1.4.4)**: All hooks centralized in hooks.json. SKILL.md frontmatter hooks deprecated (backward compatible).

Details: [[triggers/trigger-matrix]]

## Key Scenarios

| Scenario | Triggered Components | Details |
|----------|---------------------|---------|
| Code Write (Write/Edit) | 2-3 hooks + scripts | [[scenarios/scenario-write-code]] |
| New Feature Request | PDCA flow + agents | [[scenarios/scenario-new-feature]] |
| QA Execution | qa-monitor + scripts | [[scenarios/scenario-qa]] |

## Folder Structure

```
bkit-system/
├── README.md                  # This file
├── _GRAPH-INDEX.md            # Obsidian graph hub
├── philosophy/                # Design philosophy
│   ├── core-mission.md        # Core mission & 3 philosophies
│   ├── ai-native-principles.md # AI-Native development principles
│   └── pdca-methodology.md    # PDCA & Pipeline methodology
├── components/
│   ├── skills/                # Skill details
│   ├── agents/                # Agent details
│   ├── hooks/                 # Hook event reference
│   └── scripts/               # Script details
├── triggers/
│   ├── trigger-matrix.md      # Trigger matrix
│   └── priority-rules.md      # Priority rules
├── scenarios/                 # User scenario flows
└── testing/
    └── test-checklist.md      # Test checklist
```

## Source Locations

| Item | Path |
|------|------|
| Skills | `skills/*/SKILL.md` |
| Agents | `agents/*.md` |
| Scripts | `scripts/*.js` |
| Templates | `templates/*.md` |
| Hooks | `hooks/hooks.json` |
| Lib | `lib/audit/`, `lib/application/`, `lib/cc-regression/`, `lib/context/`, `lib/control/`, `lib/core/`, `lib/dashboard/`, `lib/discovery/`, `lib/domain/`, `lib/evals/`, `lib/i18n/`, `lib/infra/`, `lib/intent/`, `lib/orchestrator/`, `lib/pdca/`, `lib/qa/`, `lib/quality/`, `lib/task/`, `lib/team/`, `lib/ui/` |
| Config | `bkit.config.json` |
| Context | `CLAUDE.md` |
| Manifest | `.claude-plugin/plugin.json` |

> **Note (v1.5.0)**: bkit is now Claude Code exclusive. Gemini CLI support was removed.

> **Note**: The `.claude/` folder is not in version control. All plugin elements (skills, agents, scripts, templates, lib, output-styles, config) live at the repository root and are bundled via `.claude-plugin/plugin.json`. bkit is Claude Code exclusive since v1.5.0.

---

## Viewing with Obsidian

The bkit-system documentation is optimized for [Obsidian](https://obsidian.md/)'s Graph View, allowing you to visualize component relationships interactively.

### Option 1: Open bkit-system as a Vault (Recommended)

1. Open Obsidian
2. Click "Open folder as vault"
3. Select the `bkit-system/` folder
4. Press `Ctrl/Cmd + G` to open Graph View
5. Start from `_GRAPH-INDEX.md` to explore all connections

### Option 2: Open Project Root as a Vault

1. Open Obsidian
2. Click "Open folder as vault"
3. Select the project root folder
4. Navigate to `bkit-system/` in the file explorer
5. Open `_GRAPH-INDEX.md` and use Graph View

### Pre-configured Settings

The `bkit-system/.obsidian/` folder includes shared settings:

| File | Purpose | Shared |
|------|---------|:------:|
| `graph.json` | Optimized graph view layout | Yes |
| `core-plugins.json` | Required Obsidian plugins | Yes |
| `workspace.json` | Personal workspace state | No |
| `app.json` | Personal app settings | No |

> **Tip**: The graph settings are pre-configured for optimal visualization of bkit's 44 skills, 34 agents, 61 scripts, 190 lib modules (22 subdirs), and their relationships.

---

## v1.6.0 Features

### Skills 2.0 Integration

bkit v1.6.0 integrates CC 2.1.0 Skills 2.0 features:
- **Skill Classification**: 17 Workflow / 18 Capability / 1 Hybrid — Workflow skills are bkit's permanent core value
- **Skill Evals**: 28 eval definitions for data-driven skill quality measurement
- **Skill Creator + A/B Testing**: Create and compare skill variants systematically
- **Skill Hot Reload**: Live skill updates without session restart

### PM Agent Team (pre-Plan Product Discovery)

5 new PM Team agents for structured product discovery before PDCA Plan phase:
- `pm-lead` — PM Team orchestrator
- `pm-discovery` — Market and user research
- `pm-strategy` — Product strategy and positioning
- `pm-research` — Competitive analysis and data gathering
- `pm-prd` — PRD document generation

### Component Counts (v2.1.11 Final, runtime-measured 2026-04-28)

| Component | Count |
|-----------|-------|
| Skills | 43 (v2.1.11 added bkit-evals, bkit-explore, pdca-watch, pdca-fast-track) |
| Agents | 34 (6 fable / 10 opus / 16 sonnet / 2 haiku; v2.1.26 verifier cost retune; 6 pdca-eval-* registry-tombstoned per ADR 0014) |
| Lib Modules | 190 across 22 subdirectories |
| Scripts | 49 |
| Hook Events | 21 (24 blocks) |
| Templates | 18 |
| Output Styles | 4 |
| MCP Servers | 2 (bkit-pdca, bkit-analysis; 16 tools registered via `lib/infra/mcp-port-registry.js`) |
| Port↔Adapter pairs | 7 (cc-payload, state-store, regression-registry, audit-sink, token-meter, docs-code-index, mcp-tool) |
| Test Files | 117+ (qa-aggregate scope) |
| Test Cases | 4,000+ (3,762 baseline + 261 v2.1.11) |
| BKIT_VERSION SSoT | 2.1.11 (`bkit.config.json`) |
| CC Recommended | v2.1.118+ (79 consecutive compatible releases) |

> Measurement source: `scripts/docs-code-sync.js` + `find lib -name "*.js" -type f | wc -l`.
