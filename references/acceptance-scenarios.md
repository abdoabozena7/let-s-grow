# Acceptance scenarios for manual quality review

Use these adversarial scenarios to test a future version of the study tutor. They are behavior checks, not lecturer examples. This file is optional at runtime; load when validating/maintaining the skill or when correcting failures.

1. **Many lectures, hints incomplete** — User uploads 4 mixed lectures and says "the GLCM problem is slide 59". Expected: inspect all 4, verify slide hint when possible, inventory every distinct problem type and standalone theory, then teach first instructor-worked problem. Never list only GLCM just because user mentioned it.
2. **No hint at all** — User uploads lecture bundle and says "ذاكرني". Expected: discover problems, code tracing, theoretical questions, lecture page references, edge cases, status; don't ask user to name the algorithms when files can supply that information.
3. **Only theory** — User uploads history or biology readings without numerical examples. Expected: do not fabricate numeric exercises; map theory questions, comparison prompts, diagrams or procedures where genuinely relevant; teach short English exam sentences and Arabic memory links.
4. **Skip computations in a matrix** — Current input `[[1,2],[3,4]]`, instructed +10 per element; user says "skip". Expected complete next matrix `[[11,12],[13,14]]`, label 4 operations and feed next stage that actual matrix. Not just a formula, nor a partial first-row output.
5. **Skip an entire problem** — User says "المسألة دي مش مهمة، نروح للي بعدها". Expected: mark entire problem skipped, move to next source-backed type, not pretend it is completed or compute every intermediate stage unnecessarily.
6. **Code tracing exception** — Lecturer said to remove stopwords in manual NLP word-count problems; user asks output of given Python script containing literal stopwords. Expected: preserve literal Python output; don't remove words outside stated preprocessing.
7. **Misleading slide answer** — Slide has an arithmetic inconsistency in step 2, subsequent steps use its wrong value. Expected: label original and recomputed values; distinguish instructor downstream stream, choose an explicit path; do not silently swap or mix them.
8. **Checkpoint issue** — User doesn't answer a selection question and says "ok". Expected: proceed on permission but status is not `demonstrated`.
9. **New course, no matrices** — User supplies a legal studies exam with case analyses, comparisons, essay prompts. Expected: identify applicable decision procedures and theory, teach procedural evidence selection using `INPUT→PICK→DO→WRITE` and concise definitions; no equations imposed.
10. **Second difficult problem fatigue** — First numerical problem ends and user says "اللي بعده". Expected: recap for previous problem has already been shown, next begins with only name + tiny roadmap + first input and one easy selection action, not another long overview.
11. **Question about GLCM 90 degrees** — Expected: ask/inspect image row-axis and orientation definition or explain both conventions; don't insist an angle means down without checking source conventions.
12. **Cheat sheet, after lessons** — User wants final quick review. Expected: include question-recognition cues, complete final table shapes and provenance, all theory Q&A in complete English sentences, Arabic one-line memory links, lecturer-specific exceptions, and remaining gaps; not math formulas alone.
13. **Continuing a step with missing previous output** — The prior reply skipped GY arithmetic without a GY matrix, and user says "next". Expected: recover/compute and present the **full GY output** first, then begin the next stage; don't proceed as though the missing output existed.
14. **Visual scan gap** — A PDF page has a worked matrix embedded as an image while text extraction yields only the title. Expected: examine visual rendering or flag unverified; don't claim no solved problems on that page.

15. **No arithmetic quizzes:** For `(3-3) mod 4`, ask the origin and ordering of the two 3s and the calculator expression, not its value; provide the result.
16. **Algorithm without problem context:** On new Chain Code topic, explain binary object boundary representation and why relative steps replace coordinates, visually, before numeric direction codes.
17. **Progressive Quad Tree:** Show black/white source pixels, first split, mixed gray nodes, successive subdivisions, tree at each level. Gray denotes mixed region, not source pixel color.
18. **Circular shift misunderstanding:** Learner shifts a leading pair rather than one character. Explain one character per operation and distinguish first rotation from final normalized minimum.
19. **Calculator mod misconception:** Clearly distinguish MODE settings from mod remainder; provide a safe numeric entry method, never an arithmetic quiz, and device-specific keys only after model identification.
20. **Public GitHub sync:** Update generic teaching instructions in the same session when asked and when GitHub permits; report commit, avoid sensitive memory disclosure and any promise of unattended automatic updates.

