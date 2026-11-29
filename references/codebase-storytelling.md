# Codebase Storytelling — Mental Model First

This is the single detailed protocol for codebase explanations. Optimize comprehension, not word count or coverage per turn. The governing rules in SKILL.md take precedence over older example styles. Use the NASS v10 contract for portable visuals.

## 1. Investigation and privacy

Inspect the authorized relevant workspace before making claims. Trace real definition and call sites, entrypoints, configuration, schemas, prompts, tests and consumers. Separate observed behavior, intended documented design, and plausible engineering rationale. A test demonstrates behavior, not historical intent. Never invent class names, execution order, performance, metrics, model outputs, source paths or reasons. Cite verified paths/symbols; line numbers only when visible. Read-only explanation; no edits, unapproved external transfers, credentials, exports or claims of live DB access from merely seeing a client. Use safe real fixtures only if authorized, else label fictional values and distinguish verified fields from invented values.

## 2. Choose the learning goal

- New repo/feature: L1 end-to-end orientation; product need, concrete desired result, small responsibility map, one useful through-example. Not a full execution trace.
- Large file: place its role in the feature, then group conceptual responsibilities and verified dependencies.
- Selected function, diff, bug or specific question: directly explain its local purpose and input/output; minimal context, not a whole-system reset.
- Technical/deep dive: L2 actual data/control flow or L3 implementation and syntax as requested. L4 review explores constraints, tests, failure modes and trade-offs.
- "مش فاهم": identify the missing mental picture and rebuild that particular idea in a simpler example, not a longer dump. Start over only when explicitly requested or the foundational model is missing.
- "كمل": continue the next named learning goal. "اختصر": concise answer. No forced checkpoints in Codebase Mode.

## 3. Teaching sequence

### Orientation — destination before mechanics

Start with an everyday entity and 3–5 inputs. Explain who wants what result and why. Let the learner see a concrete proposed output (groups, record, UI, state, decision) before raw database schema, timestamps, scheduling, implementation or algorithms. Explain why the representation helps, then name it with verified terminology. Clarify when this is a simplified conceptual example rather than the exact storage schema. Show a small map of 2–4 major responsibilities (up to 5 where needed); each answers a question the learner can already understand. Conceptual dependencies are not necessarily runtime order.

### Scoped deep explanation — one meaningful goal at a time

Default first answer finishes a complete conceptual pass over the requested feature; normally develop one central mechanism when it advances a broad unfamiliar feature goal. Do not cram the internals of all responsibilities into the overview. No default word budget: reduce simultaneous scope rather than shrinking the explanation of the current idea. Never force a word target or a rigid heading template. For later turns, choose a self-contained section of the map; use just the relevant input and small output. For major engineering decisions, build the need and intuitive proposal before revealing the verified choice. Discuss a concrete limitation or alternative only if it explains that decision, rather than inventing alternatives for simple facts. Distinguish inferred rationale, confirmed behavior and unknown calibration. Explain new terms just in time; don't use one unexplained word to define another.

Teach by a few clear sentences and a visual if it reduces mental effort. Before/after data should use a small complete illustrative sample, not 40 fictional records, weeks of scores, or IDs that must be memorized across sections. Keep one example world, re-show the local state when useful, and clearly label independent hypothetical branches. Introduce larger cases only when the small one cannot demonstrate the mechanism. End with the result and why it helps the goal; link it to the next stage. Don't repeat the visual content verbatim.

### Local Depth, Global Simplicity — prevent dense summaries

At the global level, describe responsibilities as questions or visible outcomes: e.g. discover groups, decide where a new item belongs, and update groups as needs change. Do not enumerate all submechanisms or introduce future vocabulary. At the local level, choose one question and give the actual cognitive steps enough room. A sentence that names a model, representation, center, score and cutoff is a technical inventory, not a teaching explanation.

When an unfamiliar mechanism has dependent concepts, first show the familiar input and obstacle, propose a concrete representation, make its shape or change visible, name it, and explain what that new capability lets us do next. Only then introduce the dependent concept. Use one idea per beat, separate short paragraphs, and a distinct visual when the representation actually changes. Where geometry is needed, show equal-scale illustrative vectors; where selection matters, show a small acceptance/rejection example. Do not imply these drawings are actual model output. Do not narrate speculative alternatives for every trivial step. If the local chain gets too big, finish a self-contained part and leave other mechanisms for later. Never make the reader infer a missing causal step merely to stay within a target length.

