# Skills, Subagents, MCP, and Hooks: Practical Decision Guide

This guide explains how to decide between **Skills**, **Subagents**, **MCP servers**, and **Hooks** in an agentic coding setup.

## Core Decision Tree

Use this sequence:

1. **Is this mostly knowledge/workflow logic?** → Use a **Skill**.
2. **Will this side task pollute the main thread’s thinking?** → Use a **Subagent**.
3. **Does the agent need to access an external system?** → Use **MCP**.
4. **Must this run every single time with zero discretion?** → Use a **Hook**.

## 1) Skills (What the agent knows)

### Use Skills when
- You need reusable domain knowledge.
- You want task-specific instructions loaded only when relevant.
- You want to keep base context lean.

### Typical Skill contents
- `SKILL.md` with clear trigger conditions.
- Focused procedures/checklists.
- Optional scripts/templates for repeatable execution.

### Good examples
- Data migration playbooks.
- API version compatibility matrix.
- Incident triage runbook.
- File-format handling conventions.

### Anti-pattern
- Turning static guidance into an always-on external service.

## 2) Subagents (Where the agent thinks)

### Use Subagents when
- A task needs deep, messy exploration.
- You need parallel investigations.
- You want only distilled conclusions returned to main context.

### Good examples
- Multi-option architecture comparison.
- Long root-cause analysis.
- Dependency audit across many packages.

### Anti-pattern
- Doing all heavy exploration in the main thread and overwhelming context.

## 3) MCP Servers (What the agent can reach)

### Use MCP when
- The agent must interact with external systems.
- You need authenticated, stateful tool access.
- You need stable interfaces for data/actions beyond local context.

### Good examples
- Internal ticketing tools.
- Production metrics queries.
- CRM/ERP updates.
- Secure database reads/writes.

### Anti-pattern
- Building an MCP server for content that is mostly static knowledge.

## 4) Hooks (What the agent must obey)

### Use Hooks when
- A rule must run every time.
- You need deterministic enforcement.
- Compliance, validation, or auditability is non-negotiable.

### Good examples
- PostToolUse lint/test gates.
- Secret scanning before output.
- Immutable audit logging on stop.
- Policy checks at prompt submit.

### Anti-pattern
- Relying on the model to remember critical validation steps.

## Skill vs MCP: Practical Boundary

Choose **Skill** if all are true:
- Knowledge changes infrequently.
- No external auth/session needed.
- Work can run from local files/scripts.

Choose **MCP** if any are true:
- Data is live, external, or user/account-specific.
- Auth/session/state management is required.
- You need transaction-like actions in external systems.

## Recommended Production Blend

A robust setup usually combines all four:
- **Skills** for curated task knowledge.
- **Subagents** for context isolation.
- **MCP** for external integrations.
- **Hooks** for guaranteed policy execution.

## Quick Implementation Checklist

- Define 3–5 high-value Skills with explicit triggers.
- Identify recurring “messy” tasks and route to Subagents.
- Add MCP only for systems that truly require connectivity/state.
- Add Hooks for tests, format checks, and security/compliance controls.