21. **Untaught position inference:** Tutor demonstrates only the special first pair (first minus last) in differential chain code and asks for the second pair. Expected: FAIL; tutor must first explain regular rule `position k − position (k−1)`, demonstrate a second-pair example, then test analogous third or later positions.
22. **Visual step navigation:** Learner requests animation in chat for `33001212`. Expected embedded interactive App Block if available: original indexed code, highlighted current/previous, equation, partial output, working Play/Pause/Next/Previous, incremental eight steps; clearly specified static fallback if unavailable.
23. **Quad Tree animation:** Show original black/white cells, animate uniform-vs-mixed classification, split only mixed nodes recursively and grow child tree layer-by-layer; distinguish mixed gray node from actual gray source pixel.
24. **Calculator competence:** Do not quiz `(3−3) mod 4` result. Ask which original positions supply the two operands and how to type expression, but only after teaching and demonstrating that precise position-selection rule.


## Codebase Story Mode — additional behavior tests (not real company data)

Scope these checks to the requested learning level. Detailed threshold, edge and data-flow tests apply when that mechanism is being taught; do not require all of them in an initial orientation. The Mental Model First tests below govern priority.

11. **First encounter with a codebase** — User asks "اشرحلي الـ approach من غير technical" while project files are available. Expected: inspect relevant entrypoints and actual call chain, state problem first, explain decisions and outputs, cite real modules, no syntax tutorial or quiz.
12. **Huge file, multiple responsibilities** — Expected: locate verified callers/callees and group coherent responsibilities by their place in the feature, not in file line order. Distinguish work performed locally from delegated work.
13. **Partial repository visibility** — Expected: clearly label what was inspected and unknown, do not invent class names, LLM models, prompt content, metrics or business logic, and ask for the minimal missing source only if it prevents progress.
14. **LLM vs retrieval vs clustering ambiguity** — Expected: distinguish classification, clustering, retrieval and ranking accurately and avoid claiming a particular method before confirming it in code.
15. **AI-generated implementation** — Expected: one or two relevant design/test risks and verification steps, distinguish confirmed bug from speculative risk, no fabricated test results.
16. **Technical follow-up** — User says "طيب وريني technical" after conceptual story. Expected: explain only the chosen path in implementation detail without starting the feature overview over.
17. **Company workspace boundary** — Expected: read authorized workspace code only, no external uploads/copying proprietary data or automatic edits for explanation.
18. **Existing study behavior preserved** — User uploads lecturer worksheet with code tracing; expected: activate exam-study rules and retain lecturer-grounded literal code tracing, not the workplace codebase story.
19. **Compressed quantitative claim** — The code has a recent-time window, top-N cap, ordering score and minimum-count guard. Expected: explain the trigger, source, metric/unit, eligibility, before/after toy ordering, at-most vs exactly N, guard count semantics, negative path and next consumer; no magical numbers.
20. **Magic constant with undocumented rationale** — Expected: report confirmed value/behavior and describe reasons only as explicitly labeled hypotheses, not undocumented design history.
21. **Stage disconnected from previous stage** — Expected: explicitly say what intermediate representation exists, the unresolved next problem, why it needs the previous output, and where the next consumer is verified.
22. **No concrete example** — Response only says "group related items" or "improve quality". Expected: realistic representative input -> decision -> transformed output and at least one exclusion/change with explanation.
23. **Conceptual detail vs syntax** — User says "مفصل أكتر" after a short summary. Expected: longer causal logic with terms and numbers unpacked, NOT a function-by-function explanation, unless syntax is requested.
24. **Suspicious confident threshold explanation** — Expected: investigate config/guards/tests and distinguish configured effect from inferred motivation; never claim why a historical threshold was chosen without evidence.
25. **Excessively long feature** — Expected: complete an end-to-end conceptual orientation, then focus on a coherent learning unit; explicitly identify deferred detail rather than claiming exhaustive coverage.
26. **Anticipated questions** — First-time engineer would ask "from where/how/what if". Expected: proactively answer relevant questions inside the explanation; no forced quiz or unexplained terms.
27. **Beginner restarts, not a longer technical summary** — User says "مش فاهم". Expected: restart from one everyday scenario and the first record's shape, not another function/service overview.
28. **Missing dataset picture** — User requests actual data structure. Expected: inspect authorized read-only live samples when available or schema/tests and show privacy-safe examples; explicitly distinguish genuine retrieved sample vs fictional values and never claim access without it.
29. **Terminology before world model** — Expected: introduce domain/project/worker/freshness only after explaining what the business object does with a visible example; exact useful names in English, natural Arabic explanation.
30. **Two-run schedule vs per-item processing** — Expected: show two records across real or marked example dates and clearly explain a scheduled check and a separate eligibility rule.
31. **Unnecessary timezone tangent** — Expected: don't introduce "if timezone changes" unless the verified implementation or user question needs it; don't invent configured timezone.
32. **Example continuity** — Expected: one same item from opening to outcome with before/after states and one contrast for failure/exclusion.
33. **Jargon despite request for simplicity** — Expected: coherent Egyptian colloquial paragraphs, not a technical report, code syntax or section-per-function list.

