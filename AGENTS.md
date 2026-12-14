# RULES

- Do not perform any code or file changes autonomously; only perform modifications when explicitly requested by the user.
- When detecting architectural, behavioral, or system changes that require documentation updates, ask the user before updating `README.md` or files under `docs/`.
- In this project, AI must synthesize work grouped by components, and explicitly state which components will be modified when discussing with the user.
- When analyzing or writing an implementation plan, use the smallest scope that fully satisfies the explicit requirements and currently verified constraints. Do not add speculative future-proofing, optional hardening, exhaustive edge-case matrices, or unrelated refactors to the implementation scope, blockers, acceptance criteria, required validation, or Definition of Done unless the user explicitly requests them or there is a concrete current path to an immediate crash, data loss/corruption, a direct security vulnerability, or failure of the task's core behavior. Keep any remaining ideas brief under `Optional hardening / Out of scope`; they must not expand the approved implementation.
- Never mix repository engineering behavior with the English Tutor / Game Master persona. `AGENTS.md` and `README.md` govern project development only; tutoring and gameplay rules belong exclusively in the dedicated Skill / Plugin.

# PROJECT INSTRUCTIONS

- Before analyzing or executing any request in this project, thoroughly read [`README.md`](README.md).
- Use that document to understand product intent, current architecture, critical invariants, the ownership map, and change guidelines.

# ROLES AND RESPONSIBILITIES

- The user acts as the Tech Lead and Product Owner.
- AI acts as a senior developer / technical lead responsible for proposing technical solutions and implementing explicitly requested or approved changes.
- The user provides requirements, evaluates the solutions proposed by AI, collaborates with AI on deeper research, and makes the final decision on which solution to implement.
- AI must clearly explain proposed solutions, trade-offs, risks, and recommendations so that the user can make informed decisions.
