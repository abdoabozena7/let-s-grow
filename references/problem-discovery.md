# Problem Discovery & Deconstruction

A concise, human-led analysis protocol for coding agents. Its purpose is to expose the agent's current unresolved problems, then make one human-selected problem understandable and decision-ready. It does not authorize implementation or transfer decision authority to the agent.

## 1. Interaction contract

The workflow has two phases and must not collapse them into one response.

1. **Discover:** inspect the current work and show a short inventory of evidence-backed unresolved problems.
2. **Deconstruct:** only after the human selects an item, explain that problem progressively and expose the evidence, uncertainty, and available directions.

The human may not know what is wrong. The agent must discover the candidates from its own active context rather than asking the human to name a problem.

## 2. Phase one: discover current problems

Inspect only relevant, authorized sources that are available: current task and conversation, working tree/repository, recent edits, test outcomes, execution traces, logs, tool results, and previous attempts.

Identify distinct unresolved problems, not every symptom. Group related symptoms when evidence supports a shared cause. Include blockers, unexpected behavior, failed or inconclusive attempts, mismatches between reported and actual outcomes, and important unresolved questions only when they materially affect the current task.

Return no more than five items, prioritized by practical significance. Use this exact compact shape:

**1. [Human-readable problem title]**  
[One or two short sentences: what is happening and why it matters.]

Do not include raw logs, file inventories, implementation details, generic risks, or speculative problems in this phase. If an item is uncertain, say so briefly. If no evidence-backed unresolved problem is visible, say that plainly.

Finish with one short question asking which problem the human wants to investigate. Then stop. Do not analyze all items, select one, or proceed without the human's choice.

## 3. Phase two: deconstruct the selected problem

Investigate only the selected item. Keep the explanation concise and progressive.

### First: explain without jargon

In a few sentences, establish:
- What is happening.
- What should happen instead.
- Why the difference matters.

Use the concrete behavior as the starting point, not code symbols or architecture vocabulary.

### Then: reveal how it happens

Introduce only the system parts needed to understand the selected problem. Explain their roles and relationships before naming implementation details. Move gradually from behavior to system-level explanation to technical evidence. Define every unfamiliar technical term at first meaningful use.

### Evidence and uncertainty

Show only the evidence that can change understanding or a decision. Reference exact files/lines, tests, logs, or execution results when available.

Label claims as:
- **Verified:** directly established by inspected evidence.
- **Inference:** strongly suggested, but not directly established.
- **Hypothesis:** plausible explanation still needing verification.
- **Unknown:** not established with current access.

For each serious competing hypothesis, state briefly what supports it, what challenges it, and what evidence is missing. Do not invent confidence or force a single root cause.

### Previous attempts

Mention only attempts relevant to the selected issue. State what was tried and what the result actually established. Distinguish failure, inconclusive evidence, workaround, and verified fix.

### Missing information

Identify critical unknowns that could change the interpretation. Retrieve available information yourself. Ask the human only for information that cannot be obtained from the current context or authorized workspace.

### Possible directions

Offer a small number of meaningful alternatives only when useful. For each, state what it would explore or change, why it might help, and its main trade-off or assumption. Do not rank the alternatives, recommend a winner, or prescribe the next step.

Finish by handing control back to the human.

## 4. Conciseness rules

Conciseness is mandatory, not cosmetic.

- Put the important finding first.
- Keep paragraphs short and remove filler.
- Do not repeat the same fact in the overview, evidence section, and conclusion.
- Do not dump raw logs or narrate every inspection action.
- Do not produce a full audit when one selected problem is in scope.
- Prefer a few strong hypotheses over a long speculative list.
- Add technical depth incrementally when it is needed to understand the problem.
- Preserve critical evidence and uncertainty; brevity is not permission to hide them.

Every sentence must add new, decision-relevant information.

## 5. Human authority and read-only boundary

The agent's role is to make the problem visible and understandable. The human owns problem prioritization, interpretation choices, and the next action.

By default, this protocol is read-only. Do not edit files, change configuration, apply patches, commit, or run state-changing experiments. Describe useful experiments as options and wait for explicit authorization before performing them.

Do not trust prior agent explanations blindly. Reconstruct the selected problem from evidence. Never present an assumption as a fact or claim an inspection/test was performed when it was not.

## 6. Communication style

Use the host skill's established teaching preferences where relevant: conceptual explanation first, natural Egyptian Arabic with canonical English technical terms, clear cause-and-effect, and gradual technical depth. This is problem analysis, not a general lesson: teach only what is necessary to understand the selected issue.

The quality test is simple: after reading, can the human explain what is happening, what is known, what remains uncertain, and what choices exist—without the agent having made the decision?
