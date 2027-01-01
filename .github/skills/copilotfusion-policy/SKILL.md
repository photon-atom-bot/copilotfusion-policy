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

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