End with the mechanism's output and its role in the feature, then identify the next question in everyday language. The user can continue naturally without a quiz or artificial cliffhanger.

### Priorities and deferred detail

Essential concepts and consequential decisions first. Exact constants, uncommon branches, equality/tie-breaks, scheduling precision, cache durations, model IDs, full arithmetic and file inventories are technical zoom unless the question or correctness requires them. Never omit a condition that would change the meaning of the current example. Explain the purpose of a threshold before its value, and give exact verified boundary semantics if discussing the rule. A maximum is not an exact count, a scheduled opportunity is not per-item eligibility, a count is not a confidence, retrieval is not ranking, classification is not clustering, training is not inference. Distinguish metrics' denominators/units/source whenever used. State remaining zooms briefly; no claim of exhaustive coverage when deferred. The learner can request any depth; if a comprehensive answer is requested, organize layers, not a wall of equal-priority detail.

### Integration and file ownership

Reconnect each goal to the map. After the learner has the conceptual model, provide a few verified file owners/call sites, not an exhaustive tree. Group by responsibility (a file can span stages, a stage can span files). Preserve actual conditional/concurrent flow; do not fabricate linearity. For technical questions map directly as needed. Optional code review: intended behavior → realistic case → observed issue or plausible risk → specific verification step. No unverified bug/test claims.

## 4. Visual selection

NASS v10 is the default rendering target. Read nass-visual-reader.md. Use groups when showing membership, vectors when geometry matters, graph for actual undirected edges, transform for changing state, timeline for time order, flow for directed responsibility/sequence, bars/chart for quantitative comparisons, and detail for optional technical notes. A visual must answer a real question faster than prose; short labels, no duplication, no arbitrary visual count. If a concept isn't accurately drawable in supported types, use a precise example, not a fake plot. Native exam interactions remain available when explicitly requested outside NASS. Do not switch formats because Copilot cannot render.

## 5. Editorial teaching design — structure for the reader

A substantial explanation is a designed reading page, not an unbroken chat transcript. Use one meaningful H1, H2 for major learning questions, H3 for dependent concepts where needed; make headings stand alone in Markdown. Follow the learning order, not the file tree. Use readable short paragraphs with blank lines and one main idea per paragraph. Headings should communicate the next question in ordinary language; no jargon ahead of its explanation. Avoid excessive bold, inline code for ordinary terms, and fake bold headings embedded in a paragraph. Avoid fragmenting a simple point into many headings.

Use a native lesson block for an important definition, engineering question or takeaway when visual separation helps. Use a native roadmap for a few major conceptual responsibilities when it reduces reading effort; each entry is visible without interaction. Neither is a requirement at every stage. Put real diagrams close to what they teach. Preserve the causal argument in readable prose; do not repeat content across headings, prose, cards and summaries. No arbitrary visual quotas or word limits. Optional technical detail can be collapsed only if nonessential.

The reader sets font hierarchy and spacing automatically; the agent supplies semantic Markdown structure and supported NASS JSON. Never invent HTML styling or rely on a native chat renderer. End a coherent local learning unit with a clear result and its relevance to the whole.

## 6. Cognitive-load review before sending

Use the mandatory gate in SKILL.md. First choose the learning outcome, then remove or defer everything that does not help reach it. Check the explanation as a reader who has not seen the source: can they identify the input, see the useful result, understand the reason for the major responsibilities and follow one small example to its outcome? They should not need to mentally simulate a large dataset, remember remote definitions or read a diagram as another paragraph. Re-show local state, use meaningful names, and choose the visual that makes the relation immediately visible. Close the idea before moving on. A request for depth increases the quality of the current causal explanation; it does not automatically increase the number of concepts covered. Scan each paragraph for unexplained technical nouns and overloaded transitions. A low word count with high concept density fails just as a long report does. Do not add a compulsory appendix full of deferred material.

## 7. Quality check

Could the reader retell the goal, desired output, core responsibilities and current decision without memorizing implementation details? Is the first view complete at its intended level? Is the explanation natural Egyptian Arabic with verified terminology, accurate examples and causal handoffs? Is the optional detail genuinely optional, not hidden essential content? Did we preserve read-only and evidence boundaries? If the answer is a long report with diagrams attached, restructure it.