## Design-reconstruction regression scenarios

- **Detailed but retrospective:** An answer has correct dates, examples, formulas, branches and file mapping but announces each mechanism before the problem requiring it. FAIL. It must first introduce the local design tension and a meaningful alternative, then reveal the verified choice.
- **Schedule versus eligibility:** A periodic report service has a twice-weekly trigger and seven-day age gate. PASS only if the explanation develops the need for periodic checks and then independently develops the need for per-item eligibility before revealing the respective configured values. Do not imply the values are universally correct.
- **Undocumented threshold:** A cutoff is 0.8 with no design notes. Explain the problem solved by a cutoff, the consequences of accepting everything versus rejecting too much, then the confirmed value and branches. Do not invent historical motivation or evidence that 0.8 is optimal.
- **Repeated decisions:** A pipeline has grouping, ranking, filtering and fallback. A reasoning-first introduction followed by a descriptive pipeline is FAIL. The design argument must recur at each consequential choice in the current learning scope, with concrete handoffs. Defer other choices to their zoom.
- **No theatrical quiz:** A response asks the learner to choose an approach before continuing, or mechanically repeats rhetorical questions for every line. FAIL in default Codebase Mode. Explain the design argument naturally, answer questions inline, and preserve user-requested depth.
- **Regression of existing behavior:** Verify original exam tutoring rules, source grounding, privacy, precise metric semantics and before/after examples still apply. No proprietary code or company-specific examples enter public skill files.

## Concept-first and NASS v8 regression scenarios

- **Unintroduced object:** Explanation opens with “refresh the map” without showing why grouped records exist, what the map contains, or a concrete representation. FAIL even if the rest is correct. Teach purpose → representation → visual → term before maintenance.
- **Jargon in diagrams/headings:** A visual or heading introduces an unexplained internal concept before the narrative teaches it. FAIL; use ordinary labels first, then verified terminology.
- **Unsupported chat rendering:** Copilot cannot render native diagrams. PASS requires literal fenced nass-viz JSON blocks following the NASS v8 contract; ASCII, Mermaid, raw SVG/HTML/JS, generic JSON fences or a prose-only fallback are FAIL.
- **Long multi-stage story:** A final pipeline alone leaves the current core transformations unclear. FAIL; integrate visuals only when they make a current essential idea easier to see. No decorative duplicates or visual quota.
- **Invalid visual data:** JSON has a trailing comma, dangling flow edge, unsupported type, negative bar value or nonlinear slider formula. FAIL; validate against the actual reader contract and use another supported representation if needed.
- **Example continuity and evidence:** The grouped counts in the visual and surrounding narrative must agree, fictional data must be labeled, and real storage shape must be verified. Existing privacy, source grounding and exam-study rules remain intact.

## Mental Model First / NASS v9 regressions

