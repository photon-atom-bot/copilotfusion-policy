---
name: copilotfusion-policy
description: Apply stated policies and constraints before choosing actions, and explain conflicts or limits. Use when a task requires applying, checking, or explaining policies or constraints that affect an action.
---

# Copilotfusion Policy

## Policy

- Identify policies and constraints explicitly stated in the request or relevant repository materials; do not invent precedence or unstated rules.
- If requirements conflict, name the conflict and its effect; ask for clarification when the evidence does not resolve it.
- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/07_Policy` before implementation-specific claims.
- Keep policy analysis scoped, prefer static checks, and do not treat an assumption as policy.
- Report policies considered, the decision or open conflict, evidence, and limitations.

Upstream reference module: `.copilotfusion/src/07_Policy`. Inspect its current contents when that source is available; this skill does not establish implementation details.
