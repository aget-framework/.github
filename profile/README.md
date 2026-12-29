# AGET Framework

**AGET home:** [www.aget.dev](https://www.aget.dev/)

**Build Your Personal AGI System**\
Persistent Domain Intelligence for the CLI Coding Tools You Already Use

Build AI agents that accumulate domain expertise serving your decisions. AGET provides session continuity, shared memory architecture, and governance practices for CLI agents. Claude Code is the baseline; Codex CLI is compatible. Other tools have [documented support levels and dated validation evidence](https://github.com/aget-framework/aget/blob/main/docs/AGET_CLI_SUPPORT_MATRIX.md).

No AGET-hosted service is required. You supply the CLI runtime and its model access.

An AGET fleet is a self-built [Personal AGI System](https://www.gabormelli.com/RKB/Personal_AGI_System): a [Personal AI System](https://www.gabormelli.com/RKB/Personal_AI_System) that keeps your memory, skills and governance across sessions. Its code (Apache-2.0) and specifications are open; its internal rulings are not.

- **Work can outlast a session**: a handoff saves context for a later session.
- **The agent persists through records**: identity, memory and skills live in its working copy.
- **Scope, authority and permission are distinct**: the agent checks its mandate, the principal decides scoped authority (GO), and the execution platform applies its own permission controls.

**Solve**: Lost context between sessions, knowledge that resets daily, agents that can't learn from each other, deployment confidence across your [fleet](https://w3id.org/aget/vocab#Agent_Fleet).

[![Version](https://img.shields.io/badge/version-3.41.1-blue)](https://github.com/aget-framework/aget/releases/tag/v3.41.1)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/aget-framework/aget/blob/main/LICENSE)
[![Release Date](https://img.shields.io/badge/planned-2026--12--29-lightgrey)](https://github.com/aget-framework/aget/releases/tag/v3.41.1)

---

## What is AGET?

AGET enables AI agents that build persistent domain knowledge serving human decisions, with session continuity, shared learning, and governed autonomy across CLI tools. Think of it as the knowledge layer for your Personal AGI System.

### How It Works

- **Persistent Domain Knowledge** - Agents accumulate expertise that compounds across sessions
- **Session Continuity** - Pick up where you left off with structured memory architecture
- **Shared Learning** - Propagate insights across your fleet (`.aget/evolution/`)
- **Lifecycle Governance** - Gated releases, contract testing, deployment verification
- **Requirements-Driven** - Human-authored requirements ground testable specifications
- **CLI Support Levels** - Claude Code baseline, Codex CLI compatible; other tools follow the linked support matrix
- **Open Standard** - AGENTS.md enables ecosystem innovation
- **Hook-Ready** - Platform-native lifecycle automation through each CLI's own hook mechanism (Claude Code: `.claude/hooks/`)

### Specification-First Development

AGET brings formal requirements engineering to agent fleet management.
Requirements define principal intent; specifications define testable contracts (two-level model).

**EARS Patterns** - Write unambiguous specifications:
- **Ubiquitous**: "The system SHALL always..."
- **Event-driven**: "WHEN [trigger] the system SHALL..."
- **State-driven**: "WHILE [condition] the system SHALL..."
- **Optional**: "WHERE [feature enabled] the system SHALL..."
- **Conditional**: "IF [condition] THEN the system SHALL..."

**Contract Testing** - Check deployments against the applicable specifications before production

**Validation Framework** - Every specification includes formal validation tests

**Result**: Deploy with confidence—formal specs → validated implementations → verified deployments.

See [template-spec-engineer-aget](https://github.com/aget-framework/template-spec-engineer-aget) for specification engineering capabilities.

### Who It's For

- **Individual Practitioners** building persistent AI expertise in a specific domain
- **Power Users** coordinating specialized agents across domains
- **AI Tool Builders** wanting a governance layer for agent deployments

---

## Quick Start

### 1. Get Your Supervisor

```bash
# Clone the supervisor template
git clone https://github.com/aget-framework/template-supervisor-aget my-supervisor
cd my-supervisor
```

### 2. Open in Your CLI Tool

Open the `my-supervisor/` directory in **Claude Code**, **Codex CLI**, or **Gemini CLI**. Configure `agent_name` and `domain` in `.aget/version.json` and run the setup verification described in the [Supervisor template Quick Start](https://github.com/aget-framework/template-supervisor-aget#quick-start). Then tell your agent:

```
wake up
```

Your supervisor loads its configured identity and knowledge base. Check its wake-up report before starting work.

### 3. Create Your First Agent

Ask your supervisor to create the agent you need most:

```
/aget-create-aget developer my-dev-agent
```

The supervisor handles everything: picks the right template, configures identity, deploys skills. You now have a two-agent fleet — a supervisor and a developer.

### 4. Grow Your Fleet

Add more agents as needs emerge. **13 registered templates** are available, covering 12 core archetypes plus the worker-derived document-processor variant:

| Template | Primary Use Case |
|----------|------------------|
| [supervisor](https://github.com/aget-framework/template-supervisor-aget) | Fleet coordination (**you started here**) |
| [developer](https://github.com/aget-framework/template-developer-aget) | Code development |
| [analyst](https://github.com/aget-framework/template-analyst-aget) | Data analysis |
| [researcher](https://github.com/aget-framework/template-researcher-aget) | Research workflows |
| [architect](https://github.com/aget-framework/template-architect-aget) | System design |
| [advisor](https://github.com/aget-framework/template-advisor-aget) | Persona-based guidance |
| [consultant](https://github.com/aget-framework/template-consultant-aget) | Strategic engagements |
| [operator](https://github.com/aget-framework/template-operator-aget) | Operations/DevOps |
| [reviewer](https://github.com/aget-framework/template-reviewer-aget) | Quality review |
| [spec-engineer](https://github.com/aget-framework/template-spec-engineer-aget) | Requirements engineering |
| [executive](https://github.com/aget-framework/template-executive-aget) | Executive advisory |
| [worker](https://github.com/aget-framework/template-worker-aget) | General task execution |
| [document-processor](https://github.com/aget-framework/template-document-processor-AGET) | Document pipelines |

All templates include the **29 required universal skills** listed in the template specification, plus additional and archetype-specific skills. The shipped templates contain **38–44 installed skill definitions** each. Release-triad skills are separate from the mandated universal baseline. The presence validator checks core and all 13 templates; its result does not certify every archetype rule.

---

## Why AGET?

### Mission-Driven

Enable your agents to succeed at making their principals successful.

Success cascades from framework quality to agent effectiveness to principal outcomes:

```
Better Principal Outcomes  ← Faster decisions, deeper analysis, fewer knowledge gaps
    ↑
Principal Success          ← Practitioners deliver better work with accumulated domain expertise
    ↑
Agent Success              ← Effective augmentation with persistent knowledge and deployment confidence
    ↑
Framework Quality          ← AGET ensures governance, learning, compliance
```

**Goal**: Not just "manage agents" but enable principal success through accumulated domain intelligence and deployment confidence.

### Ecosystem Approach

AGET doesn't replace your CLI tools—it coordinates them. Works alongside Claude Code, Codex CLI, Gemini CLI to bring fleet-level capabilities: version control, shared learning, lifecycle governance.

**Complementary, not competitive**: AGET + CLI Tools work together to enable your agents.

### Open Innovation

**AGENTS.md** open standard means anyone can adopt, extend, or integrate. No vendor lock-in, no proprietary formats—just universal CLI compatibility and portable knowledge.

---

## Architecture & Technical Foundation

### 5-Layer Knowledge Architecture

Separates framework knowledge (portable) from domain knowledge (specific):

| Layer | Location | Purpose | Example Content |
|-------|----------|---------|-----------------|
| **Framework** | `.aget/` | Process patterns, learnings | `.aget/evolution/L*.md` (portable to any domain) |
| **Agent Type** | Template | Role-specific capabilities | Advisor personas, worker task patterns |
| **Instance** | `.aget/version.json` | Agent identity, config | `agent_name`, `aget_version`, `domain` |
| **Memory** | `.memory/` | Engagement state (advisors) | `.memory/clients/{id}/` relationship history |
| **Domain** | Root | Principal's work product | `sessions/*.md`, `knowledge/*.md` |

**Design principle**: Framework knowledge (`.aget/`) is portable across domains. Domain knowledge (root) is principal-owned and specific.

### Specification-Based Governance

Every agent, feature, and release is formally specified and validated:

**Specification Format**:
```yaml
# .aget/specs/EXAMPLE_SPEC_v1.0.yaml
requirements:
  R1_capability_check:
    statement: "Agent SHALL validate version.json on startup"
    validation:
      test: "Contract test test_version_file_exists()"
      threshold: "PASS required for deployment"
```

**Contract Testing**:
- 7-30 pytest-based tests per agent
- Validates: Identity, configuration, capabilities, compliance
- Runs: Pre-commit, pre-deployment, CI/CD
- Example: `pytest tests/test_contract.py -v`

**Version Compliance**:
```json
// .aget/version.json
{
  "agent_name": "my-research-agent",
  "aget_version": "3.41.1",
  "instance_type": "AGET",
  "template": "researcher",
  "migration_history": [
    "v2.9.0 -> v2.10.0: 2025-12-13",
    "v2.10.0 -> v2.11.0: 2025-12-24",
    "v2.11.0 -> v2.12.0: 2025-12-25",
    "v2.12.0 -> v3.0.0: 2025-12-28",
    "v3.0.0 -> v3.1.0: 2026-01-04",
    "v3.5.0 -> v3.6.0: 2026-02-21",
    "v3.6.0 -> v3.7.0: 2026-03-02",
    "v3.7.0 -> v3.8.0: 2026-03-08",
    "v3.8.0 -> v3.9.0: 2026-03-15",
    "v3.9.0 -> v3.10.0: 2026-03-21",
    "v3.10.0 -> v3.11.0: 2026-03-28",
    "v3.11.0 -> v3.11.1: 2026-04-04",
    "v3.14.1 -> v3.15.0: 2026-04-25",
    "v3.15.0 -> v3.16.0: 2026-05-02",
    "v3.16.0 -> v3.17.0: 2026-05-09",
    "v3.17.0 -> v3.18.0: 2026-05-17",
    "v3.18.0 -> v3.19.0: 2026-05-23",
    "v3.19.0 -> v3.20.0: 2026-05-30",
    "v3.20.0 -> v3.20.2: 2026-05-31",
    "v3.20.2 -> v3.20.3: 2026-05-31",
    "v3.20.3 -> v3.21.0: 2026-06-06",
    "v3.21.0 -> v3.22.0: 2026-06-13",
    "v3.22.0 -> v3.23.0: 2026-06-20",
    "v3.23.0 -> v3.23.1: 2026-06-20",
    "v3.23.1 -> v3.24.0: 2026-06-27",
    "v3.24.0 -> v3.25.0: 2026-07-04",
    "v3.25.0 -> v3.26.0: 2026-07-11",
    "v3.26.0 -> v3.27.0: 2026-07-18",
    "v3.27.0 -> v3.28.0: 2026-07-26",
    "v3.28.0 -> v3.29.0: 2026-08-01",
    "v3.29.0 -> v3.30.0: 2026-08-09",
    "v3.30.0 -> v3.31.0: 2026-08-15",
    "v3.31.0 -> v3.31.1: 2026-08-18",
    "v3.31.1 -> v3.32.0: 2026-08-23",
    "v3.32.0 -> v3.33.1: 2026-08-30",
    "v3.33.1 -> v3.34.0: 2026-09-13",
    "v3.34.0 -> v3.35.0: 2026-09-25",
    "v3.35.0 -> v3.35.1: 2026-10-04",
    "v3.35.1 -> v3.36.0: 2026-10-10",
    "v3.36.0 -> v3.37.0: 2026-10-17",
    "v3.37.0 -> v3.37.1: 2026-11-04",
    "v3.37.1 -> v3.38.0: 2026-11-30",
    "v3.38.0 -> v3.39.0: 2026-12-07",
    "v3.39.0 -> v3.39.1: 2026-12-18",
    "v3.39.1 -> v3.40.0: 2026-12-22",
    "v3.40.0 -> v3.40.1: 2026-12-23",
    "v3.40.1 -> v3.40.2: 2026-12-24",
    "v3.40.2 -> v3.41.0: 2026-12-28",
    "v3.41.0 -> v3.41.1: 2026-12-29"
  ]
}
```

Migration history tracked, compliance validated via contract tests.

### Universal CLI Compatibility (AGENTS.md Standard)

Open standard configuration works across all CLI coding tools:

```markdown
# AGENTS.md
version: "1.0"
agent:
  name: "my-research-agent"
  type: "researcher"
  domain: "market_analysis"
  capabilities:
    - search_literature
    - document_finding
    - analyze_data
```

No vendor lock-in: Same configuration file works with Claude Code, Codex CLI, Gemini CLI. Agent portability preserved.

### Fleet Coordination Model

```
┌─────────────────────────────────────────────────────────┐
│ PRINCIPALS                                              │
│ (Domain Practitioners)                                  │
└─────────────────────────────────────────────────────────┘
                        ↑
┌─────────────────────────────────────────────────────────┐
│ AI CODING AGENTS                                        │
│ (Workers, Advisors, Supervisors, Consultants)           │
└─────────────────────────────────────────────────────────┘
                ↑               ↑
        ┌───────────┐   ┌──────────────┐
        │   AGET    │   │  CLI TOOLS   │
        │           │←→│              │
        │ • Version │   │ • Claude Code│
        │ • Learning│   │ • Codex CLI  │
        │ • Specs   │   │ • Gemini CLI │
        │ • Govern  │   │              │
        └───────────┘   └──────────────┘
              ↑                 ↑
        AGENTS.md         Universal CLI
        (open std)        Compatibility
```

**Complementary architecture**: AGET provides governance layer. CLI tools provide execution environment. Together they enable confident multi-agent deployment.

### Agent Hierarchy

AGET templates form a deliberate authority hierarchy — agents have different levels of autonomy and accountability:

```
Supervisor  ─── Fleet coordination, escalation, cross-agent learning
    ↑
Advisor     ─── Read-only guidance (5 personas: teacher, mentor, consultant, guru, coach)
    ↑
Worker      ─── Task execution, the foundation archetype for all agents
```

**9 specialized archetypes** extend this hierarchy with domain-specific capabilities (developer, analyst, architect, researcher, operator, executive, reviewer, spec-engineer, consultant). The registered document-processor template is an additional worker-derived variant. Each inherits from worker and can operate alongside advisors or under supervisor coordination.

The **[supervisor template](https://github.com/aget-framework/template-supervisor-aget)** manages fleet-level operations: agent review, learning propagation, issue escalation, and cross-agent coordination. **Recommended starting point** — start with a supervisor, then use it to create your fleet agents.

---

## Key Features

### Version Control

Track agent identity, manage upgrades, ensure compliance:
```json
// .aget/version.json
{
  "agent_name": "my-research-agent",
  "aget_version": "3.41.1",
  "instance_type": "AGET",
  "template": "researcher",
  "domain": "market_analysis"
}
```

Version progression: v2.5 → v2.6 → v2.7 → v2.8 → v2.9 → v2.10 → v2.11 → v2.12 → v3.0.0 → v3.1.0 → v3.2.0 → v3.2.1 → v3.3.0 → v3.4.0 → v3.5.0 → v3.6.0 → v3.7.0 → v3.8.0 → v3.9.0 → v3.10.0 → v3.11.0 → v3.11.1 → v3.12.0 → v3.13.0 → v3.14.0 → v3.14.1 → v3.15.0 → v3.16.0 → v3.17.0 → v3.18.0 → v3.19.0 → v3.20.0 → v3.20.2 → v3.20.3 → v3.21.0 → v3.22.0 → v3.23.0 → v3.23.1 → v3.24.0 → v3.25.0 → v3.26.0 → v3.27.0 → v3.28.0 → v3.29.0 → v3.30.0 → v3.31.0 → v3.31.1 → v3.32.0 → v3.33.1 → v3.34.0 → v3.35.0 → v3.35.1 → v3.36.0 → v3.37.0 → v3.37.1 → v3.38.0 → v3.39.0 → v3.39.1 → v3.40.0 → v3.40.1 → v3.40.2 → v3.41.0 → **v3.41.1**
Migration history tracked, contract tests enforce compliance.

### Shared Learning

Propagate insights across your fleet:
```markdown
# .aget/evolution/L315_pattern_discovered.md
## Problem: Agents duplicated work (no shared context)
## Learning: Centralize learnings in .aget/evolution/
## Protocol: Pattern deployment across fleet
```

Collective intelligence: Fleet gets smarter together, not individually.

### Lifecycle Governance

Gated releases with human supervision:
- Incremental go/no-go decision points
- Contract testing (deployment verification)
- Evidence-based planning
- Honest gap recording (prediction accuracy is metric)

### Universal CLI Compatibility

AGENTS.md configuration works across:
- ✅ Claude Code (primary)
- ✅ Codex CLI (supported)
- ✅ Gemini CLI (supported)
- ⚠️ Cursor, Aider (experimental)
- ✅ Any CLI tool supporting configuration files

No tool lock-in. No vendor-specific formats. Just open standards.

---

## What AGET Solves

### Session Continuity

**Pain**: "I explain the same context every session"

Your AI agent forgets everything between sessions. You waste the first 10 minutes re-explaining project history, decisions made, and work in progress.

AGET's lifecycle protocols preserve context across sessions automatically. Wake-up loads previous state; wind-down captures decisions for next session.

[See it in action: Session protocols](https://github.com/aget-framework/aget/blob/main/docs/TEMPLATE_STRUCTURE_GUIDE.md)

### Multi-Agent Coordination

**Pain**: "My agents don't know about each other"

You have 5 agents across 5 projects. They duplicate work, contradict each other, and can't share what they've learned.

AGET's fleet management coordinates agents with supervisor/worker patterns, shared configuration, and learning propagation across your entire agent fleet.

[See it in action: Fleet templates](https://github.com/aget-framework/template-worker-aget)

### Accumulated Expertise

**Pain**: "My AI doesn't get smarter over time"

You've been working with AI tools for months. They've helped solve hundreds of problems. But they haven't learned anything — no patterns captured, no lessons retained, no expertise compounding.

AGET's evolution tracking captures decisions, learnings, and patterns as permanent, searchable knowledge. Your agent gets more effective with every session.

[See it in action: Learning architecture](https://github.com/aget-framework/aget/blob/main/docs/LAYER_ARCHITECTURE.md)

### Tool Portability

**Pain**: "I'm locked into one tool"

Cursor today, Claude Code tomorrow, Windsurf next month. Your agent configuration shouldn't be hostage to vendor choice.

AGET works across all major CLI coding tools with a single AGENTS.md configuration. No vendor lock-in.

**Supported**: Claude Code, Codex CLI, Gemini CLI

[See the standard: AGENTS.md](https://github.com/aget-framework/template-worker-aget/blob/main/AGENTS.md)

### Audit Trail

**Pain**: "I can't explain what the AI decided"

Compliance asks: "Why did the AI make that choice?" You have no answer—just an endless chat transcript.

AGET's gated workflows and evolution tracking create an auditable trail of decisions, rationale, and outcomes. Every significant decision documented with PROJECT_PLAN pattern.

[See it in action: Governance patterns](https://github.com/aget-framework/aget/tree/main/docs)

---

## Documentation

- **[Versioning Guide](https://github.com/aget-framework/aget/blob/main/docs/VERSIONING.md)** - Version system and compatibility
- **[Upgrade Guide](https://github.com/aget-framework/aget/blob/main/docs/UPGRADING.md)** - Safe upgrade procedures
- **[Releases](https://github.com/aget-framework/aget/blob/main/docs/RELEASES.md)** - Release process and quality standards
- **[Version History](https://github.com/aget-framework/aget/blob/main/docs/VERSION_HISTORY.md)** - Selected release history and coverage gaps
- **[Template Structure Guide](https://github.com/aget-framework/aget/blob/main/docs/TEMPLATE_STRUCTURE_GUIDE.md)** - Understanding agent templates
- **[Layer Architecture](https://github.com/aget-framework/aget/blob/main/docs/LAYER_ARCHITECTURE.md)** - Template inheritance and layer architecture

---

## Differentiators

### vs Agent Runtimes (LangChain, MetaGPT)

**AGET**: Human-supervised coordination (not autonomous)
**Them**: Autonomous execution runtimes
**Difference**: AGET brings governance and learning to CLI tools you already use

### vs ALM Platforms (AgentOps, Salesforce ALM)

**AGET**: Lightweight, zero-infrastructure (markdown + git)
**Them**: Cloud platforms, observability infrastructure
**Difference**: AGET works locally with no servers, no overhead

### vs Raw CLI Tools (Claude Code, Cursor alone)

**AGET**: Fleet coordination, shared learning, version control
**Them**: Single-agent, no versioning, no cross-agent learning
**Difference**: AGET enables coordination across tools and agents

---

## Release History

### v3.41.1 (Current) - The next session names the work you left open

**Planned publication**: 2026-12-29

- Wind down now asks for each open step under `## Pending Work`, your own included, and wake-up shows them. After finishing a listed step, wind down again, or the next wake-up may still list it.
- Wake-up lists your open goals from `governance/GOALS.md`.

### v3.41.0 - One closing line with one meaning

**Released**: 2026-12-28

- You can close a session with `/aget-close-session --time-box M --retro --observations`, and each option has one written meaning. An option the text does not know is named, not guessed.
- The migration kit's launch plan no longer loses the names of files reached through another file.

### v3.40.2 - Sign-off commits only the files you added

**Released**: 2026-12-24

- In six templates, wind-down and sign-off commit only the files you added with `git add`. Before, both committed every file that Git does not ignore, a `.env` file included, and sign-off sent them.
- Faults by which the clean-up, installer, organizer, migration and generator scripts lost a person's files are repaired. The release notes name the important cases that remain.
- An existing agent or project keeps its old scripts, and its sign-off goes on sending every file, until they are replaced; the release notes say how. If an old sign-off ever sent a password or key, replace it.

### v3.40.1 - Two fixes

**Released**: 2026-12-23

- The supervisor and spec-engineer templates' README setup step shows the domain their own tests accept.
- An upgrade no longer adds four files that the release does not list to a member that lacks them.

No breaking change.

### v3.40.0 - Hardening

**Released**: 2026-12-22

- An upgrade names the release's own tests that a member holds, and the member runs them.
- The upgrade instructions show which security scan a member's own CI declares. They do not run it.
- Supervisors get a weekly friction page with a line for the principal's choice.
- In the 13 templates, Bandit rule B324 no longer reports the MD5 file fingerprints.
- Contributors sign off every commit in a pull request.

No breaking change.

### v3.39.1 - Four bug fixes

**Released**: 2026-12-18

- A security scan no longer flags the friction review's git blob id call.
- In a git repository, a retried friction capture repairs a missing recovery mark or is refused, and the hook reads one stable client event ID.
- A second wind-down in the same minute no longer overwrites the earlier session record.
- Core only: the MD5 fingerprint in `fleet_scope.py` is marked as not a security hash.

No new capability and no breaking change.

### v3.39.0 - Local friction capture and ranked review

**Released**: 2026-12-07

- Capture friction in the reporting Aget and carry its ID into triage. Repeating a decision counts the event once.
- Supervisors can review ranked causes and see which members still have pending or unreadable records.

### v3.38.0 - Wind-down adoption and migration checks

**Released**: 2026-11-30

- Supervisors adopt the delivered wind-down (verified denominator, skipped-check count, pending-work Markdown) into canonical wind-down, and the migration kit recognizes an exact delivered version of a file before it classifies a member's lines. Supported upgrade routes are listed in the release notes.
- The tag is cut only after a producer copy proof on real copies of the starting states passes, with negative controls and an outside review; each receiving supervisor proves the upgrade again at adoption. Fixes that proof found are listed in the release notes.

### v3.37.1 - Same-day release adoption

**Released**: 2026-11-04

- From the previous release, v3.37.0 (published 2026-10-17 UTC), this patch makes one fix to the migration kit for supervisors: with no adoption policy file, its release-age check reports `ADOPT NOW` on the day a release is published instead of waiting seven days. The ruled default is zero days; the previous release disclosed the seven-day value as a correction.
- Templates change only their version identity; the fix is in the core framework's migration kit, which is not a template payload. Supervisors that use the kit copy it again from a core clone at the new tag; others need take no action. Regression tests fail if the seven-day default returns. Real-fleet deployment is unverified; publication does not itself establish receiver acceptance.

### v3.37.0 - Receiver fixes and runner pin

**Released**: 2026-10-17

- From the previous release, v3.36.0 (published 2026-10-10 UTC), this release fixes receiver-side issues. In core and all 13 templates, tests no longer inherit the caller's git location, and wind-down reports a health-check timeout or crash instead of hiding it behind a pass.
- Launch checks active and archived scope records: a scope approval alone cannot authorize a launch, and old-format records block it until retired. Policy review, fleet-skew and post-apply halt checks become explicit steps. Install the kit from pinned core, separately from templates; templates do not receive it.
- CI in core and in the 12 templates that have a CI workflow pins its runner image and its checkout and setup-python action versions; template copies filter compiled caches. Hosted CI passed at the published commit of every repository that has a CI workflow (13 of 14). Real-fleet deployment is unverified; publication does not itself establish receiver acceptance.

### v3.36.0 - Fleet migration kit for supervisors

**Released**: 2026-10-10

- From the previous release, v3.35.1 (published 2026-10-04 UTC), adds a migration kit that a supervisor runs to move its fleet to a new release batch by batch: prepare, rehearse on copies, apply, launch, check, push and read the fleet's state. A supervisor copies the kit from a core clone; templates do not receive it.
- The fleet migration procedure gains the kit's batch procedure and a blocking close-out gate. The kit's push, and its launch when run without the `--copy-root` option, check for a line typed by the supervisor's principal. The release notes state what these checks do not enforce.
- The kit was exercised with one command-line tool (Claude Code) on 3.34.0 to 3.35.0 content. The second outcome test took two worker fixtures from 3.35.1 to v3.36.0 through apply, launch, push to local remotes and the ledger; its result was FAIL on P3 (principal-line count) and P6 (principal-wait time), accepted as named limits under weekly-train:R59. Real-fleet deployment is unverified; publication does not itself establish receiver acceptance.

### v3.35.1 - Weekly train

**Released**: 2026-10-04

- The first weekly train: it ships the six content pull requests that reached main after 3.35.0, and adds no other code.
- The topic-study script no longer reports a novel topic when its relevance floor hid every hit; it reports the hidden count instead, in core and all 13 templates.
- Publishes a plain-language decision log and refreshed public requirements, and adds a prose rule for how grounded terms are displayed.
- Six templates now ship the Apache 2.0 licence file their README declares.

### v3.35.0 - Receiver correctness

**Released**: 2026-09-25

- Proposed actions now say whether they move the outcome or only its measurement, and the deferral scan reads handoff documents on disk from configurable locations.
- The strict close gate runs in Agets created from templates: the lifecycle module and specification ship with the gate, and the close-project skill passes the arguments it requires.
- Specifies CI host independence (advisory), with a partial automated check that the suite runs on a GitHub-hosted runner from a fresh checkout.
- Provides tag-bound deployment instructions; publication does not itself establish receiver acceptance.

### v3.34.0 - Evidence-bound release and receiver verification

**Released**: 2026-09-13

- Adds receipt continuity, receiver conformance and host-layout checks with explicit limits when evidence is unavailable.
- Introduces a payload lint ratchet, capability-retention checks and runtime/voice evidence bindings.
- Carries an independently accepted repair successor and explicitly discloses inherited regression-coverage limitations.
- Provides tag-bound deployment instructions; publication does not itself establish receiver acceptance.

### v3.33.1 - Receiver-visible integrity

**Released**: 2026-08-30

- Adds the required external-fleet context to the tag-bound receiver handoff.
- Publishes complete v3.33.1 deployment and migration artifacts at the immutable core tag.
- Brings the document-processor template's skill routing and write scope into governed conformance.
- Moves all thirteen templates to one coherent v3.33.1 release identity.
- Updates every governed organization-homepage release surface to v3.33.1.

### v3.33.0 - Integrity before clock

- Publishes only validated canonical patterns, preserving the boundary between shipped framework content and deferred instance controls.
- Adds archetype parity reporting that compares the authoritative register with consumers, templates, and declared fleet roles, naming unavailable inputs explicitly.
- Adds self-assessment conformance detection for rejected unlanded content, controls without actuators, and L-document index incoherence.

### v3.32.0 - Truthful Release Evidence
**Released**: 2026-08-23

- Cadence instrument now rejects an unresolvable explicit source (exit 2, UNAVAILABLE) instead of silently measuring a different repository, and discloses which resolution rule selected the subject it measured.
- Deprecation removal check reports pass/fail/unavailable over a real public registry (governance/DEPRECATIONS.md ships), with unavailability reflected in the exit code.
- Core-only corrective release: two items, no breaking changes, no migration required; templates do not ride this cycle.

### v3.31.1 - Receiver-Safe Close Gates

**Released**: 2026-08-18

- Shipped a receiver-safe close-gate correction with consistent human and JSON decisions.
- Made lifecycle writes validate before atomic replacement, preserving rejected target bytes.
- Added an immutable package manifest, clean-room receiver oracle, and public-only migration path.
- Published the bounded v3.31.1 assurance exception without waiving receiver verification.

### v3.31.0 - Ship What Was Already Built

**Released**: 2026-08-15

- Promoted five verification instruments to canonical, each with its test.
- Repaired the promotion leg: fixture-dir assumption, live-registry skip, instance-scoped regression.
- Made every shipped skill selectable by its description.

### v3.30.0 - Portable Skills, Continuous Cadence

**Released**: 2026-08-09

- Added a bounded, digest-addressed package for the wake-up, study-topic, and save-state Agent Skills.
- Shipped an executable conformance check and a documented manual path for compatible clients.
- Disclosed that hooks, permissions, release gates, and structural enforcement do not travel with the package.

### v3.29.0 - Repair release truth and reduce principal decision work

**Released**: 2026-08-01

- **Release truth**: Producer, distribution point, received state, and downstream behavior are now independent evidence predicates.
- **Principal decision work**: One governed view renders scope, rulings, clients, deadline, and delivery boundary without manual artifact joins.
- **Codex-native operation**: Wake-up, study-topic, and save-state are discoverable as Codex skills with explicit recovery behavior.

### v3.28.0 - Make the gates fire

**Released**: 2026-07-26

- ✅ **Gates that fire without being asked** — a `PreToolUse` hook runs the release battery and the release-quality gate at the moment of `git tag` or `push --tags`, and refuses the act if either fails. Before v3.28 these ran only when an agent remembered to run them.
- ✅ **A release score can no longer certify itself** — the quality score must declare an independent verification leg that resolves: a registered verifier, evidence carrying findings prose, and a recorded claims-under-test step. A bare verdict is not a landed leg.
- ✅ **Refusals leave a trace** — every gate refusal appends to a firing ledger that records whether the control fired unbidden or was run by hand. The distinction is the evidence.
- ✅ **A traceability floor that moves** — the long-standing 80% figure was a pilot aspiration in its own source comment, never met. Replaced by a ratified floor that ratchets each minor release, blocking regression instead of blocking everything.
- ✅ **Four defects found by executing gates rather than reading them** — release metadata dates that were never bumped, a research tool advertising a specification tier it never searched, issue counts saturating silently at a page cap, and a contract suite that could not pass its own timeout.

### v3.27.0 - Finish & Verify

**Released**: 2026-07-18

- ✅ **Rung-4 behavioral migration verification** — a migration now proves it *runs*, not just landed: mandatory Behavioral Smoke probes on the executed surface, post-payload test suite, dual-basename parity; pilot confirmations require a behavioral result, not a disk receipt.
- ✅ **3-axis tag-payload coherence** — the release gate now sweeps all 14 origins at their tagged trees and checks executed-surface declarations (`DEPLOYMENT_SPEC` carries the first binding set); found a real gap on its first run.
- ✅ **"Corrections since tag" single surface** — one write per post-tag fix (`handoffs/CORRECTIONS_vX.Y.Z.md`); guidance surfaces point, never duplicate. Exercised same-day by its own release (3 rows).
- ✅ **Honest portfolio-completion signals** — exit-condition tick-state becomes a maintained signal (CIS-010), and capability share is measured among finite work only (CIS-008 Achieve-only): the checks stop punishing *finishing*.
- ✅ **L-doc ID injectivity restored** — 10 collided lesson files renumbered with a tombstone registry; the collision health-gate fails on recurrence.
- ✅ **Universal-skill conformance 14/14** — canonical core and every template now ship their archetype's full skill set.
- ✅ **Transactional Execution doctrine** in every template `AGENTS.md` — results-first sessions, no option-menu ceremony, one-line genuine gates.

### v3.26.0 - Signals & Contracts

**Released**: 2026-07-11

- ✅ **Release-currency signal at wake-up** — an agent now learns at session start when its framework version is behind the latest release (one line when behind, silent when current, fail-soft offline). Adopter note: use the shipped `gh api` form; `gh release view` hangs under non-tty subprocess.
- ✅ **Extension hooks for `health_check.py` + `study_topic.py`** (`*_ext.py:post_*`) — local additions get a supported surface that upgrades never overwrite, ending the fork-or-halt dilemma observed in fleet migrations.
- ✅ **Three-state check contract** — every check reports PASS / FAIL / **UNREACHABLE** distinctly; "couldn't check" stops masquerading as "checked and clean" (a fleet-wide checker had silently degraded for two releases).
- ✅ **Verify-before-claim coverage matrix** — four claim channels, each with an owning gate: pre-filing dedup/existence probes (`/aget-file-issue`), a has-it-run gate blocking COMPLETE on execution-evidence-free mechanisms (`/aget-close-project`), a spec-registered conversational pre-assertion gate (CAP-SESSION-015), and lesson-propagation wiring (`/aget-record-lesson`).
- ✅ **`study_topic.py` search contract** — output declares which surfaces were searched and which deliberately not; token-boundary matching, ranking rebalance, relevance floor (7 audited defects closed).
- ✅ **Release-integrity hardening** — tag-payload coherence gate (post-tag repairs can't silently diverge from the tag); deployment spec **tag-reachable** (closing v3.25.0's disclosed lapse); first exercised deprecation rehearsal under the newly adopted N-2 policy; permission-QUALITY check (bare write-capable grants warn even at green counts).
- ✅ **Terminal-state vocabulary** — IMPLEMENTED-AWAITING-DEPLOYMENT-EVIDENCE and kin make "built but not deployed" an honest, representable plan state.

### v3.25.0 - Grounded Entities & Trusted Releases

**Released**: 2026-07-04

- ✅ **AGET_ENTITY_DIMENSION_SPEC v0.1.0** (canonical) — first spec that normatively binds vocabulary by `aget:concept/` URI (7 entity-characterization dimensions, self-demonstrating), with conformance validator `validate_entity_dimension.py` (16 V-tests). The reusable template for the ontology-spec-binding program.
- ✅ **AGET_FRICTION_SPEC v1.0.0 Active** — graduated from draft after non-author forward-validation; friction capture now stamps a triage value-class (`owed` fail-safe) so healthy controls are structurally protected from "cleanup".
- ✅ **aget-ask v1.0.0** (SKILL-045, production) — entropy-reducing clarification/followup skill with altitude filter; canonical + all 13 templates.
- ✅ **Computed release integrity** — "RELEASED" is computed, never asserted: binary Definition-of-Done gate wired into the plan-close path (blocks on red), closure-substance detection, received-state V-tests, reliance self-attestation at wake-up, migration guidance reachable *at the tag*. This release ran under its own new gates — and they drew blood (3 pre-green remediations).
- ✅ **`study_topic.py` repair** — live plans no longer render `[inactive]`; knowledge/ + ontology/ join the KB search surface.
- ✅ **Reliance-only template conformance** — all 13 templates payload-verified, bumped, and **tagged v3.25.0** (first tagged template release since v3.9), carrying an `@aget-canonical-specs` reference line instead of spec copies.

### v3.24.0 - Reliance & Boundaries

**Released**: 2026-06-27

- ✅ **R-BND-001 — Boundary & Reliance Requirements** (canonical) — a cross-boundary reliance must be principal-owned, single-source, version-pinned, verified *meets-declared-minimum* (not parity-to-template), and drift-detectable.
- ✅ **Skill-reliance manifest framework feature** — a release-pinned `{S}`/`{O}`/`{D}` reliance contract any AGET can declare and self-check (governed schema + generic validator).
- ✅ **AGET_HOST_RUNTIME_SPEC v1.0.0** — host-filesystem layout standard (lifecycle-class separation, record/exhaust tier boundary, deployed-copy decoupling); conformance activates at first node deployment (ADR-007).

Theme advanced-not-completed; friction-handling triage staged to a following cycle. Core `aget/` only (template fan-out is a follow-up).

### v3.23.1 - Goal Tier (canonical) + Close-Authorization Guard

**Released**: 2026-06-20

- ✅ Goal Tier promoted to canonical core (`AGET_GOAL_SPEC` + `/aget-create-goal` / `/aget-propose-goals`) + the close-authorization guard (built but not shipped in 3.23.0) lands in `aget/` with template propagation.

### v3.23.0 - Goal Tier (preview)

Goal Tier (preview): `aget-create-goal` + `aget-propose-goals` skills in canonical core. Minor, no breaking changes. (Canonical spec promotion + a close-time authorization guard land in 3.23.1.)

### v3.22.0 - Skill-Support Delivery + Verify-at-Point-of-Use + Hygiene

**Released**: 2026-06-13

- ✅ **`deploy_skill.py`** — governed surgical skill deployer (per-skill filter, push-window guard, live gap re-derivation). Principle: *distribute ≠ homogenize*.
- ✅ **`check_claim_freshness.py`** + **`check_skill_coherence.py`** — verify-at-point-of-use gates (citation freshness, skill-frontmatter↔tree coherence). Principle: *propagation SHALL carry a paired point-of-use verify*.
- ✅ **`validate_spec_binding.py`** — ONTOLOGY-SPEC-BINDING validator-half.
- ✅ **`/aget-propose-actions` v1.8.0** — Step 3.5 Self-Critique (10-point checklist) + Type column; propagated to all 13 templates.

No breaking changes. First deliberately-ambitious minor cycle (instrumented capacity experiment).

### v3.21.0 - Always-On Fleet Operations (governance-scoped)

**Released**: 2026-06-06

- ✅ **Unattended-autonomy specification** (`AGET_UNATTENDED_AUTONOMY_SPEC` v1.0.0) — 8 EARS requirements bounding what an agent MAY do unattended (scheduled/headless/always-on) vs MUST escalate. Ships the governance artifacts; the operational runtime is deferred to v3.22 (artifact-now / operations-later).
- ✅ **`check_initiatives.py`** — read-only initiative-portfolio rollup (inventory, anomaly, staleness, cohort clusters).
- ✅ **`/aget-create-initiative`** promoted to canonical core (STRICT, D71) — closes the verb-pair gap with `/aget-propose-initiative`.

No breaking changes.

### v3.20.3 - C-P3 Correctness Fix

**Released**: 2026-05-31

- ✅ **C-P3 silent-skip fixed (#1553)** — `check_structural_skill_frontmatter` now warns on an *absent* D71-STRUCTURAL skill instead of false-cleaning. Propagated to all 13 templates before fleet rollout (fix-once-not-N).

### v3.20.2 - Consumer-Surface Delivery

**Released**: 2026-05-31

- ✅ **C-F1/C-P1/C-P3 delivered to all 13 templates** (0/13 → 13/13, verified by the consumer's own check) — v3.20.0 advertised these but they had not reached the templates consumers pull.
- ✅ **C-P1** `close_gate_check.py`, **C-P3** `check_structural_skill_frontmatter`, **C-F1** `/aget-propose-actions` presentation — now present fleet-wide.

> **No breaking changes.** Version-bump-only. Tier-2 (blocking reachability gate) + Tier-3 (canonical skill source-of-truth) deferred.

### v3.20.0 - Debt Paydown + Structural-Guard Deployment + Functional Capability

**Released**: 2026-05-30

- ✅ **`/aget-propose-actions` presentation enhancement** — evidence column + ▶ recommendation line + ⚠ decisions-needed callout on the highest-frequency session surface.
- ✅ **Structural guards deployed** — close-gate conformance check (blocks COMPLETE on unchecked V-tests), health/wind-down signal-class severity, "verify with the consumer's own check" rule.
- ✅ **Debt paid down** — citation-resolution remediation (R-REL-044 / CAP-REL-035) clears published-surface 404s; duplicate `CAP-REL-035` declaration fixed (`AGET_RELEASE_SPEC` NONE → L5); citation validator `.aget/specs/` resolver fixed.

> **No breaking changes.** Existing instances upgrade by version-bump only. DEPLOYMENT_SPEC inherits v3.16.0 (no contract change).

### v3.19.0 - Discipline + Healthy Friction Codification

**Released**: 2026-05-23

- ✅ **`/aget-propose-actions` Step 2.7 + Step 2.8** (REQ-PA-013/014/015): audit-after-synthesis pre-check (L980) + authorization-shape pre-check distinguishing agent-mode REFUSE (L976/L979 NBA-fill) from principal-mode ACCEPT. The cycle's anti-confabulation / authority-shape disciplines land as **enforced structure**, not prose advice.
- ✅ **`AGET_ISSUE_GOVERNANCE_SPEC` v2.2.0** (prior authoring project): issue `routing_mode` ∈ {direct, supervisor_intake, supervisor_editorial, lesson_first} (CAP-ISSUE-009..014 + V-ISSUE-015..020) + ADR-021 Amendment 1.
- ✅ **gh#1476 Healthy Friction codification**: SOP point-of-use channel (`SOP_scope_lock_ceremony` v1.3.0 §G1.AUDIT + `SOP_release_process` v1.50). No new L-doc (anti-banner-inflation).
- ✅ **L983 over-application scope discipline**: the L735 push-window banner now carries an explicit `aget-framework/*`-only scope qualifier.

> **No breaking changes.** Tier 2 PCRV citation-resolution remediation re-baselined to v3.20 (priority carry); CAP-REL-032/033 formally RECLASSIFIED → Spec-Landed/Implementation-Optional.

### v3.18.0 - Substrate Hygiene + Memory-Layer Self-Application

**Released**: 2026-05-17

- ✅ **`AGET_MEMORY_SURFACE_SPEC` v0.2.0 canonical promotion** (T1.16 + T2.37): Codifies harness-vs-KB taxonomy per L335; R-MS-001..007 + V-MS-001..008 + CAP-MS-001..003 at LANDED rigor. Keystones the L908 family memory-layer closure.
- ✅ **Verb Registry Currency** (T1.9 = prior authoring project, 8-gate sub-plan): 37 Active + 4 Reserved verbs + 11 §Hierarchy Decisions pairs (incl. `analyze ⊂ check`, `scan ⊂ study`, `update ⊂ enhance`). `SOP_verb_registry_maintenance.md` v1.0.0 + `audit_verb_registry.py` drift-detector. Closes INIT-FRAMEWORK-COHERENCE Stream 2.
- ✅ **Homepage Fork C Hybrid** (T1.12, 8-gate sub-plan): org-profile inline releases bounded v3.10+; 14 pre-v3.10 entries archived; `## Roadmap` → `## Release History`; `release_homepage_update.py` ADR-008 Generator. **L941-L944 cluster closed structurally**.
- ✅ **`/aget-create-initiative` Strict promotion** (T2.46): D71 verb-pair gap closed. Direct authoring of `planning/initiatives/INIT-*.md` now PROHIBITED unless skill invoked. Three Strict skills now.
- ✅ **L961 multi-channel structural defenses** (Gate 4): Channel 1 AGENTS.md §HANDOFF-Deferral Discipline + Channel 2 SKILL-024 v1.4.0 REQ-PA-012 + Channel 4 wake_up.py `get_active_handoffs()`. 4/5 channels LANDED (Channel 5 deferred v3.19). Exceeds L467 ≥2 multi-channel requirement.
- ✅ **Cycle-novel discipline: Honest Defect Acknowledgment**. At Gate 1.5, agent refused to confabulate 24 trim decisions when LOCK ceremony's IN-composition was not persisted on-disk. L964 prevention fired correctly against its author's own work. Tier 2 ships PARTIAL (3/18 LANDED) by honest acknowledgment of DEFECT-2/4; ~85 forward-routables documented to v3.19.

**Tier 1 LANDED rate: 15/17 = 88%** (exceeds H-V318(a) target by 23pp). **H-V318(b) RESOLVED** via L961 multi-channel coverage. Spec-fault carry: gh#1179 + gh#1180 OPEN per L708 annotation. CAP-REL-032 + CAP-REL-033 second-grace-extended to v3.19 with explicit IMPLEMENT commitment.

### v3.17.0 - Theme C3: Canonical Coherence + Structural Self-Conformance

**Released**: 2026-05-09

- ✅ **`framework-manager` agent archetype** (T1.7, Q4=A.2): Coined to close the self-classification gap for agents whose role is canonically managing the framework's public repos. 6-site multi-site equality propagation (`identity.json` + `version.json` + `CHARTER` + `SCOPE_BOUNDARIES` + `AGENTS.md` + ontology C610 FrameworkManagerArchetype). Theoretical basis: Stewardship Theory of Management (Davis, Schoorman & Donaldson 1997).
- ✅ **CAP-REL-030 + CAP-REL-031 IMPLEMENTED** (T1.1 + T1.2): Closes v3.16 sleeping CAPs (Post-Release CHANGELOG Validator + Post-Release Tag Validator). Empirical run against v3.16.0 reference: 14/14 PASS. CAP-REL-032 + CAP-REL-033 grace-extended to v3.18.0 (Q1=B; R-DEP-011 rationale in `governance/POLICY_deprecation.md` Active Grace Extensions).
- ✅ **Sibling-quadruple spec authoring** (Tier 2, calibrated rigor): T2.18 `SOP_scope_lock_ceremony.md` v1.0.0 LANDED (codifies the very 4-gate ceremony executed at v3.16+v3.17 lock events — Theme C3 self-conformance demonstrated structurally); T2.19 `AGET_SKILL_LIFECYCLE_SPEC` v1.0.0 LANDED with full V-test authoring (Q-G1.5-2=B principal Decide rejected v3.16 SPEC-LANDED-IMPL-DEFERRED precedent — NO sleeping CAPs at V-test layer); T2.20 `AGET_FLEET_UPGRADE_SPEC` v0.1.0 DRAFT (calibrated demote per L103); T2.23 `AGET_TASK_ROUTING_SPEC` v0.1.0 DRAFT (calibrated demote).
- ✅ **`scripts/health_check.py` substance-aware evolution check** (T1.8, gh#1211): Closes L656 check-by-shape vs check-by-substance gap. Thresholds: WARN at non_ldoc_count > 2× l_doc_count; CRITICAL at non_ldoc_count > 10× l_doc_count OR byte_size > 100 MB.
- ✅ **`SOP_release_process.md` v1.32 → v1.45** (T1.5 + T1.6): H-RHSC-001 G3+G4 SOP wiring; V-G7.x broadened from presence-style to multi-condition correctness; explicit RELEASE_REPOS array (closes case-sensitive bash glob silently skipping `template-document-processor-AGET`).
- ✅ **V-test scope-of-validation as second axis of correctness** (Theme C3 empirical ratification): v3.16's #1 lesson (correctness-not-presence) extended with a second axis — declared scope of a V-test must equal the actual canonical-artifact universe. Three in-cycle V-test recurrences (T1.7, G2, G4) plus two post-publication recurrences (org-profile, AGET_DELTA chronic-17) ratify the pattern.

### v3.16.0 - Framework-Discipline Cluster Closure + Wave-1A Spec Contracts + /aget-go Production

**Released**: 2026-05-02

- ✅ **`/aget-go` (SKILL-048 v1.0.0)**: Healthy Friction primitive promoted to production — the framework's first explicit middle ground between Advisory (no friction) and Strict (hard block). Mandatory verification of the principle triad (spec+verify-first, coherence-next, evidence-driven). Authorization-only by design — does not execute the authorized work, preserving Two-Level Model separation (L742).
- ✅ **Wave-1A post-release spec contracts** (CAP-REL-030/031/032/033): Post-Release CHANGELOG / Tag / Badge-Parity / Contract-Test validators specified. Shipped as **SPEC-LANDED; IMPLEMENTATION DEFERRED v3.17** with R-DEP-010 grace-period annotation per ADR-007 (No Test Theater) — honest spec-truthfulness over aspirational "LANDED."
- ✅ **Knowledge-tier isolation skeleton** (CAP-SEC-007): Four-tier trust model contract (T0 confidential / T1 internal / T2 shared / T3 external) and `.agetignore` skeleton at canonical `aget/` root. Theoretical basis: Least Privilege, Bell-LaPadula, Mandatory Access Control. Hook implementation deferred v3.17.
- ✅ **Framework-discipline cluster closure** (L908+L909+L910+L912+L913+L914+L916): Seven-member cluster representing surfaces where narrative-discipline outpaced structural-discipline. Each member made detectable and structurally fixed (or carrying explicit v3.17 commitment).
- ✅ **Universal-skill mandate recalibration** (CAP-TPL-016-04): 32 → 29 universal skills. Three release-triad skills graduated from universal baseline to release-execution archetype catalog (CAP-TPL-016-07).

### v3.15.0 - Two-Level Model Coherence + Security Hardening + Weekly Cadence Formalization

**Released**: 2026-04-25

- ✅ **`/aget-enhance-health` (SKILL-049 v1.0.0)**: 7-phase health remediation — canonical `check → enhance` pipeline. Deployed to all 13 templates.
- ✅ **AGET_SECURITY_SPEC v0.2**: First dedicated security spec — 8 CAP-SEC contracts (boundary enforcement, input validation, information disclosure, dependency integrity, authority overstep, scope creep, output contamination, autonomous action bounds).
- ✅ **AGET_BUDGET_GRAMMAR_SPEC v0.2**: Budget grammar formalized — 4 CAP-BGG contracts.
- ✅ **CAP-REL-029**: Pre-release gate checklist as testable EARS requirement.
- ✅ **POL-REL-001**: Weekly Saturday release policy formalized from 6-release empirical record (v3.10–v3.15).
- ✅ **ADR-022**: Breaking-change policy ratified — codifies Q3=(b) interpretation.
- ✅ **`verification/validate_archetype_skills.py`**: Promoted to canonical `aget/verification/` — mechanically enforces universal-skill mandate (CAP-TPL-016-04).
- ⚠️ **Breaking: BC-001** — v3.14 dual-read shim removed; code reading `aget_`-prefixed field names from `version.json` (which don't exist) now breaks. See [BREAKING_CHANGES_v3.15.md](https://github.com/aget-framework/aget/blob/main/docs/BREAKING_CHANGES_v3.15.md).
- ⚠️ **Breaking: BC-002** — `--fix` flag removed from skill surfaces. Replacement: `/aget-enhance-health`.

### v3.14.1 - #979 Installer Partial-Propagation Hotfix

**Released**: 2026-04-18

- ✅ **Surgical 4-repo bump**: aget/ core + advisor/developer/spec-engineer templates. `installer/install.py` now references `scripts/health_check.py` (was stale `housekeeping_protocol.py` from partial #979 propagation in v3.11.1). Restores CI green on the 3 affected templates. Other 10 templates remain at v3.14.0.
- ✅ **No breaking changes. No new deprecations.**

### v3.14.0 - v3.13 Loop Closure + Scope-Lock Discipline

**Released**: 2026-04-18

- ✅ **CAP-REL-028 Upstream Deployment Feedback spec** (REQ-REL-F-009): Formalizes the feedback channel from fleet agents back to framework when deployment reveals gaps (L827). Closes the deployment→framework feedback loop.
- ✅ **DEPLOYMENT_SPEC_v3.13.0.yaml + v3.14.1.yaml**: Template baselines + reconciliation steps for fleet upgrade. Pairs with SOP Phase 2.5 deployment artifact sync.
- ✅ **Skill Telemetry Logger** (`log_skill_invocation.py`): Structured JSONL entries when skills are invoked — substrate for principal-facing skill-usage analytics.
- ✅ **Single-Verb Exception Registry** (CAP-SNAME-001-06): Permits `aget-{verb}` form for approved single-verb skills (`aget-ask`, `aget-name`).
- ✅ **AGET_TEMPLATE_SPEC** universal skills 15 → 31; supervisor skills 18 → 37.
- ✅ **Session Script Deprecations**: 4 session scripts deprecated per POL-DEP-001 (2 minor-version grace per R-DEP-011); removal v3.16.0.

### v3.13.0 - Operational Maturation & Fleet Automation

**Released**: 2026-04-12

- ✅ **Release Gate Validator**: `validate_release_gate.py` — structural exit-code enforcement across 7 validators (L784 fix)
- ✅ **Fleet Upgrade Script**: `fleet_upgrade.py` — single-script migration reduces 25-40 prompts to ≤5
- ✅ **Release Delivery Triad**: Builder/Spec Auditor/Critic perspectives v0.2.0 — three-perspective quality at every gate
- ✅ **8 New Skills** (24→31): promote-issue, describe-session, propose-actions, create-rubric, check-initiative, process-observation, open-session, check-facts
- ✅ **Skill Telemetry**: Mandatory Requirements section + invocation logging infrastructure
- ✅ **Health Check Orchestration**: 3-tier spec (Quick/Standard/Full) resolving L787 divergence
- ✅ **Governed Discourse Boundary**: Formal/informal artifact classification + high-impact term remediation

### v3.12.0 - Developer Surface & Governance Maturation
**Released**: 2026-04-04

- ✅ Issue Governance v2.1.0, Homepage Rewrite, Epistemic Parameterization
- ✅ First Deprecation Cycle, Release State Management

### v3.11.1 - Script Rename Stabilization
**Released**: 2026-04-04

- Renamed `aget_housekeeping_protocol.py` → `health_check.py`
- Renamed `study_up.py` → `study_topic.py`
- New: `tag_release.py`

### v3.11.0 - Skill Conformance, Requirements & Hooks
**Released**: 2026-03-28

- ✅ **Requirements Layer**: Human-level requirements directory (`requirements/`) with REQUIREMENTS_FORMAT.md and REQ-REL exemplar — first formal requirements artifact per L742 two-level model
- ✅ **Hook Adoption**: `.claude/hooks/` scaffolded across all 12 templates with HOOK_ADOPTION_GUIDE — ADR-008 Generator level infrastructure
- ✅ **Skill Conformance**: 17 skill instructions remediated for L736 conformance — assert-before-verify anti-pattern eliminated
- ✅ **Archetype Governance**: `governance_intensity` field in all 12 template AGENTS.md (Rigorous/Standard/Lightweight)
- ✅ **Release Quality**: Pre-push hook, study_up.py fix, "sanity→health" terminology, homepage roadmap, phantom cleanup
- ✅ **Requirements-Spec Traceability**: AGET_RELEASE_SPEC v1.11.0 — first bidirectional requirements ↔ spec grounding

### v3.10.0 - Structural Enforcement
**Released**: 2026-03-21

- ✅ **3-Layer Structural Enforcement**: MUST-invoke directives for `/aget-create-project` and `/aget-file-issue`; gate completion requires plan update + commit; skill completion signals
- ✅ **Dual-Repo Sync Governance**: SOP Phase -0.5 governs private→public content sync with validators and SYNC_MANIFEST tracking
- ✅ **Skill Naming Reconciliation**: 3 renames across 14 repos — `capture` verb retired from Learning family, unified under `record` + `study`
- ✅ **SKILL_SPEC_TEMPLATE.yaml**: Deployed to all 12 templates
- ✅ **Template Hygiene**: VERSION, setup.py classifier, SECURITY.md updates

### Earlier Releases (v2.10.0 – v3.9.0)

Inline release entries for v2.10.0 through v3.9.0 have been relocated to keep this homepage focused on the most-recent cycle (Fork C Hybrid, 2026-05-16). Full history remains canonically available:

- 📦 **Per-version Release pages**: [github.com/aget-framework/aget/releases](https://github.com/aget-framework/aget/releases) — canonical body per version
- 📂 **Consolidated archive**: [`release-notes/archive/HOMEPAGE_INLINE_RELEASES_v2.10_to_v3.9.md`](https://github.com/aget-framework/aget/blob/main/release-notes/archive/HOMEPAGE_INLINE_RELEASES_v2.10_to_v3.9.md) — original inline format
- 📋 **Full changelog**: [CHANGELOG.md](https://github.com/aget-framework/aget/blob/main/CHANGELOG.md) — Keep-a-Changelog style

---

## Community

- **Roadmap**: [View planned enhancements](https://github.com/aget-framework/aget/issues)
- **GitHub Issues**: [File bugs, request features](https://github.com/aget-framework/aget/issues)
- **GitHub Releases**: [View releases, changelogs](https://github.com/aget-framework/aget/releases)

---

## Principles

### Abundance Mindset

- CLI tools are ecosystem partners (not competitors)
- Open standards enable collective innovation (not ownership advantage)
- Success measured by agent effectiveness (not market capture)
- Positive direction leads (affirmative framing, not negative contrast)

### Structural Aesthetics

- Beauty signals health; ugliness signals problems worth investigating
- Not all ugliness is failure — some is the cost of evolution
- Naming, structure, and ceremony should feel inevitable (not forced)
- Artifacts should invite engagement (not just pass validation)

### Human-Supervised

- Agents augment human capability (not replace)
- Human judgment remains central (gated releases, incremental go/no-go)
- Learning investment valued (extract systematic insights)

### Evidence-Based

- Decisions grounded in data (not assumptions)
- Learnings extracted systematically (L-series evolution documents)
- Honest gap recording (prediction accuracy is metric)

---

## License

Apache 2.0 License - See [LICENSE](https://github.com/aget-framework/aget/blob/main/LICENSE) for details

---

## Team

| Role | Member |
|------|--------|
| Creator & Lead Maintainer | [@gmelli](https://github.com/gmelli) |

See [MAINTAINERS.md](https://github.com/aget-framework/aget/blob/main/MAINTAINERS.md) for governance details.

---

## Acknowledgments

Built with:
- **Claude Code** (Anthropic) - AI coding assistant
- **Universal CLI Compatibility** - Works across Claude Code, Codex CLI, Gemini CLI
- **Open Standards** - AGENTS.md specification
- **Community Contributors** - Thank you for making AGET better

---

**AGET Framework** - Persistent domain intelligence for governed agentic work

*Build AI agents that accumulate domain expertise serving your decisions*

---

**Maintained by** [@gmelli](https://github.com/gmelli) • [gabormelli.com](http://www.gabormelli.com/RKB/Gabor_Melli)