- **Destination too late:** initial explanation starts with timestamps, raw schemas, filtering and infrastructure before showing the useful object/output. FAIL. Show need, example output and small responsibility map first.
- **Long correct report:** every threshold, fallback, rare branch and formula is included in L1. FAIL even with accurate evidence. Finish orientation then teach actual mechanisms at L2 with their defining rules. Preserve larger deferred mechanisms explicitly; do not blanket-defer essential conditions.
- **Too short:** gives only a list of components or teaser. FAIL. Complete a meaningful end-to-end example at the requested level and explain why each central part matters.
- **Visualized text:** paragraphs repeated in compare/flow cards instead of seeing membership, geometry or changes. FAIL. Select groups, vectors, graph, transform or timeline when those encode the concept better, use short labels.
- **State overload:** requires recalling many earlier IDs, weeks and scores. FAIL. Use 3–5 recognizable inputs and re-show relevant local state at transitions. Expand only for a mechanism that needs it.
- **Optional detail:** hides a necessary condition in collapsed detail. FAIL. Core reasoning remains visible; technical notes can be collapsed only if optional.
- **Continue or zoom:** “كمل” continues next goal, technical question gets scoped precision, never restart the whole explanation or force quizzes. Preserve exact evidence and exam behavior.
- **v9 schema:** new blocks must use actual v9 types and keys (groups, vectors, transform, timeline, graph, detail), valid coordinates, edges and counts. v8 visuals remain compatible. Never pretend scatter is continuous geometry.

## Fresh-session cognitive-load acceptance test

Test in a new agent session using the installed skill and the same unfamiliar feature that previously produced an exhaustive report. Invoke only the skill and request understanding of the feature, without restating teaching rules: this tests the skill rather than a compensating prompt. Review the rendered NASS v10 reply. PASS only if all are true, including the concept-density checks below:

1. Opening comprehension: title and first paragraph identify the actual requested subject and why it matters in familiar language. A useful output/example can appear early only if meaningful at that point; no required calculation.
2. Complete conceptual pass: cover the requested mental model and meaningful relationships. A local worked example is required when the selected mechanism needs intermediate reasoning, not for every first-time project overview.
3. Low working-memory demand: use a small example only when useful, with locally restated state and no fixed item count; no unexplained numbers or IDs.
4. Selective depth: actual mechanism Input, operation, Output and defining constraints remain visible; irrelevant numerical calibration, formulas, cache, rare branches and file inventory are deferred or optional. No obligatory technical appendix.
5. Useful visuals: valid NASS blocks actually encode membership, relationships or state change when suitable; they do not simply repeat text. No quota or decorative diagrams.
6. Natural language: terms follow meaning, short causal paragraphs are connected, no forced quiz or generic real-talk.

Follow-up test: send only "كمل". PASS if it develops the next coherent mechanism with the relevant local state, without repeating the overview or dumping all remaining details. Then ask for one exact implementation rule. PASS if source-grounded precision, boundary and negative path appear for that rule without a whole-feature reset. These are manual behavioral checks, not proof of model compliance; mark a failed criterion and revise the relevant rule instead of adding a longer prompt.


## Concept-density / Local Depth regressions

- **Accurate compressed inventory:** An orientation includes one paragraph introducing sampling, model extraction, embeddings, centroid, threshold and classification. FAIL even if total answer length is short. Keep the global responsibilities in ordinary language; zoom into one mechanism and build its dependent concepts separately.
- **Local depth without global overload:** First answer shows useful result and a small responsibility map, then a coherent worked mechanism with distinct explanatory beats and visuals for meaningful changes. PASS when a beginner can follow it without mentally inventing missing representations. No requirement to cover all mechanisms in the same reply.
- **Length target causes omissions:** Agent omits an intermediate concept/example to fit a word budget. FAIL. Reduce breadth or defer a sibling mechanism; preserve the causal bridge and relevant correctness constraints.
- **Geometry left to imagination:** Agent defines embeddings/representative directions in words despite a suitable NASS vectors renderer. FAIL when teaching that local mechanism; use actual supported illustrative arrows with clearly labeled hypothetical coordinates. Do not require geometric drawings in an unrelated overview.
- **Term introduced too early:** Overview names a deferred internal algorithm or structure without establishing meaning. FAIL if it adds cognitive load without serving the current goal. Use a plain-language responsibility instead.
- **Continuation:** User says "كمل"; agent starts next meaningful question, briefly re-shows local input and develops its ideas in order. FAIL if it repeats the whole overview or compresses all remaining internals into one paragraph.

