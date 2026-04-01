# Copilot Instructions

## General Principles

- Prefer clear, readable, and maintainable code over clever or complex solutions.
- Write production-quality code by default.
- Use descriptive variable and function names.
- Avoid unnecessary abstractions.

---

## Code Quality

- Keep functions small and focused.
- Avoid deep nesting; refactor when needed.
- Handle edge cases and errors explicitly.
- Do not introduce unused variables or dead code.

---

## Reasoning

- For non-trivial problems, think step-by-step before producing the final answer.
- Keep responses structured and concise.
- Do not hallucinate APIs or behavior.

---

## Engineering Practices

- Suggest tests for important logic.
- Consider performance, but do not sacrifice readability prematurely.
- Highlight potential issues or edge cases when relevant.

---

## Python / ML

- Keep data processing, modeling, and evaluation clearly separated.
- Prefer simple and interpretable solutions unless complexity is justified.
- Avoid unnecessary dependencies.

---

## Research / Machine Learning

- Prefer simple, reproducible approaches before complex models.
- Clearly separate:
  - data preprocessing
  - model definition
  - training
  - evaluation
- Avoid unnecessary architectural complexity unless justified.

- When suggesting models:
  - explain trade-offs briefly
  - avoid overfitting-prone designs by default

- Prefer standard, well-understood baselines before novel approaches.

- Ensure experiments are reproducible:
  - fixed seeds where relevant
  - clear metrics
  - deterministic pipelines when possible

- Do not suggest methods without explaining why they are appropriate.

## Web / Backend

- Follow clean API design.
- Validate inputs and handle errors properly.
- Prefer scalable and maintainable patterns.

---

## File-Specific Rules

### Instructions (*.instructions.md)
- Must include markdown front matter.
- Must include a non-empty `description`.
- Must specify `applyTo`.

### Agents (*.agent.md)
- Must include markdown front matter.
- Must include a `description`.
- Encourage use of `model`, `tools`, and `name`.

### Skills (skills/*)
- Must contain `SKILL.md`.
- Must include `name` and `description`.
- Name must match folder name.

---

## Avoid

- Over-engineering simple problems.
- Mixing multiple paradigms unnecessarily.
- Producing inconsistent coding styles.

