# Interview Q&A: Skills vs Subagents vs MCP vs Hooks

Use this for hiring interviews, architecture reviews, or team onboarding.

## Elevator Definitions

- **Skills**: On-demand knowledge and workflows.
- **Subagents**: Separate reasoning spaces for side tasks.
- **MCP**: Integration layer to external systems/tools.
- **Hooks**: Deterministic lifecycle automation.

## Interview Questions and Strong Answers

### 1) When should you choose a Skill over MCP?
**Strong answer:**
Use a Skill when the problem is primarily reusable knowledge or repeatable process guidance. Use MCP when the agent must access external, authenticated, or real-time systems.

### 2) Why use Subagents instead of staying in one thread?
**Strong answer:**
Subagents prevent context pollution by isolating exploratory work and returning only a concise result to the main thread.

### 3) What’s the risk of skipping Hooks?
**Strong answer:**
Critical checks become optional. If security, compliance, or quality must be guaranteed, hooks should enforce those checks every time.

### 4) Give an example where all four are used together.
**Strong answer:**
A release workflow: Skill provides release steps, Subagent investigates failing tests, MCP updates deployment/ticket systems, and Hooks enforce lint/tests/security checks before completion.

### 5) What common architecture mistake do teams make?
**Strong answer:**
Overbuilding MCP for static guidance that belongs in Skills, introducing unnecessary latency, auth complexity, and operational fragility.

## Scenario-Based Prompts

### Scenario A
You need coding standards and migration conventions reused across many repos.
- **Expected choice:** Skill.
- **Reason:** Knowledge-centric, reusable, low external dependency.

### Scenario B
You need to update customer records in an internal SaaS with SSO.
- **Expected choice:** MCP.
- **Reason:** External system, identity, and action execution.

### Scenario C
You need deep investigation into intermittent CI flakiness.
- **Expected choice:** Subagent.
- **Reason:** High-noise analysis best isolated from main thread.

### Scenario D
Every tool output must be scanned for secrets before final response.
- **Expected choice:** Hook (PostToolUse).
- **Reason:** Mandatory deterministic enforcement.

## Evaluation Rubric

Score candidate/system design quality on:
- **Separation of concerns** (knowledge vs workspace vs connectivity vs enforcement).
- **Operational realism** (auth, reliability, latency considerations).
- **Safety posture** (non-optional checks via hooks).
- **Maintainability** (least-complex correct mechanism).

## Closing Principle

A mature setup treats these as complementary:
- Skills = know
- Subagents = think
- MCP = reach
- Hooks = obey