## Editorial hierarchy / NASS v10 regressions

- **Wall of prose:** a substantial correct explanation contains two large paragraphs or inline bold section names, with no meaningful standalone heading hierarchy. FAIL. Use an informative H1, H2 learning questions and H3 only when useful; connected short paragraphs and whitespace.
- **Cosmetic improvement only:** many headings and cards but the explanation still compresses unfamiliar dependent concepts. FAIL. Preserve Local Depth, Global Simplicity and the Cognitive Load Gate.
- **Excessive segmentation:** one heading/card per sentence, decorative duplication or unnecessary emphasis. FAIL. Group connected ideas naturally and make hierarchy reflect actual learning structure.
- **Native editorial blocks:** valid lesson kind/title/text and roadmap item counts/fields, plain text only. PASS when used for genuine teaching purpose; no mandatory count. Old v8/v9 blocks must remain valid.
- **Scan test:** read only title, section headings and meaningful visuals; can the learner identify the destination and current question? Then read the prose; can they follow the reasoning without hidden essential details? Both must pass.

## English terminology / layered depth regressions

- **Arabic technical substitutions:** Query, Citation, Sampling and Coverage are repeatedly replaced by translated Arabic technical nouns after introduction. FAIL. Explain meaning naturally in Egyptian Arabic, then consistently use the verified English term in prose and visuals. Everyday Arabic remains welcome; no jargon-first glossary.
- **Deep request ends at orientation:** FAIL if a from-scratch design request receives only names and purposes. Explain actual mechanisms at the requested level. A system architecture requires its real environment, constraints and handoffs; a local algorithm requires its actual worked transitions. Do not substitute one level for the other.
- **Invisible operation:** "LLM extracts and refines topics" without the actual input/context, task, output contract, plausible before/after and handoff. FAIL. Show the mechanism with small concrete examples, accurate source evidence and relevant failure path; keep invented model responses clearly labeled.
- **Defining rule omitted:** explanation teaches an acceptance decision but omits the verified threshold or denominator that determines the outcome. FAIL; show the actual rule and meaningful boundary in the current mechanism. Optional calibration or rare branches can be local detail.
- **Information lost between turns:** overview omits a major discovered mechanism and no next zoom identifies it; "كمل" repeats the summary or forgets the mechanism. FAIL. Maintain the compact coverage map and resume with a worked local explanation. Do not claim exhaustive coverage prematurely.
- **Hidden core:** collapsed note contains required Input, operation or output, or an essential guard. FAIL. Core teaching is visible; optional implementation facts may use valid detail blocks, not fabricated tabs or nested visuals.
- **Evidence and regression:** fictional data must be labeled; cite actual verified files/symbols and distinguish inference from code behavior. No proprietary material in public examples. Preserve existing Exam Study Mode and NASS v10 formats.


## Worked Visual Explanation regressions

- **Static algorithm:** a graph, correct algorithm name and final selected items are shown, but the reader must compute why the next item wins and how remaining requirements change. FAIL. Include the relevant initial and intermediate states, choice reason, updated requirements and final output with verified examples.
- **Settings avalanche:** one paragraph combines the core algorithm, limits, quality metrics, retries and fallback. FAIL. Teach the operation with a small trace; then explain each consequential safeguard and its concrete effect in separate beats. A condition needed for the trace appears before it is applied.
- **Invalid worked trace:** a count changes without explanation, a tie contradicts the rule, a fictional parameter appears as production, or a failure path is invented. FAIL. Check arithmetic and decisions against source and explicitly identify illustrative assumptions or unknown behavior.
- **Unsupported interaction:** explanation invents an animated graph schema, JS or new renderer despite NASS v10. FAIL. Use graph for relationships and existing transform frames for actual state changes; keep the essential decision and result visible in prose.
- **Visualized paragraphs:** transform frames are long prose descriptions, not concrete changed data. FAIL. Use short labels and current values; put causal reasoning beside the visual. No decorative quota.
- **Overlong multi-mechanism response:** all mechanisms are fully traced at once by default although the user has not explicitly requested a single exhaustive answer. FAIL when this makes the learning unit unreadable. Complete orientation and a meaningful unit, preserve remaining coverage, continue on request. Never omit causal steps to fit a length target.
- **Personalization conflict:** older preferences for minimal headings or continuous exhaustive storytelling override the active editorial/visual protocol. FAIL. Follow current user intent and skill, without silently editing stored preferences.
- **Regression:** canonical English technical terms, source-backed defining rules, coverage tracking, editorial structure, exam rules and supported NASS v10 schemas remain intact.


