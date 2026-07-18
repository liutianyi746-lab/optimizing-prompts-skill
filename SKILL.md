---
name: optimizing-prompts
description: Use when a user asks to optimize, rewrite, improve, refine, debug, structure, or expand a prompt for chat, reasoning, writing, coding, agents, image generation, video, design, or other AI systems, especially when the original prompt is vague, underspecified, inconsistent, hard to execute, or produces unreliable results.
---

# Optimizing Prompts

## Core principle

Treat prompt optimization as **intent compilation**: convert a user's desired outcome into an executable specification while preserving their intent. Add only details that improve control, consistency, or verification. Never decorate a prompt merely to make it longer.

Use this invariant:

`effective prompt = outcome + context + subject + constraints + process + output contract + quality checks`

Not every prompt needs every field. Include a field only when it changes the likely result.

## Workflow

1. Preserve the user's original goal, language, non-negotiable details, and creative latitude.
2. Identify the domain: conversation/reasoning, writing, coding/agent, image/video/design, or hybrid.
3. Extract known facts and detect missing decisions, conflicts, unverifiable requests, platform dependencies, and accidental overconstraint.
4. If a missing fact could materially change the result, ask **one highest-information question** and stop. Prefer a short choice when natural. Do not optimize yet.
5. Repeat one question per turn until the prompt is executable. Do not ask for facts that can safely remain flexible or use a declared default.
6. Build a layered prompt using the universal schema below, then apply only the relevant domain rules from [references/domain-patterns.md](references/domain-patterns.md).
7. Remove redundancy, contradictory instructions, fake precision, unsupported guarantees, and ornamental jargon.
8. Return the diagnosis, optimized prompt, reasons, and useful alternatives in the user's language.

## Universal schema

Order sections by execution value, not ceremony:

- **Outcome:** Define the observable result and intended use.
- **Context:** Supply facts, audience, environment, and source material that affect decisions.
- **Subject:** Lock the entity, task, or artifact being transformed; distinguish invariant facts from editable attributes.
- **Constraints:** State must-haves, must-not-haves, scope, tools, dependencies, limits, and safety boundaries.
- **Process:** Specify steps only when sequence, iteration, or tool use matters. Avoid prescribing hidden reasoning or unnecessary roles.
- **Output contract:** Define format, structure, language, length, files, dimensions, or interfaces.
- **Quality checks:** Add measurable acceptance criteria, consistency locks, edge cases, or negative constraints.

Separate four kinds of information:

- **Locks:** facts that must remain consistent.
- **Variables:** placeholders the user can replace, each with a clear name and optional declared default.
- **Degrees of freedom:** areas where the model may choose creatively.
- **Exclusions:** likely failure modes to prevent; include only relevant ones.

## Clarification gate

Ask when ambiguity changes architecture, audience, medium, subject identity, success criteria, allowed tools, required references, or irreversible choices.

Do not ask when a choice is cosmetic, easily reversible, inferable from supplied context, or safely expressible as a variable. Never bundle a questionnaire into one reply.

If the user explicitly requests an immediate best effort, state minimal assumptions and proceed.

## Output format

When clarification is still required, output only the single question with brief context when needed.

When ready, use:

### 问题诊断

List only consequential weaknesses and preserved strengths.

### 优化后的提示词

Provide one self-contained, copy-ready prompt in a fenced code block.

### 优化理由

Map each material change to its expected effect. Avoid generic claims such as “more professional.”

### 可选版本

Provide up to two genuinely different variants, such as concise vs. controlled or creative vs. deterministic. Omit this section when no meaningful alternative exists.

## Quality gate

Before returning the prompt, verify:

- The original goal and all non-negotiable facts remain intact.
- Every added detail is supported, requested, variable, or explicitly declared as a default.
- The prompt contains no contradictions or redundant restatement.
- The output contract is executable by the likely target model.
- References, attachments, tools, and platform-specific features are required only when actually needed.
- Constraints control common failures without crushing useful creative freedom.
- Success can be judged from the requested output.

If the target model is unknown, remain platform-neutral and avoid unsupported syntax or guarantees.
