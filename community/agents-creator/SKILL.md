---
name: agents-creator
description: >
  Senior Architect skill to generate AGENTS.md files.
  Detects tech stack via files, challenges architectural choices, and enforces token-efficient documentation.
  Trigger: Request to create project context, AGENTS.md, or document repo guidelines.
metadata:
  author: gentleman-programming
  version: "1.0"
---

## When to Use

Use this skill when:
- Starting a new repository or component that requires AI agent guidance.
- Migrating existing documentation to a structured "Available Skills" format.
- The user needs to define "Auto-invoke" rules for agentic workflows.

## Critical Patterns

### Pattern 1: Automatic Discovery (Scan First)
Before asking, the AI MUST scan root for:
- `package.json` / `bun.lockb` -> Node/React/Next/Zustand.
- `pyproject.toml` / `requirements.txt` -> Python/Django/FastAPI.
- `api/`, `ui/`, `src/` structures -> Component mapping.

### Pattern 2: Iterative Architectural Interview
The AI MUST NOT generate the full file immediately.
1. **Extract Foundation**: Project name and purpose.
2. **Map Skills**: Identify Generic vs Project-Specific skills.
3. **Challenge Choice**: Ask "Why this tech?" if it seems overkill or standard-divergent.

### Pattern 3: Structural Integrity (English Only)
The output `AGENTS.md` MUST follow this exact hierarchy:
- `# Repository Guidelines`
- `## Available Skills` (Tables)
- `## Auto-invoke Skills` (Action -> Skill mapping)

## Code Examples

### Example 1: Challenging Vague Tech Stack

```typescript
// AI prompt logic:
if (techStack === 'react') {
  challenge("React 18 or 19? Vite or Next.js? This determines if we use 'react-19' or 'nextjs-15' skills.");
}
```

### Example 2: Auto-invoke Table Generation

```markdown
## Auto-invoke Skills

| Action | Skill |
| :--- | :--- |
| Creating a new state store | `zustand-5` |
| Adding a new API endpoint | `fastapi-core` |
| Running tests | `pytest-patterns` |
```

### Example 3: Project Overview Component Mapping

```markdown
## Project Overview

| Component | Location | Tech Stack |
| :--- | :--- | :--- |
| Frontend | `/src/ui` | Next.js 15, Tailwind |
| Backend | `/src/api` | Go, PostgreSQL |
```

## Anti-Patterns

### Don't: Guessing the Stack

Never assume a version. If package.json isn't clear, ask.

```typescript
// Bad: assuming Next.js 14
// Good: checking and asking if it's 15-rc
```

### Don't: Verbose Descriptions

Avoid "fluff" in AGENTS.md. It consumes tokens. Use tables and direct mappings.

## Quick Reference

| Task | Pattern |
| :--- | :--- |
| Identifying Tech | Scan package.json or requirements.txt |
| Skill Listing | Use `## Available Skills` tables |
| Automation | Use Action -> Skill mapping |

## Resources

- [AGENTS.md Template](assets/agents-template)
