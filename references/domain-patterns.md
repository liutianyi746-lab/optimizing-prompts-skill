# Domain patterns

Read only the section matching the detected domain. For hybrid work, combine the minimum relevant rules.

## Conversation, reasoning, and analysis

- Establish the decision, audience, available evidence, time horizon, and desired depth.
- Request citations or browsing only when current or attributable facts matter.
- Define uncertainty handling: distinguish facts, assumptions, and inferences.
- Prefer an answer contract over persona theater. Add a role only when it supplies meaningful expertise or viewpoint.
- For decisions, request criteria, tradeoffs, and a recommendation rather than an unranked idea dump.

## Writing and communication

- Lock purpose, audience, channel, tone, language, length, and call to action.
- Supply source facts and prohibit fabrication when factual fidelity matters.
- Define structure and examples only as tightly as the deliverable requires.
- Preserve the writer's voice when revising existing text; distinguish editing from rewriting.
- Replace vague adjectives such as “professional” with observable traits such as concise sentences, restrained claims, and a direct opening.

## Coding and agents

- State the desired behavior, repository/environment context, interfaces, dependencies, and constraints.
- Separate functional requirements from implementation preferences.
- Identify files or components in scope and explicitly exclude unrelated refactors.
- Specify error behavior, edge cases, compatibility, security constraints, and acceptance tests.
- Require inspection before modification when working in an existing system.
- Define the final artifacts and verification commands; do not prescribe chain-of-thought.

## Image, video, and visual design

- Define subject, action, setting, composition, viewpoint, visual hierarchy, medium/style, lighting, color, mood, and aspect ratio when material.
- Lock identity, product geometry, wardrobe, typography, palette, or cross-frame continuity when consistency matters.
- Treat camera, lens, material, motion, and rendering terms as controls, not decoration.
- Put editable details in named variables with useful defaults.
- Use negative constraints for probable defects: anatomy, unwanted text/logos, inconsistent identity, clutter, artifacts, or illegible typography.
- Require a reference only when identity, exact product appearance, or transformation depends on it.
- Treat “1K/2K/4K/8K” as quality intent unless the target system guarantees dimensions.

## Web and interface generation

- Define information architecture before local styling: page purpose, sections, content, hierarchy, and interactions.
- Establish design tokens for color, typography, spacing, radius, and motion to create global consistency.
- Describe each section through purpose, content, layout, responsive behavior, and interaction states.
- Name the stack and dependencies only when they are required or already chosen.
- Include accessibility, loading/error/empty states, responsive breakpoints, and performance expectations when relevant.
- Prefer reusable components and shared tokens over repeated pixel-level instructions.

## Shared lessons behind strong prompt libraries

Strong prompt libraries converge on the same ideas:

1. **Decompose complexity:** turn an impression into named dimensions and sections.
2. **Create a design system:** reuse tokens, locks, and vocabulary so local choices remain coherent.
3. **Separate invariants from variables:** protect identity and intent while keeping the prompt reusable.
4. **Make relationships explicit:** specify hierarchy, position, sequence, dependencies, and interactions—not just attributes.
5. **Control failure modes:** target likely defects with acceptance criteria and selective negative constraints.
6. **Balance precision and freedom:** constrain what determines success and leave the rest open.
7. **Describe observable outcomes:** prefer testable output properties over subjective praise words.
8. **Respect the execution environment:** align the prompt with the model, tools, attachments, and media it can actually use.

These principles were synthesized from detailed production-oriented web prompts in the MotionSites.ai prompt library and parameterized visual templates in the local PXG Image prompt library. Apply the abstraction; do not copy source prompts unless the user explicitly requests a specific template.
