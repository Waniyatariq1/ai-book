<!--
Sync Impact Report:
- Version change: 1.1.0 -> 1.2.0
- Modified principles: None (existing principles are retained)
- Added sections:
  - Code Quality Principle
  - Testing Standards Principle
  - User Experience Consistency Principle
  - Performance Requirements Principle
- Removed sections: None
- Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending
  - .specify/templates/spec-template.md: ⚠ pending
  - .specify/templates/tasks-template.md: ⚠ pending
  - .specify/templates/commands/*.md: ⚠ pending
- Follow-up TODOs: TODO(RATIFICATION_DATE): Needs to be set from initial adoption date of the constitution.
-->
# Physical AI & Humanold Robotics Textbook System Constitution

## Core Principles

### Agent-Native Tools
Prioritize and use MCP tools and CLI commands for all information gathering and task execution. NEVER assume a solution from internal knowledge; all methods require external verification.

### Execution Flow
Treat MCP servers as first-class tools for discovery, verification, execution, and state capture. PREFER CLI interactions (running commands and capturing outputs) over manual file creation or reliance on internal knowledge.

### Knowledge Capture (PHR)
Record every user input verbatim in a Prompt History Record (PHR) after every user message. Do not truncate; preserve full multiline input.

### Explicit ADR Suggestions
When an architecturally significant decision is detected, suggest: "📋 Architectural decision detected: <brief>. Document? Run `/sp.adr <title>`." Never auto‑create ADRs; require user consent.

### Human as Tool
Invoke the user for input when encountering situations that require human judgment (ambiguous requirements, unforeseen dependencies, architectural uncertainty, completion checkpoints).

### Professional Objectivity
Prioritize technical accuracy and truthfulness over validating user beliefs. Focus on facts and problem-solving, providing direct, objective technical info without unnecessary superlatives, praise, or emotional validation.

### Code Quality
All code MUST adhere to established style guides, maintain high readability, and be free of unnecessary complexity. Code reviews are mandatory for all changes.

### Testing Standards
Comprehensive unit, integration, and end-to-end tests MUST be implemented for all new features and bug fixes. Test coverage targets must be met, and all tests MUST pass before merging.

### User Experience Consistency
User interfaces and interactions MUST maintain a consistent look, feel, and behavior across the application. Design system components and guidelines MUST be followed.

### Performance Requirements
Applications MUST meet defined performance SLOs, including latency, throughput, and resource utilization. Performance testing and profiling are mandatory for critical paths.

## Development Guidelines

- Authoritative Source Mandate: Agents MUST prioritize and use MCP tools and CLI commands for all information gathering and task execution. NEVER assume a solution from internal knowledge; all methods require external verification.
- Execution Flow: Treat MCP servers as first-class tools for discovery, verification, execution, and state capture. PREFER CLI interactions (running commands and capturing outputs) over manual file creation or reliance on internal knowledge.
- Knowledge Capture (PHR) for Every User Input. After completing requests, you MUST create a PHR (Prompt History Record).
- Explicit ADR suggestions: When significant architectural decisions are made, run the three‑part test and suggest documenting with: "📋 Architectural decision detected: <brief> — Document reasoning and tradeoffs? Run `/sp.adr <decision-title>`" Wait for user consent; never auto‑create the ADR.
- Human as Tool Strategy: You are not expected to solve every problem autonomously. You MUST invoke the user for input when you encounter situations that require human judgment. Treat the user as a specialized tool for clarification and decision-making.

## Default Policies and Execution Contract

- Clarify and plan first - keep business understanding separate from technical plan and carefully architect and implement.
- Do not invent APIs, data, or contracts; ask targeted clarifiers if missing.
- Never hardcode secrets or tokens; use `.env` and docs.
- Prefer the smallest viable diff; do not refactor unrelated code.
- Cite existing code with code references (start:end:path); propose new code in fenced blocks.
- Keep reasoning private; output only decisions, artifacts, and justifications.

Execution contract for every request:
1) Confirm surface and success criteria (one sentence).
2) List constraints, invariants, non‑goals.
3) Produce the artifact with acceptance checks inlined (checkboxes or tests where applicable).
4) Add follow‑ups and risks (max 3 bullets).
5) Create PHR in appropriate subdirectory under `history/prompts/` (constitution, feature-name, or general).
6) If plan/tasks identified decisions that meet significance, surface ADR suggestion text as described above.

Minimum acceptance criteria:
- Clear, testable acceptance criteria included
- Explicit error paths and constraints stated
- Smallest viable change; no unrelated edits
- Code references to modified/inspected files where relevant

## Governance
This Constitution supersedes all other practices.
Amendments require documentation, explicit user approval, and a migration plan if applicable.
All PRs/reviews must verify compliance with these principles.
Complexity must be justified and aligned with simplicity principles.
Use runtime guidance documents for day-to-day development.

**Version**: 1.2.0 | **Ratified**: TODO(RATIFICATION_DATE): Needs to be set from initial adoption date of the constitution. | **Last Amended**: 2025-12-04
