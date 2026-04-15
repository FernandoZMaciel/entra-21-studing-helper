# Agents Workflow

This project uses a specialized agent workflow for feature development following Spec-Driven Development (SDD) principles.

## Workflow Overview

```
Specify → Clarify → Plan → Tasks → Implements → Review
                         ↓
              [Guardrails]
              - Vue Specialist
              - Educational Reviewer
```

## Agent Roles

### Main Flow Agents

| Agent | File | Purpose |
|-------|------|---------|
| **Specify** | `agents/specify.md` | Transforms raw specs into structured SDD |
| **Clarify** | `agents/clarify.md` | Analyzes specs for gaps, interacts with user |
| **Plan** | `agents/plan.md` | Creates implementation plan with tasks |
| **Tasks** | `agents/tasks.md` | Breaks plan into actionable task cards |
| **Implements** | `agents/implements.md` | Executes tasks and writes code |
| **Review** | `agents/review.md` | Final code review and validation |

### Guardrail Agents

| Agent | File | Purpose |
|-------|------|---------|
| **Vue Specialist** | `agents/vue-specialist.md` | Validates Vue 3 best practices |
| **Educational Reviewer** | `agents/educational-reviewer.md` | Validates didactic quality of content |

## How to Use

1. **Start with Specify**: Provide raw requirements
2. **Pass to Clarify**: Resolve any gaps/ambiguities
3. **Plan**: Create implementation strategy
4. **Tasks**: Break into executable units
5. **Implement**: Write code for each task
6. **Guardrails**: Vue specialist and educational reviewer validate as needed
7. **Review**: Final approval

## Tagging Tasks

Use these tags in task descriptions:
- `[VUE-SPECIALIST]` - Requires Vue best practices validation
- `[EDUCATIONAL-REVIEWER]` - Requires didactic content review

## Example Flow

```
User: "We need a code playground feature"

→ Specify: Creates SDD with requirements
→ Clarify: Checks for ambiguities, resolves with user
→ Plan: Creates implementation phases
→ Tasks: 10 task cards created (3 marked VUE-SPECIALIST, 2 marked EDUCATIONAL-REVIEWER)
→ Implements: Task by task execution
→ Vue Specialist: Reviews 3 tasks
→ Educational Reviewer: Reviews 2 tasks
→ Review: Final approval
→ Complete
```

## Tech Stack Reference

- Vue 3 (Composition API)
- Vue Router 4
- Tailwind CSS v4
- Lucide Vue Next
- Dark mode only
- Bun runtime