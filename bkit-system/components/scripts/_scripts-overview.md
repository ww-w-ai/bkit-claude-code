# Scripts Overview

> 51 Node.js Scripts used by bkit hooks (v2.1.13)
>
> **v2.1.42** — The shadcn CLI pin requires no script changes.
>
> **v2.1.41**: PDCA state release — top-level scripts 63 → 59 (`git ls-tree --name-only HEAD scripts/`). Removed `pdca-skill-stop.js`, `plan-plus-stop.js`, `gap-detector-stop.js` and `iterator-stop.js`: each returned on its first line whenever `unified-stop.js` required it, so their bodies never ran. `unified-stop.js` moves a phase only on the check/qa gate verdict or a pending QA retry; `subagent-stop-handler.js` records matchRate from the gap-detector report; `analysis-stop.js` no longer copies status into M1. The hook live-run evidence was re-recorded because the version bump edited `hooks/hooks.json` (23 pass, 0 fail). CC recommended: v2.1.220.
>
> **v2.1.40**: Method release — script count unchanged (62 top-level `scripts/*.js`). No script added, removed or edited: this release changes prompt and template text only (`skills/plan-plus`, `skills/qa-phase`, `agents/qa-lead.md`, `agents/security-architect.md`, two templates). The hook live-run evidence in `test/contract/host-integration/last-live-run.json` was re-recorded against Claude Code 2.1.282 because the version bump edited `hooks/hooks.json`; observed events and tool coverage are identical to the v2.1.39 recording. CC recommended: v2.1.220.