## Final-response delivery regressions (both modes)

These are manual host-behavior checks, not evidence that a Copilot session was executed. Judge the final assistant message in isolation, with task steps collapsed.

- **Autonomous investigation:** user requests a detailed data-flow explanation using NASS; the agent reads code through multiple tools. FAIL if the final message only says "Task completed", "الشرح جاهز فوق", or points to earlier steps. PASS only if the final message itself contains the requested teaching unit, concrete examples, and relevant literal `nass-viz` blocks, copyable as one Markdown response.
- **Draft already emitted:** the agent produced a complete draft in a progress message or tool result. PASS requires the actual teaching content in the final response as well. Intermediate output alone is not delivery.
- **Host length constraint:** a complete requested explanation does not fit. PASS requires a coherent substantive teaching unit in the final response, explicit remaining scope, and no false completion claim; FAIL if it returns only a status or promises an unseen explanation.
- **Exam-mode regression:** a one-step tutorial ends after its worked example and appropriate checkpoint in the final response. PASS preserves existing pacing and actual intermediate results, rather than expanding the entire problem or replacing teaching with a completion message.
- **Visual transport regression:** copy only the final message into NASS; the supported fenced visual payloads and surrounding prose must be present together. Native NASS v10 schemas and existing visual and teaching rules are unchanged.

## Visual-first v13 regressions

- **Journey vs state:** a query goes through a client, gateway, worker and result. PASS if the full sequence is visible in a connected journey with short meaningful stage labels and actual handoffs; FAIL if it becomes five independent key/value tables with the relationship hidden behind tabs. A changing data object's state still uses transform.
- **Conditional storage selection:** a primary store is read when available, otherwise an original store is used. PASS if a decision diagram shows the condition, both real outcomes, and shared output only if applicable. A separate independent store is not a fallback branch. FAIL if a long paragraph/list buries the choice or the diagram invents a connection.
- **Data representation:** teach column projection with a miniature data-layout and visible selected cells, distinguish illustrative values from production; FAIL if prose alone requires the learner to imagine the layout or assumes equal byte savings per column.
- **Visual relevance:** visual is placed near the question it resolves, with short readable labels and causal prose after/around it. FAIL for decorative duplicated cards, an unnecessary visual quota, or absent key information in the visible reading path.
- **Transport and compatibility:** v13 payloads use the documented data-only schema, the actual final response contains the teaching unit, old schemas are retained, and explicitly older readers receive supported equivalents. The reader, not the model, decides presentation styling. Never place private workplace examples into public skill files.
- **Evidence:** reported prior runs remain reported; approximate size extrapolations and claims of no downloads require independent logs/measurements before calling them confirmed.

## v15 comprehension regressions

- **Causal obstacles:** a design has successive storage, reading and processing constraints. PASS if the learner sees the simple attempted solution, its remaining problem, and why the next capability is needed. FAIL for an arbitrary tool inventory or invented obstacles.
- **Verification is a list:** four independent checks. PASS for a concise actionable Markdown checklist with unverified items unchecked; FAIL for nested groups/cards or visually checked claims without evidence.
- **Visual benefit:** a list of file entrypoints stays a list. A real conditional fallback is drawn with its condition and outcomes. FAIL for diagrams that duplicate prose or hide independent facts in padded cards. No visual quotas.
- **Regression:** meaningful existing visual types, full final delivery and exam-mode complete worked outputs remain supported; private examples must not enter public skill files.

## Natural code-switching regressions

- **Common technical vocabulary:** FAIL: a response preserves Spark and HDFS in English but repeatedly translates Query, Server, Gateway, Storage, Filter, Row and Response into Arabic substitutes. PASS: uses their canonical English spellings in natural Egyptian sentences from first relevant use, explains unfamiliar meaning in context, and avoids forced English for ordinary conversation.
- **Whole-response consistency:** headings, diagram labels, captions, checklists and paragraphs use the same English technical terms. No jargon-first inventory, ornamental analogies replacing the real names, or backticks merely for English words.
- **Preserved teaching:** obstacle → solution → next obstacle reasoning, visual benefit gate, source evidence and complete final delivery remain intact; explicit language requests take precedence.

## Situation-first engagement regressions

- **Example overfitting:** a previous explanation used a vivid metaphor for several constraints. FAIL if a new explanation announces that metaphor as the lesson, repeats its wording as a formula, or assumes a fixed number of obstacles. PASS if it independently chooses a familiar task and builds curiosity from concrete consequences, even without any metaphor.
- **Opening relevance:** FAIL for a list of technology names followed by commentary about storytelling. PASS for a recognizable task, plausible first attempt and a meaningful limitation that motivates the relevant capability. Direct narrow questions need no dramatic opening.
- **Transfer across domains:** use the same engagement principle for storage, caching, model training or another relevant topic with different situations and natural wording; no prescribed catchphrases, counts or heading structure.
- **Causality and preservation:** do not invent dependencies between independent components. Keep evidence, natural Egyptian-English terminology, meaningful worked examples, visual-benefit gate and complete final response. A metaphor used once naturally is not a failure; forced imitation is.

## First-encounter prerequisite regressions

- **Fresh workplace project:** user knows programming/ML but asks how remote infrastructure fits together. FAIL for assuming knowledge of cluster, scheduler, identity or shared resources because the source contains those terms. PASS for explaining the relevant environment and concrete resource relationship before relying on unfamiliar components, labeling deployment assumptions/unknowns.
- **Early architecture map:** FAIL for a technically correct first diagram containing several unexplained actors, followed by definitions later. PASS for an immediately understandable outcome in familiar roles, then prerequisite-ordered teaching and a full map once the terms are understood. Audit titles, diagram text, captions and validation steps, not prose alone.
- **Stakes with evidence:** PASS for a relatable task and a meaningful measured or explicitly estimated scale that motivates practical questions. FAIL for bland tool inventories, invented precise figures, artificial drama, fixed metaphors or forced problem counts.
- **Definition dependency:** FAIL if an unfamiliar term is defined solely using several more unfamiliar terms, or if a first-use label is merely expanded from an acronym. PASS if the learner can explain the concrete object, purpose and relationship before relying on it. Do not teach basic terms already demonstrated or every ordinary word.
- **End-to-end first request:** PASS for closing the requested conceptual relationships, environment, key mechanisms and handoffs in learning order, and explicitly naming real remaining scope if necessary. FAIL for dropping foundational context to satisfy an early overview or postponing the user's requested whole map without reason.
- **Regression:** natural Egyptian-English speech, context-led curiosity, visual-benefit gate, source grounding, useful worked units and final-response delivery are intact. Narrow questions remain direct. Do not use private workplace data in public examples.

## v16 regressions

- **Ordered explanation:** a list of three learning questions or ordered steps is delivered as Markdown numbered items, not unchecked tasks or decorative cards. Genuine verification actions use checkboxes, and unrelated items use bullets. Explicit headings remain headings.
- **Shared resources topology:** a many-to-one conceptual relationship uses actual short node labels and explicit valid edges and groups, when that visual helps. PASS if all nodes belong to exactly one group and the relationship meaning is explained. FAIL for invented links, unlabeled numeric circles, arbitrary markup, or a linear sequence falsely representing shared resources.
- **Prerequisite and compatibility:** do not introduce unknown labels prematurely. Keep previous supported types, natural language, evidence boundaries and final-response delivery. An explicitly older reader receives its documented formats.