> **v2.1.39**: QA measurement release — script count unchanged. No script added or removed; six Stop handlers changed. `unified-stop.js` reads the payload with a reader that destroys stdin and then dispatches handlers with `require()` in the same process, so every self-executing handler read `{}` — `lib/core/io.js` now hands the payload it already read to the later reader, and `readHookText()` resolves it to the assistant's reported text via `transcript_path`. `qa-phase-stop.js` had been calling `.match()` on a parsed object. CC recommended: v2.1.220.
>
> **v2.1.37**: Permission-mode awareness release — script count unchanged (62 top-level `scripts/*.js`). `unified-bash-pre.js`, `pre-write.js` and `permission-request-handler.js` now read the host's `permission_mode`; the QA guard's private rule table was deleted in favour of the shared Destructive Detector. One lib module was added (`lib/domain/policy/permission-mode-policy.js`), so lib/ is 199. CC recommended: v2.1.220.
>
> **v2.1.36**: Guardrail precision release — script count unchanged (62 top-level `scripts/*.js`, the count `docs-code-scanner.countScripts()` enforces). No script added or removed; `scripts/unified-stop.js` now honours `guardrails.checkpointOnPhaseTransition`, which shipped in bkit.config.json and nothing read, and `scripts/lib/sprint-handler-shared.js` resolves the seven `sprint.default*` keys plus `sprint.autoPause.armedTriggers` at the handler boundary so the config-free domain entity can receive them as input. CC recommended: v2.1.220.
>
> **v2.1.35**: Correction release — script count unchanged. Every shipped `child_process` call now passes an argv array instead of a shell command string: `scripts/_v2119-s0-measure.js` interpolated a GitHub handle into a quoted `gh issue list --search` expression, and `scripts/check-test-tracking.js` / `scripts/lib/sprint-handler-shared.js` shelled out for fixed git commands. `scripts/verify-full-system.js` dropped a dead `execSync` import. `test/run-all.js` listed four test files that v2.1.16 deleted and counted them as skips while printing them under Failures, so for 19 releases the report listed failures its own verdict did not count; the orphans are gone and a missing file is now a failure. CC recommended: v2.1.220.
>
> **v2.1.34**: Reachability release — hook events 22 -> 21, blocks 25 -> 24. Hook `timeout` is measured in SECONDS and bkit had been writing milliseconds, so a declared 10000 on `Stop` meant 2h46m rather than 10s and a hung hook had no effective cancellation — the real cause behind issue #139, whose symptom alone was patched in v2.1.30. The `FileChanged` handler had never run once since v2.1.1 (an `if` rule cannot take | alternation, `if` is evaluated only on tool events, and FileChanged's matcher names literal files rather than globs), so PDCA document-change detection moved to PostToolUse Write/Edit where it demonstrably fires. `once: true` on SessionStart was ignored outside skill frontmatter and is gone. `SKILL.md` edits were never linted and `unified-write-post` never ran on `Edit`, because one `if` rule and a Write-only matcher covered half the cases. Every finding was reproduced against a real Claude Code runtime, and a new host-integration layer asserts from the outside that registered hooks actually dispatch. CC recommended: v2.1.220.
> **v2.1.33**: Enforcement release — script count 66 (`.js`). `unified-bash-pre` now genuinely blocks: the destructive detector reached a block instead of only writing an audit entry that said `blocked`, and it is called with the command STRING (it was passed `{ command }`, so rules matched `{"command":"…"}` and every anchored pattern silently failed — `chmod 777 /` was not detected at all). The Memory Enforcer deny path calls `outputBlockWithContext` instead of over-calling the one-parameter `outputBlock`, which had been discarding the reason and emitting `{"decision":"block","reason":"deny"}`. `pre-write` blocks on explicit deny rules rather than appending advisory text and writing anyway. `sprint-skill-stop` no longer renders one sprint's summary under another sprint's id. `docs-code-sync` measures `ACTION_TYPES`. A v2.0.0 scope-limiter placeholder block was removed after a five-point no-op proof. CC recommended: v2.1.220.
> **v2.1.32**: CC v2.1.219/220 compatibility — script count unchanged. The three Stop-family cleanup sites (`unified-stop`, `cto-stop`, `team-stop`) gate roster cleanup on the `background_tasks` hook payload field, so a Stop that fires while subagents are still running no longer wipes the team roster (reproduced at a 100% `SubagentStop` orphan rate before the fix). `subagent-start-handler` / `subagent-stop-handler` stop reading `agent_name`, `model`, `team_name` and `tool_input`, none of which CC sends on those events. `unified-bash-post` drops a `recordAction('bash_command')` call that no loop rule ever consumed. A pre-existing mutual-exclusion defect in `lib/core/state-store.js` `lock()` is fixed: an unparseable lock file was deleted as corrupt, but `writeFileSync(..., 'wx')` is create-then-write, so a competing process could read zero bytes and steal a live lock (8 concurrent writers yielded 6-7 of 8 on main). Staleness now derives from the lock file's mtime. CC recommended: v2.1.220.
> **v2.1.30**: Stop-hook stdin-block hardening (#139) — scripts count unchanged; `scripts/unified-stop.js` now reads its payload via the new async `readStdinBounded` (parse-early + hard timeout) inside an async IIFE so the turn-gating Stop hook can never stall on a held-open stdin pipe (root cause: `lib/core/io.js` `readStdinSync` used the unbounded `fs.readFileSync(0)`; fixed centrally for all 36 hook scripts).
> **v2.1.26**: MCP manifest relocation + release tooling — scripts count unchanged; `scripts/release-plugin-tag.sh` step 6 rewritten to tag via `git tag -a` (CC ~v2.1.110 changed `plugin tag` to derive `{name}--v{version}`); `scripts/subagent-start-handler.js` team default follows the retuned matrix. Fable cost retune (ENH-370): high-frequency verifiers gap-detector/design-validator/pdca-iterator fable→opus (6 fable / 10 opus / 16 sonnet / 2 haiku).
> **v2.1.25**: Claude 5 Model Alignment — scripts count unchanged; `scripts/subagent-start-handler.js` runtime model whitelist extended with `fable` and team default ctoAgent `opus` → `fable`. CC recommended: v2.1.198 (model floor v2.1.170 for fable-pinned agents).
> **v2.1.24**: Skill namespace hardening (#125/#126) — scripts count unchanged; `scripts/skill-post.js` / `scripts/user-prompt-handler.js` / `scripts/unified-stop.js` canonicalize CC `plugin:skill` identifiers via new `lib/core/skill-name.js` `normalizeSkillName()`.
> **v2.1.13**: Sprint Management — added `scripts/sprint-handler.js` (16-action CLI dispatcher) and `scripts/sprint-memory-writer.js` (MEMORY.md auto-append on archive). Scripts 49→51. `scripts/notification-handler.js` extended with sprint state enrichment in idle prompts. `scripts/task-created-handler.js` extended with Sprint task naming detection + `task_created` ACTION_TYPES registration (ENH-156 enum fix). MCP `servers/bkit-pdca-server/index.js` exposes 3 new sprint tools (`bkit_sprint_status`, `bkit_sprint_list`, `bkit_master_plan_read`) + 2 sprint resources (관점 1-1 DEEP-6 sweep).
> **v2.1.11**: 4 Sprints × 20 FRs — Sprint α adds `hooks/startup/preflight.js` (Agent Teams env), `hooks/startup/first-run.js` (AskUserQuestion tutorial); Sprint γ adds `scripts/check-trust-score-reconcile.js`; Sprint δ adds `scripts/check-quality-gates-m1-m10.js` and `scripts/release-plugin-tag.sh`. Scripts 47→49. CC recommended: v2.1.118+ (79 consecutive compatible).
> **v2.1.10**: Sprint 5a~7 complete — BKIT_VERSION centralization (5-location single SoT), 3-Layer Orchestration (`lib/orchestrator/` 5 new modules), legacy cleanup (removed 3 modules: hook-io / ops-metrics / deploy-state-machine), new `cc-bridge.js` Port↔Adapter, MCP stdio L3 runtime runner (42 TC), `check-domain-purity.js` CI step. Scripts 43→47. CC recommended: v2.1.117+.
> **v2.1.9**: CC v2.1.116 response — Scripts unchanged (43). ENH-254 `config-change-handler.js:17-29` defense-in-depth comment reinforced (5 DANGEROUS_PATTERNS + Layer 1/Layer 2 architecture). Positive drift: ENH-264 `unified-bash-pre.js:144,183` `outputBlockWithContext` calls (deploy/QA phase paths). CC recommended: v2.1.116+.
> **v2.1.8**: Issue #81 hotfix - scripts unchanged (43). Focus was `hooks/session-start.js` (ENH-239 fingerprint dedup integration) + `hooks/startup/session-context.js` (ENH-238/240 guard + budget). Two new `lib/core/` modules: `context-budget.js` (95 LOC) + `session-ctx-fp.js` (115 LOC).
> **v2.1.7**: Issue #79 hotfix - `skill-post.js` argument order and `pre-write.js` phantom feature guard.
>
> **v1.5.0**: Claude Code Exclusive - Gemini CLI support removed, simplified architecture
> **v1.4.7**: Core Modularization - lib/ split into 4 modules, Task Management Integration
> **v1.5.3**: lib/ expanded to 5 modules, Team module added
> **v1.5.5**: Plan Plus skill (brainstorming-enhanced planning)
> **v1.5.6**: Auto-memory integration, 182 exports
> **v1.5.7**: /simplify + /batch PDCA integration, CC_COMMAND_PATTERNS, English conversion (3 stop scripts)
> **v1.5.8**: Path Registry in lib/core/paths.js, auto-migration in session-start.js, 186 exports
> **v1.5.9**: Executive Summary module, AskUserQuestion Preview UX, ENH-74~81, 199 exports
> **v1.6.0**: Skills 2.0 integration, PM Agent Team
> **v1.6.1**: CTO Orchestration Redesign, P0 Bug Fixes (4), Config-Code Sync, 3-Tier Agent Security, 208 exports, CC v2.1.71
> **v1.6.2**: CC v2.1.78 Integration, 210 exports, 49 scripts
> **v1.4.6**: Sub-agent call stability with `bkit:` prefix
> **v1.4.5**: `/pdca archive` action, 8-language trigger completion
> **v1.4.4**: hooks-json-integration, unified handlers (unified-stop.js, unified-bash-pre.js, etc.)
> **v1.4.2**: Added UserPromptSubmit + PreCompact hooks, Context Engineering library modules
> **v1.4.1**: Added Context Engineering perspective - State Management Layer via lib/common.js
> **v1.3.1**: All scripts converted from Bash (.sh) to Node.js (.js) for cross-platform support
> **v1.3.0**: session-start.js enhanced with AskUserQuestion guidance (see [[../hooks/_hooks-overview]])

## What are Scripts?

Scripts are **the actual logic executed by Hooks**.
- Referenced from hooks/hooks.json and skill frontmatter
- Receive JSON input via stdin, output JSON via stdout
- Provide allow/block decisions and additionalContext
- **Cross-platform**: Windows (Native), macOS, Linux

## Context Engineering Perspective (v1.4.1)

Scripts and `lib/common.js` form bkit's **State Management Layer**, implementing dynamic context injection according to [[../../philosophy/context-engineering|Context Engineering]] principles.

### Dynamic Context Injection Patterns

```
┌─────────────────────────────────────────────────────────────────┐
│                    State Management Layer                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐             │
│  │   PDCA Status v2.0   │  │   Multi-Feature      │             │
│  │                      │  │   Context            │             │
│  │  • activeFeatures[]  │  │                      │             │
│  │  • primaryFeature    │  │  • setActiveFeature  │             │
│  │  • features {}       │  │  • switchContext     │             │
│  │  • pipeline {}       │  │  • getFeatureContext │             │
│  │  • session {}        │  │                      │             │
│  └──────────────────────┘  └──────────────────────┘             │
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐             │
│  │   Intent Detection   │  │   Ambiguity          │             │
│  │   (8 Languages)      │  │   Detection          │             │
│  │                      │  │                      │             │
│  │  EN, KO, JA, ZH      │  │  • Score calculation │             │
│  │  ES, FR, DE, IT      │  │  • Clarifying Qs     │             │
│  │                      │  │  • Magic Word Bypass │             │
│  └──────────────────────┘  └──────────────────────┘             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Context Injection Patterns

| Pattern | Implementation | Purpose |
|---------|----------------|---------|
| **Task Size → PDCA Level** | `classifyTaskByLines()` | Determine PDCA application level by task size |
| **User Intent → Agent Trigger** | `matchImplicitAgentTrigger()` | Match implicit agent from natural language |
| **Ambiguity Score → Questions** | `calculateAmbiguityScore()` | Generate clarifying questions for ambiguous requests |
| **Match Rate → Iteration** | Gap Analysis → Check-Act | Auto-improvement loop when below 90% |

## Source Location

All scripts are at root level (not in .claude/):

```
bkit-claude-code/
├── lib/                       # Modular Library (v2.0.6, ~620+ exports)
│   ├── common.js              # Migration Bridge (re-exports all modules)
│   ├── core/                  # Core utilities (7 files, 40 exports)
│   │   ├── index.js           # Entry point
│   │   ├── platform.js        # Platform detection (Claude/Gemini)
│   │   ├── cache.js           # In-memory TTL cache
│   │   ├── debug.js           # Debug logging
│   │   ├── config.js          # Configuration management
│   │   ├── io.js              # I/O utilities
│   │   └── file.js            # File type detection
│   ├── pdca/                  # PDCA management (6 files, 50 exports)
│   │   ├── index.js
│   │   ├── tier.js            # Language tier system
│   │   ├── level.js           # Project level detection
│   │   ├── phase.js           # PDCA phase management
│   │   ├── status.js          # Status file operations
│   │   └── automation.js      # Full-auto mode (v1.4.7)
│   ├── intent/                # Intent analysis (4 files, 19 exports)
│   │   ├── index.js
│   │   ├── language.js        # Multi-language detection
│   │   ├── trigger.js         # Agent/Skill triggers
│   │   └── ambiguity.js       # Ambiguity scoring
│   └── task/                  # Task management (5 files, 26 exports)
│       ├── index.js
│       ├── classification.js  # Task size classification
│       ├── context.js         # Context tracking
│       ├── creator.js         # Task chain creation (v1.4.7)
│       └── tracker.js         # Task ID persistence (v1.4.7)
├── hooks/
│   └── session-start.js       # SessionStart hook
├── scripts/
│   ├── pre-write.js           # Core: Unified PreToolUse hook (includes task classification)
│   ├── pdca-post-write.js     # Core: PostToolUse guidance
│   ├── select-template.js     # Core: Template selection
│   │
│   ├── phase-transition.js        # Phase: PDCA phase transition validation (v1.4.0)
│   ├── phase1-schema-stop.js      # Phase: Schema completion (v1.4.0)
│   ├── phase2-convention-pre.js   # Phase: Convention check
│   ├── phase2-convention-stop.js  # Phase: Convention completion (v1.4.0)
│   ├── phase3-mockup-stop.js      # Phase: Mockup completion (v1.4.0)
│   ├── phase4-api-stop.js         # Phase: Zero Script QA
│   ├── phase5-design-post.js      # Phase: Design token verify
│   ├── phase6-ui-post.js          # Phase: Layer separation
│   ├── phase7-seo-stop.js         # Phase: SEO/Security completion (v1.4.0)
│   ├── phase8-review-stop.js      # Phase: Review summary
│   ├── phase9-deploy-pre.js       # Phase: Deploy validation
│   │
│   ├── qa-pre-bash.js             # QA: Bash setup
│   ├── qa-monitor-post.js         # QA: Completion guidance
│   ├── qa-stop.js                 # QA: Session cleanup
│   │
│   ├── design-validator-pre.js    # Agent: Design validation
│   ├── gap-detector-post.js       # Agent: Gap analysis guidance
│   ├── analysis-stop.js           # Agent: Analysis completion
│   ├── code-analyzer-pre.js       # Agent: Code analyzer read-only block (v1.4.2)
│   │
│   ├── archive-feature.js         # Utility: Feature archiving
│   ├── sync-folders.js            # Utility: Folder sync
│   ├── validate-plugin.js         # Utility: Plugin validation
│   │
│   ├── user-prompt-handler.js     # Hook: UserPromptSubmit (v1.4.2)
│   └── context-compaction.js      # Hook: PreCompact (v1.4.2)
└── bkit.config.json           # Centralized configuration
```

## Script Categories

### Core Scripts (3)

| Script | Hook | Purpose |
|--------|------|---------|
| **pre-write.js** | PreToolUse (Write\|Edit) | Unified hook: PDCA check + task classification + convention hints |
| **pdca-post-write.js** | PostToolUse (Write) | Guide next steps, suggest gap analysis |
| **select-template.js** | - | Select template based on level and document type |

> **Note**: Task classification logic is integrated into pre-write.js via lib/common.js

### Phase Scripts (11)

**Active Phase Scripts** (Connected to SKILL.md frontmatter):

| Script | Hook | Phase | Purpose |
|--------|------|-------|---------|
| phase-transition.js | - | All | PDCA phase transition validation (v1.4.0) |
| phase2-convention-pre.js | PreToolUse | Phase 2 | Convention check before write |
| phase4-api-stop.js | Stop | Phase 4 | Zero Script QA guidance after API |
| phase5-design-post.js | PostToolUse | Phase 5 | Design token verification |
| phase6-ui-post.js | PostToolUse | Phase 6 | UI layer separation check |
| phase8-review-stop.js | Stop | Phase 8 | Review completion summary |
| phase9-deploy-pre.js | PreToolUse | Phase 9 | Deployment environment validation |

**Prepared Scripts** (Script exists, hook not connected in SKILL.md):

| Script | Hook | Phase | Status |
|--------|------|-------|--------|
| phase1-schema-stop.js | Stop | Phase 1 | Script ready, hook not connected |
| phase2-convention-stop.js | Stop | Phase 2 | Script ready, hook not connected |
| phase3-mockup-stop.js | Stop | Phase 3 | Script ready, hook not connected |
| phase7-seo-stop.js | Stop | Phase 7 | Script ready, hook not connected |

> **Note**: Scripts added in v1.4.0, but hooks frontmatter not yet added to corresponding SKILL.md files.

### QA Scripts (3)

| Script | Hook | Purpose |
|--------|------|---------|
| qa-pre-bash.js | PreToolUse (Bash) | Block destructive commands during QA |
| qa-monitor-post.js | PostToolUse | Critical issue notification |
| qa-stop.js | Stop | QA session cleanup |

### Agent Scripts (7)

| Script | Hook | Agent(s) | Purpose |
|--------|------|----------|---------|
| design-validator-pre.js | PreToolUse | design-validator | Design document checklist |
| analysis-stop.js | Stop | code-analyzer | Analysis completion guidance |
| qa-pre-bash.js | PreToolUse | qa-monitor | Block destructive commands during QA |
| qa-monitor-post.js | PostToolUse | qa-monitor | Critical issue notification |

> **Note**: The gap-detector matchRate and metric M1 are recorded by `subagent-stop-handler.js` (`recordGapMeasurement`, using `parseGapReport` in `lib/quality/match-rate.js`). PDCA phases are written by the model per `skills/pdca/SKILL.md` and `skills/plan-plus/SKILL.md`.

### Utility Scripts (3)

| Script | Purpose | Usage |
|--------|---------|-------|
| archive-feature.js | Feature archiving | `/archive` command |
| sync-folders.js | Folder synchronization | Manual maintenance |
| validate-plugin.js | Plugin validation | CI/CD or manual |

### Global Hook Scripts (2) - v1.4.2

| Script | Hook Event | Purpose |
|--------|------------|---------|
| user-prompt-handler.js | UserPromptSubmit | User input preprocessing, agent suggestion |
| context-compaction.js | PreCompact | PDCA state preservation during context compaction |

> **Note**: pdca-pre-write.js was deprecated and deleted in v1.4.2. Its functionality is integrated into pre-write.js.

## Shared Library: lib/ (v2.0.6)

> **v2.1.11 (current)**: 16 subdirectories, 142 lib modules (Clean Architecture 4-Layer with 7 Port↔Adapter pairs: Domain/Application/Infrastructure/Presentation), 49 scripts. New subdirs: application, dashboard, discovery, evals, i18n (Sprint α/β/γ/δ).
> **v2.1.10**: 15 subdirectories, 128 lib modules, 47 scripts.
> **v2.0.6**: 11 subdirectories, 88 modules with ~620+ exports total
> **v2.0.3**: 10 subdirectories, 76 modules with ~580+ exports total
> **v1.6.2**: 5 module directories with 210 exports total
> **v1.4.7**: Core Modularization - 4 module directories with 132 functions total
> **v1.4.2**: 6 library modules with 86+ functions total
> **v1.4.0**: Expanded from 38 to 80+ functions with dual platform support

### Library Modules (v2.0.6)

| Module | Files | Exports | Purpose |
|--------|:-----:|:-------:|---------|
| `lib/core/` | 7 | 41 | Platform detection, caching, debugging, configuration |
| `lib/pdca/` | 6 | 54 | PDCA phase, status, automation, tier system |
| `lib/intent/` | 4 | 19 | Language detection, triggers, ambiguity scoring |
| `lib/task/` | 5 | 26 | Task classification, context, creation, tracking |
| `lib/team/` | 9 | 40 | Team coordination, strategy, state-writer |
| `lib/context/` | 7 | 30+ | Living Context loader, invariant checker, impact analyzer, scenario runner, self-healing |
| `lib/common.js` | 1 | ~620+ | Migration Bridge (re-exports all modules) |

**Export summary (v2.1.11 current)**: 142 modules across 16 subdirectories (audit, application, cc-regression, context, control, core, dashboard, discovery, domain, evals, i18n, infra, intent, orchestrator, pdca, qa, quality, task, team, ui) — Clean Architecture 4-Layer with 7 Port↔Adapter pairs. Historical v2.0.6 snapshot: ~620+ exports via bridge (11 subdirectories, 88 modules).

### Import Options

```javascript
// Recommended: Import from specific modules
const { debugLog, getConfig } = require('./lib/core');
const { getPdcaStatusFull, updatePdcaStatus } = require('./lib/pdca');
const { matchImplicitAgentTrigger } = require('./lib/intent');
const { classifyTask } = require('./lib/task');

// Legacy: Still supported via Migration Bridge
const common = require('./lib/common');
```

All scripts can require common utilities:

```javascript
#!/usr/bin/env node
const common = require('../lib/common.js');

// ═══════════════════════════════════════════════════════════════════
// Platform Detection (v1.5.0 - Claude Code Exclusive)
// ═══════════════════════════════════════════════════════════════════
common.isClaudeCode();                            // true if Claude Code
const pluginPath = common.getPluginPath();        // Plugin root path

// ═══════════════════════════════════════════════════════════════════
// Debug Logging (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
common.debugLog('message', { data: 'value' });    // Writes to ~/.claude/bkit-debug.log

// ═══════════════════════════════════════════════════════════════════
// Input Helpers
// ═══════════════════════════════════════════════════════════════════
const input = common.readStdinSync();             // Synchronous JSON from stdin
const { toolName, filePath } = common.parseHookInput(input);

// ═══════════════════════════════════════════════════════════════════
// Configuration (with caching)
// ═══════════════════════════════════════════════════════════════════
const config = common.getBkitConfig();            // Load bkit.config.json (cached)
const quickFix = common.getConfig('.pdca.thresholds.quickFix', 50);
const sourceDirs = common.getConfigArray('.sourceDirectories');

// ═══════════════════════════════════════════════════════════════════
// PDCA Status v2.0 (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
const status = common.createInitialStatusV2();    // Create v2.0 schema
common.migrateStatusToV2(oldStatus);              // Auto-migrate from v1.0
common.getDefaultFeatureStatus();                 // Default status for feature

// ═══════════════════════════════════════════════════════════════════
// Multi-Feature Management (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
common.setActiveFeature('auth');                  // Set current feature
common.addActiveFeature('payment');               // Add new feature
const features = common.getActiveFeatures();      // Get all features
common.switchFeatureContext('auth', 'payment');   // Switch context
const ctx = common.getFeatureContext('auth');     // Get feature context

// ═══════════════════════════════════════════════════════════════════
// Intent Detection (v1.4.0 - 8 languages)
// ═══════════════════════════════════════════════════════════════════
common.detectNewFeatureIntent('build a new login feature');  // { feature, confidence }
common.matchImplicitAgentTrigger('verify this');     // 'gap-detector'
common.matchImplicitSkillTrigger('fullstack app'); // 'dynamic'

// ═══════════════════════════════════════════════════════════════════
// Ambiguity Detection (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
const score = common.calculateAmbiguityScore('make it better');  // 0.0-1.0
const questions = common.generateClarifyingQuestions(message);   // AskUserQuestion options
const terms = common.detectAmbiguousTerms(message);              // Unclear terms list

// ═══════════════════════════════════════════════════════════════════
// Requirement Tracking (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
const reqs = common.extractRequirementsFromPlan(planContent);
const fulfillment = common.calculateRequirementFulfillment(reqs, code);  // 0-100%
const unfulfilled = common.getUnfulfilledRequirements(reqs, code);

// ═══════════════════════════════════════════════════════════════════
// Phase Validation (v1.4.0)
// ═══════════════════════════════════════════════════════════════════
common.checkPhaseDeliverables('design', 'auth');  // Check deliverables
common.validatePdcaTransition('plan', 'do');      // Validate transition
common.getPhaseRequirements('check');             // Get requirements

// ═══════════════════════════════════════════════════════════════════
// File Classification (Multi-Language Support)
// ═══════════════════════════════════════════════════════════════════
common.isSourceFile('/path/to/file');             // Negative pattern + extension detection
common.isCodeFile('/path/to/file.ts');            // Check 30+ language extensions
common.isUiFile('/path/to/Component.tsx');        // Check UI component (.tsx, .jsx, .vue, .svelte, .astro)
common.isEnvFile('/path/to/.env.local');          // Check env file

// ═══════════════════════════════════════════════════════════════════
// Feature Detection (Multi-Language Support)
// ═══════════════════════════════════════════════════════════════════
common.extractFeature('/src/features/auth/login.ts');  // Next.js features/
common.extractFeature('/internal/auth/handler.go');    // Go internal/
common.extractFeature('/app/routers/users.py');        // Python routers/
common.findDesignDoc('auth');                          // Find design document
common.findPlanDoc('auth');                            // Find plan document

// ═══════════════════════════════════════════════════════════════════
// Task Classification
// ═══════════════════════════════════════════════════════════════════
common.classifyTask(content);                     // Classify by size
common.getPdcaGuidance('feature');                // Get PDCA guidance

// ═══════════════════════════════════════════════════════════════════
// Level Detection
// ═══════════════════════════════════════════════════════════════════
common.detectLevel();                             // Starter/Dynamic/Enterprise

// ═══════════════════════════════════════════════════════════════════
// Language Tier System
// ═══════════════════════════════════════════════════════════════════
const tier = common.getLanguageTier('file.ts');   // 1-4, 'experimental', 'unknown'
const desc = common.getTierDescription(tier);     // 'AI-Native Essential', etc.
common.getTierPdcaGuidance(tier);                 // Get PDCA guidance for tier

// ═══════════════════════════════════════════════════════════════════
// JSON Output Helpers
// ═══════════════════════════════════════════════════════════════════
common.outputAllow('context message');            // Allow with context
common.outputBlock('block reason');               // Block with reason
common.outputEmpty();                             // Empty response {}

// ═══════════════════════════════════════════════════════════════════
// Text Safety
// ═══════════════════════════════════════════════════════════════════
common.xmlSafeOutput('<content>');                // Escape special chars
// Escapes: & → &amp;, < → &lt;, > → &gt;, " → &quot;, ' → &#39;

// ═══════════════════════════════════════════════════════════════════
// Task System Integration (v1.4.7)
// ═══════════════════════════════════════════════════════════════════
const { PDCA_PHASES } = common;                   // Phase definitions
common.getPdcaTaskMetadata('design', 'login');    // { pdcaPhase, pdcaOrder, feature, ... }
common.generatePdcaTaskSubject('design', 'login');  // "[Design] login"
common.generatePdcaTaskDescription('design', 'login'); // Full description
common.generateTaskGuidance('design', 'login');   // Guidance for additionalContext
common.getPreviousPdcaPhase('check');             // → 'do'
common.findPdcaStatus();                          // Read docs/.pdca-status.json
common.getCurrentPdcaPhase('login');              // Get current phase

// v1.4.7 Task Chain Functions
common.savePdcaTaskId('login', 'plan', 'task-123'); // Save Task ID
common.getPdcaTaskId('login', 'plan');              // Get Task ID
common.getTaskChainStatus('login');                 // Get Task chain status

// v1.4.7 Full-Auto Mode
common.getAutomationLevel();                        // 'manual' | 'semi-auto' | 'full-auto'
common.isFullAutoMode();                            // true if full-auto
common.shouldAutoAdvance('check');                  // Check if auto-advance allowed
common.generateAutoTrigger('check', { matchRate: 95 }); // Generate auto-trigger
```

### Configurable Patterns

```javascript
// Override via environment variable
process.env.BKIT_EXCLUDE_PATTERNS = 'node_modules .git dist build __pycache__ .venv target vendor';
process.env.BKIT_FEATURE_PATTERNS = 'features modules packages apps services domains';
```

### Supported Languages by Tier

#### Tier 1: AI-Native Essential
| Language | Extensions | AI Compatibility |
|----------|------------|------------------|
| Python | `.py`, `.pyx`, `.pyi` | ⭐⭐⭐ Full |
| TypeScript | `.ts`, `.tsx` | ⭐⭐⭐ Full |
| JavaScript | `.js`, `.jsx`, `.mjs`, `.cjs` | ⭐⭐⭐ Full |

#### Tier 2: Mainstream Recommended
| Language/Framework | Extensions | AI Compatibility |
|--------------------|------------|------------------|
| Go | `.go` | ⭐⭐ Good |
| Rust | `.rs` | ⭐⭐ Good |
| Dart/Flutter | `.dart` | ⭐⭐ Good |
| Vue | `.vue` | ⭐⭐ Good |
| Svelte | `.svelte` | ⭐⭐ Good |
| Astro | `.astro` | ⭐⭐ Good |
| MDX | `.mdx` | ⭐⭐ Good |

#### Tier 3: Domain Specific
| Language | Extensions | AI Compatibility |
|----------|------------|------------------|
| Java | `.java` | ⭐ Moderate |
| Kotlin | `.kt`, `.kts` | ⭐ Moderate |
| Swift | `.swift` | ⭐ Moderate |
| C/C++ | `.c`, `.cpp`, `.cc`, `.h`, `.hpp` | ⭐ Moderate |
| Shell | `.sh`, `.bash` | ⭐ Moderate |

#### Tier 4: Legacy/Niche
| Language | Extensions | AI Compatibility |
|----------|------------|------------------|
| PHP | `.php` | Limited |
| Ruby | `.rb`, `.erb` | Limited |
| C# | `.cs` | Limited |
| Scala | `.scala` | Limited |
| Elixir | `.ex`, `.exs` | Limited |

#### Experimental
| Language | Extensions | Status |
|----------|------------|--------|
| Mojo | `.mojo` | Monitoring |
| Zig | `.zig` | Monitoring |
| V | `.v` | Monitoring |

## Script Input/Output

### Input (stdin)

JSON from PreToolUse/PostToolUse:

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.ts",
    "content": "..."
  }
}
```

### Output (stdout)

**Allow with context**:
```json
{
  "decision": "allow",
  "hookSpecificOutput": {
    "additionalContext": "Message passed to Claude"
  }
}
```

**Block**:
```json
{
  "decision": "block",
  "reason": "Block reason"
}
```

**No action**:
```json
{}
```

## Key Script Details

### pre-write.js (Unified Hook)

```
Trigger: Write|Edit on source files

Actions (3 stages):

1. Task Classification
   - Measure content size
   - Reference bkit.config.json thresholds
   - < 50 chars → Quick Fix
   - < 200 chars → Minor Change
   - < 1000 chars → Feature (PDCA recommended)
   - >= 1000 chars → Major Feature (PDCA required)

2. PDCA Document Check
   - Extract feature name from file path
   - Check for design doc existence
   - If exists → "Reference design doc" guidance
   - If only plan → "Create design first" warning

3. Convention Hints
   - Code files → "Components=PascalCase, Functions=camelCase..."
   - Env files → "NEXT_PUBLIC_* (client), DB_* (database)..."

Output: All context combined into single JSON response
```

### qa-pre-bash.js

```
Trigger: Bash commands during zero-script-qa

Actions:
1. Search for destructive patterns
   - rm -rf, DROP TABLE, DELETE FROM, etc.
2. If found → block
3. If safe → allow with "Safe in QA environment"
```

### phase5-design-post.js

```
Trigger: Write on UI component files (extension-based detection)
         Detects: .tsx, .jsx, .vue, .svelte, .astro files using isUiFile()

Actions:
1. Search for hardcoded colors in content
   - #[0-9a-fA-F]{3,6}
   - rgb(, rgba(
2. If found → "Use design tokens" warning
3. If clean → "Design tokens correctly used" confirmation
```

## Script Writing Guide (Node.js)

### Required Elements

```javascript
#!/usr/bin/env node
const fs = require('fs');
const path = require('path');

// Source common utilities
const common = require(path.join(process.env.CLAUDE_PLUGIN_ROOT, 'lib', 'common.js'));

// Read JSON from stdin
const input = common.readStdinSync();
const { filePath } = common.parseHookInput(input);

// Logic...

// Must output JSON
common.outputAllow('Guidance message');
```

### Best Practices

1. **Early exit**: Return `{}` quickly for irrelevant files
2. **Use JSON.parse**: Parse JSON safely with try/catch
3. **Minimize blocks**: Allow is default, block only when truly dangerous
4. **Concise messages**: Keep additionalContext brief
5. **Cross-platform**: Use path.join() for file paths

## Related Documents

- [[../../philosophy/context-engineering]] - Context Engineering Principles ⭐ NEW
- [[../hooks/_hooks-overview]] - Hook event details
- [[../skills/_skills-overview]] - Skill details
- [[../agents/_agents-overview]] - Agent details
- [[../../triggers/trigger-matrix]] - Trigger matrix

---

## v1.5.1 Script Enhancements

### New Scripts

| Script | Hook Event | Purpose |
|--------|-----------|---------|
| `pdca-task-completed.js` | TaskCompleted | Auto-advance PDCA phases |
| `team-idle-handler.js` | TeammateIdle | Assign work to idle teammates |
| `team-stop.js` | Stop | Clean up Agent Teams resources |

### Team Module (`lib/team/`)

| File | Exports | Purpose |
|------|---------|---------|
| `index.js` | 6 functions | Entry point, re-exports |
| `strategy.js` | TEAM_STRATEGIES | Level-based team composition |
| `coordinator.js` | isTeamModeAvailable, formatTeamStatus | Team management |
| `hooks.js` | assignNextTeammateWork, handleTeammateIdle | Hook handlers |

### Output Styles Directory

4 output style files in `output-styles/`:
- `bkit-learning.md` - Learning-focused response formatting
- `bkit-pdca-guide.md` - PDCA workflow response formatting
- `bkit-enterprise.md` - Enterprise architecture response formatting
- `bkit-pdca-enterprise.md` - Enterprise PDCA response formatting (v1.5.3)