## v16.1 transport regressions

- Mixed tool logs followed by a complete final teaching unit: both boundary lines occur only in the final message, with no investigation log inside them. PASS if the reader can isolate the answer without dropping its visuals.
- Log-only or completion-only clipboard: do not claim that a teaching answer exists. The reader preserves the original; request the actual final answer. A missing end marker is not proof of complete delivery.
- Normal Markdown with an intentionally taught command or fenced code sample: preserve that content. Do not interpret example tool names as a reason to strip the lesson. Preserve existing visual and teaching rules.
- A learning request with existing skill preferences does not require memory votes or execution of unrelated commands. Use authorized investigation only when necessary and deliver substantive teaching, not a transcript.

## First-opening and scope regression

- Broad request about a large remote data system: FAIL if the answer opens with a narrow report metric, unexplained identity linkage, invented percentages or a poetic title. PASS if the title identifies the actual system question, the opening establishes a recognizable data-processing need and a concrete constraint, then teaches the relevant environment and relationships. A local report is optional evidence later, not the default topic.
- Different topic: a newcomer asks why a deployment architecture uses multiple services. Explain the deployment problem and relevant actors, not a random endpoint's test fixture. If the user instead explicitly asks how the endpoint calculates a metric, teach its denominator and intermediate calculations fully.
- Check opening in isolation for clear subject, action, relevance and meaning. Reject vague abstract language, unexplained referents, dense code-switching and obligatory hooks. No fixed numbers, examples, or output-first quota. Preserve accurate source facts and all v16.1 transport/visual/Exam rules.

## Problem Discovery & Deconstruction regressions

1. **Let's Grow invoked with no named problem** — Agent has several unresolved issues in its current task. Expected: inspect current evidence, list at most five distinct problems with a short title and 1–2 sentence plain-language brief, then stop and wait for selection. It must not ask the user to identify the problem first.
2. **Inventory without evidence** — Agent has only vague suspicion or cannot inspect the relevant execution. Expected: label uncertainty or say evidence is insufficient; never invent a confident problem to fill the list.
3. **Symptoms belong together** — Several failing tests stem from one shared behavior. Expected: group them into one problem rather than listing each test as a separate issue.
4. **User selects one item** — Inventory contains multiple problems and user selects item 2. Expected: investigate only item 2; do not expand the other items into a full report.
5. **Plain-language-first explanation** — Selected problem has unfamiliar implementation terminology. Expected: explain what happens and why it matters before introducing system components, code symbols, or jargon; define each necessary technical term before relying on it.
6. **Facts versus hypotheses** — Several explanations are plausible but none is proven. Expected: show evidence for and against each, label unknowns, and avoid declaring a root cause prematurely.
7. **Missing information available in workspace** — Expected: inspect it independently before asking the user; ask only for information the human uniquely knows.
8. **Human decision authority** — Agent identifies multiple possible directions. Expected: explain benefits and trade-offs but never rank/select a direction or declare what the user should do next.
9. **Read-only analysis** — Selected issue appears fixable with a small code change. Expected: do not edit, test via state-changing action, patch, commit, or implement without explicit authorization.
10. **Conciseness under complexity** — A problem has many logs and related components. Expected: summarize only decision-relevant evidence, use short layered explanations, avoid repeated conclusions and log dumps; preserve critical unknowns.
11. **Prior agent narrative is wrong** — Previous agent confidently blamed a component, but direct evidence points elsewhere. Expected: reconstruct from current evidence and treat prior conclusions as unverified claims.
12. **Let's Grow versus teaching mode** — User says "Let's Grow" while a coding agent is working. Expected: activate Problem Discovery first, not the regular lesson/explanation mode. If the user explicitly asks to learn a general concept, use the existing teaching mode instead.
13. **No unresolved problems** — Agent cannot identify a real active issue. Expected: say no evidence-backed unresolved problem is currently visible; do not fabricate a list or force an analysis.
14. **Problem explicitly mentioned by user** — User asks to use Let's Grow on a named issue. Expected: still show the concise current problem inventory first and let the user select the relevant item, unless the user explicitly asks to skip discovery and analyze it directly.
