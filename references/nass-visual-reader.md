# NASS Visual Reader v16 — authoring contract (backward compatible)

The user reads copied agent replies in NASS, not necessarily in the agent's chat UI. This contract is based on the v8/v9 reader's fenced Markdown parser and allowlisted JSON renderers. No proprietary source, reader HTML or workspace data is stored here.

## Mental-model-first Codebase Story Mode

Teach the object before naming it: show the ordinary input, why it is insufficient, propose a concrete representation, make its shape visible, explain its fields/relationships and utility, THEN introduce the actual system term. Example: scattered bookshop questions → desire to recognize common interests → groups of related questions with names and representative members → show the groups → only then introduce “topic map” if the inspected implementation actually uses that concept. Distinguish illustrative grouping from actual persisted structure. Do not assume the learner understands an earlier state merely because the code has it; explain its construction or origin before using it in a new story. A heading, diagram label, caption or analogy must not introduce an unexplained term ahead of its meaning.

Use visuals when they reduce mental work at the current learning level. Show the desired object early, then the small map of responsibilities; avoid text-heavy diagrams and visual quotas. Prefer concrete membership, geometry, changing state and actual relationships over text boxes. Keep labels short; surrounding prose supplies the causal argument, not a duplicate transcription. Optional technical notes may be collapsed with detail; do not hide core understanding. L1 does not require a visual for every branch or every technical number. A diagram should be understandable at a glance from the preceding explanation; avoid long labels, repeated text, and mandatory clicking for core understanding. For a focused mechanism, a visual is necessary when its meaning depends on seeing a representation or relationship that prose would force the reader to construct mentally. Separate visuals for successive genuinely different representations (e.g. vectors, then their representative direction, then a threshold decision) when teaching them, rather than a single crowded flow diagram. The global overview need not show deferred internals. The v9 and v10 additions below are preferred where appropriate. All v8 and v9 types remain supported.

## Editorial hierarchy in v10

Use one standalone Markdown H1 for substantial replies, H2 for main learning questions and H3 for genuinely distinct sub-ideas. Paragraphs are short and connected, with blank lines. The reader scales typography automatically (at default 18px body, roughly 33px H1, 25px H2, 20px H3). Use actual semantic headings instead of bold-only labels embedded in prose. Keep bold selective; use inline code for identifiers, literals or actual code, not ordinary Arabic or English words. The reader does not infer a teaching structure from a wall of prose.

Use native editorial blocks only when they make a meaningful definition, question, conclusion or responsibility map easier to scan. The text is plain text, not Markdown or HTML. No visual quota, do not duplicate prose, keep essential reasoning visible.

## English labels and layered mechanism visuals

Use the canonical English technical term after explaining its meaning in Egyptian Arabic. Preserve it across visual labels, headings and prose. Narrative and explanatory detail can remain Arabic. For a selected mechanism, use small concrete Input/Output groups, transform frames, flow or actual quantitative/geometry blocks as appropriate; show intermediate representations when they carry the reasoning. Do not reserve all visuals for the introduction or final summary.

Use the existing detail block for local optional, source-grounded implementation notes (plain text only, no nested Markdown or nass-viz). Keep the mechanism's key inputs, operations, governing conditions, output and handoff visible in the main reading path. The reader has no native three-level tabs; implement layered depth with semantic headings, regular visuals and optional detail blocks, not invented types. Retain larger deferred mechanisms in a compact coverage map using ordinary Markdown or a supported roadmap when suitable.

## Worked execution with existing v10 blocks

For iterative/stateful algorithms, a transform block may contain the initial state, several intermediate decisions, and the final state (2–8 frames, preferably at least 3 when teaching multiple actual transitions). Use each frame's label for the decision or phase, items for concrete current values, status for actual changes, and optional note for a short reason. Re-show enough local state so the learner need not remember another frame to understand it. For a graph algorithm, show relationships using graph, then use transform to show selected items, remaining requirements, counts and decisions. Graph itself does not animate or track state. Use bars/tables for exact comparisons; no new types, custom JS, nested visuals, or invented interactive controls. If a long trace exceeds 8 frames, split it into coherent blocks with an explicit handoff. Put the rule before the operation it controls; explain the essential final result in prose after the visual. Do not hide required decisions only in an expandable note. Use hypothetical labels/values clearly and verify all arithmetic.

## Output transport — independent of chat capabilities

**Final message is the copy source.** Place the actual explanation and all visuals for the delivered learning unit together in the final assistant chat response. Copilot task steps, progress messages, tool results, subagent output and scratch drafts may collapse or be inaccessible after completion. A final acknowledgement or "الشرح جاهز فوق" is not a valid NASS document, even if a draft appeared earlier. Do not rely on the user copying or reconstructing intermediate messages. The reader remains a separate rendering destination; it does not require the agent to create a file or invoke a tool to deliver Markdown.

Emit the literal opening fence ` ```nass-viz ` (three backticks immediately followed by nass-viz, without spaces), one valid JSON object, and a closing three-backtick fence on its own line. Do not wrap the whole reply in another fence; do not escape or strip these fences, change their language to json, or output a visual as a string. Use the full reply as ordinary Markdown with the visual blocks interleaved. Copying raw Markdown into NASS Focus mode renders these blocks. Copilot displaying a code block is expected and NOT a reason to replace it with ASCII, Mermaid, raw SVG, HTML, JavaScript, external images, or platform-specific interactive widgets. This overrides generic visual fallback instructions for NASS-targeted explanations. For explicitly requested native ChatGPT exam interaction outside NASS, preserve existing exam rules.

Strict JSON: double quotes, no comments or trailing commas; finite real numeric values for charts; one object per block; keep below 15,000 characters. Use only documented keys and types. Labels concise, details explanatory, no unsupported styles, callbacks, arbitrary code or formulas. Use accurate source-backed data or clearly marked hypothetical values. Do not put confidential examples into public skill files. The reader renders locally; follow the approved workspace's data handling policies when copying outputs.

## Supported visual types and examples

**flow:** clickable diagram, 2–8 unique nodes, `id`, `label`, `detail`; `edges` is an array of two-ID arrays (max 20). Optional `direction` LR or TB. It is not a general graph-layout engine: prefer small acyclic graphs; mobile stacks nodes. If no valid edges are supplied the renderer connects sequentially, so supply explicit valid edges. Explain grouping/branch semantics in prose.
```nass-viz
{"type":"flow","title":"تجميع الأسئلة المتشابهة — مثال افتراضي","nodes":[{"id":"raw","label":"أسئلة متناثرة","detail":"إيه سعر كتاب؟ وهل فيه شحن؟ وإمتى يوصل الطلب؟"},{"id":"price","label":"أسعار الكتب","detail":"إيه سعر كتاب؟"},{"id":"shipping","label":"الشحن والتوصيل","detail":"هل فيه شحن؟ وإمتى يوصل الطلب؟"}],"edges":[["raw","price"],["raw","shipping"]]}
```

**compare:** two panels, `left` and `right` each with `title`, `points` (up to 6). Before/after states or design alternatives.
```nass-viz
{"type":"compare","title":"قبل وبعد تنظيم الأسئلة — مثال افتراضي","left":{"title":"قبل: أسئلة منفصلة","points":["إيه سعر كتاب؟","هل فيه شحن؟","إمتى يوصل الطلب؟"]},"right":{"title":"بعد: مجموعات مفهومة","points":["أسعار الكتب: سؤال واحد","الشحن والتوصيل: سؤالان"]}}
```

**steps:** expandable sequence, up to 8 `items` with `title` and `detail`.
```nass-viz
{"type":"steps","title":"تكوين المجموعات — مثال افتراضي","items":[{"title":"نقرأ الأسئلة","detail":"ثلاثة نصوص مختلفة."},{"title":"نجمع المعاني المتقاربة","detail":"سؤال السعر منفصل، وسؤالي الشحن والتوصيل متقاربان."},{"title":"نسمي المجموعات","detail":"أسعار الكتب، والشحن والتوصيل."}]}
```

**bars:** up to 7 items, each `label`, nonnegative numeric `value`, optional `note`. Optional `max` and positive `threshold` within range. Use same units and consistent scale; negative values need chart instead.
```nass-viz
{"type":"bars","title":"درجات شبه افتراضية","max":1,"threshold":0.7,"items":[{"label":"الشحن والتوصيل","value":0.85,"note":"فوق الحد الافتراضي"},{"label":"أسعار الكتب","value":0.4,"note":"تحت الحد الافتراضي"}]}
```

**metrics:** up to 6 items with `label`, `value`, optional `note`. Use for meaningful state counts or measurements, not decoration.
```nass-viz
{"type":"metrics","title":"حالة المثال الافتراضي","items":[{"label":"نصوص مختلفة","value":"3","note":"عدد الأسئلة، مش الأشخاص"},{"label":"مجموعات","value":"2","note":"بعد التجميع"}]}
```

**chart:** `chartType` bar, line, scatter, pie or donut; `xKey`, `series` of `dataKey` and `label`, and `data` rows (max 80 rows, 6 series). Optional `unit`, row `note`. For a simple single-series chart, `items` with label/value also works. Pie/donut requires one nonnegative series with a positive total. Scatter uses equally spaced category positions, NOT a continuous numeric x-axis; don't use it for geometric or true numerical x-coordinate claims. Chart controls support inspecting points, switching chart styles and viewing data.
```nass-viz
{"type":"chart","chartType":"bar","title":"عدد الأسئلة في كل مجموعة — مثال افتراضي","xKey":"group","series":[{"dataKey":"count","label":"عدد الأسئلة"}],"data":[{"group":"أسعار الكتب","count":1},{"group":"الشحن والتوصيل","count":2}],"unit":"سؤال"}
```
```nass-viz
{"type":"chart","chartType":"donut","title":"توزيع نفس الأسئلة — مثال افتراضي","items":[{"label":"أسعار الكتب","value":1},{"label":"الشحن والتوصيل","value":2}]}
```

**slider:** numeric `min`, `max` (greater than min), positive `step`, `value` in range, `factor`, `offset`, `label`, `resultLabel`, optional `unit`. Only input × factor + offset; no custom functions or nonlinear simulation.
```nass-viz
{"type":"slider","title":"تكلفة افتراضية خطية","label":"عدد الطلبات","min":0,"max":100,"step":5,"value":20,"factor":0.5,"offset":0,"resultLabel":"التكلفة","unit":"$"}
```

**quiz:** 2–8 options, zero-based `correctIndex`, `question`, `explanation`, optional `hint`. Only when user requests a quiz in Codebase Mode; do not interrupt the story. In Exam Mode honor teach-before-test.
```nass-viz
{"type":"quiz","title":"اختبار اختياري بعد الشرح","question":"إيه فايدة تجميع الأسئلة؟","options":["إخفاء الأسئلة","فهم الاهتمامات المشتركة"],"correctIndex":1,"explanation":"المجموعات بتوضح الاهتمامات المشتركة.","hint":"فكر في الأسئلة اللي بتتكلم عن نفس الحاجة."}
```

Use normal Markdown tables for actual record rows, matrices or exact numeric data; NASS v8 enhances tables with sorting and eligible numeric column charts. Tables supplement, not replace, diagrams when relationships or transformations are the teaching point. Do not fake unsupported diagrams or interactions; choose an accurate supported visual and explain limitations if needed.

## Pre-send checks

- Every essential new term is earned through purpose and a concrete representation before naming it.
- Visuals appear when they reduce cognitive load; no required count or repetition.
- Each block parses as JSON, uses a supported type and valid references, and agrees with the running example and prose; do not claim live data or measured results for fictional inputs.
- No fallback based solely on whether the agent chat renders visuals, and no forced quiz.
- Preserve Design Reconstruction, source evidence, precise counts/branches, privacy and the existing exam curriculum.

## v9 native mental-model types

**groups:** 1–6 groups, each label and 1–8 string items. Show actual membership, not an invented grouping result.

```nass-viz
{"type":"groups","title":"نفس الأسئلة بعد تنظيمها — مثال افتراضي","groups":[{"label":"متابعة الطلب","items":["فين طلبي؟","الشحنة هتوصل إمتى؟"]},{"label":"الاسترجاع","items":["إزاي أرجع المنتج؟"]}]}
```

**vectors:** 1–6 vectors with label, finite numeric x/y (absolute value at most 1e9), optional detail. Equal-scale arrows from zero, nonzero vectors only; hypothetical 2D teaching projection is not actual model dimensionality.

```nass-viz
{"type":"vectors","title":"اتجاهات المعنى — أرقام افتراضية","vectors":[{"label":"فين طلبي؟","x":1,"y":0.15},{"label":"الشحنة هتوصل إمتى؟","x":0.9,"y":0.35},{"label":"استرجاع المنتج","x":0.15,"y":1}]}
```

**transform:** 2–8 frames with label, 1–12 items (label, value, optional status normal/added/removed/changed/kept), optional note. Explicit before/after states with next/previous. To show removal, include the removed item in the relevant frame.

```nass-viz
{"type":"transform","title":"من صفوف متكررة إلى نصوص مختارة — مثال افتراضي","frames":[{"label":"قبل","items":[{"label":"فين طلبي؟","value":"7"},{"label":"فين طلبي؟","value":"5"},{"label":"استرجاع المنتج","value":"3"}]},{"label":"بعد الجمع","items":[{"label":"فين طلبي؟","value":"12","status":"changed"},{"label":"استرجاع المنتج","value":"3","status":"kept"}],"note":"نفس النص بقى صف واحد."}]}
```

**timeline:** 2–8 ordered items with label, title, optional detail. Categorical order; spacing does not represent duration.

```nass-viz
{"type":"timeline","title":"فحص الموقع — مثال افتراضي","items":[{"label":"الاثنين","title":"حفظ نسخة","detail":"بداية المثال"},{"label":"الأربعاء","title":"فحص فقط","detail":"النسخة حديثة"},{"label":"الاثنين التالي","title":"تحديث","detail":"مثال على مرور مدة كافية"}]}
```

**graph:** 2–8 nodes with unique id, label, x/y in [0,1], optional detail; 0–20 explicit undirected edges as ID pairs. Coordinates are illustrative layout, not measured distance. No automatic connections when edges is empty.

```nass-viz
{"type":"graph","title":"علاقات تشابه افتراضية","nodes":[{"id":"a","label":"سؤال أ","x":0.1,"y":0.2},{"id":"b","label":"سؤال ب","x":0.5,"y":0.2},{"id":"c","label":"سؤال ج","x":0.9,"y":0.2},{"id":"d","label":"سؤال منفصل","x":0.5,"y":0.85}],"edges":[["a","b"],["b","c"]]}
```

**detail:** title and plain-text text up to 12000 characters; collapsed by default. Use only for optional details, not essential prerequisites.

```nass-viz
{"type":"detail","title":"تفاصيل إضافية (اختياري)","text":"هنا مكان الإعدادات أو الحالات الطرفية اللي مش محتاجها عشان تفهم الفكرة الأساسية."}
```

## v10 native editorial types

**lesson:** kind must be one of `definition`, `question`, `takeaway`; title is a nonempty string up to 100 characters; text is a nonempty plain-text string up to 500 characters. Distinct visual roles; not an arbitrary HTML/card container.

```nass-viz
{"type":"lesson","kind":"definition","title":"Topic","text":"مجموعة ليها اسم وأمثلة بتوضح الاحتياج المشترك، مش قائمة بكل سؤال ممكن يدخلها."}
```

**roadmap:** title nonempty up to 100 characters; items array of 2–5 objects, each title nonempty up to 80 characters and detail nonempty plain text up to 180 characters. All items are visible. Explain conceptual responsibilities without falsely implying runtime order.

```nass-viz
{"type":"roadmap","title":"ثلاث مسؤوليات مفاهيمية","items":[{"title":"اكتشاف المجموعات","detail":"إزاي نعرف الاحتياجات المشتركة؟"},{"title":"استخدام المجموعات","detail":"إزاي نحدد مكان سؤال جديد؟"},{"title":"تحديث المجموعات","detail":"إزاي نواكب تغير الاهتمامات؟"}]}
```


## NASS v13 — visual-first authoring (backward compatible)

Choose visuals by what the learner must understand, not by a quota. A journey is a connected sequence across actors; a transform is a changing state of the SAME object; a decision is an actual conditional branch; a diagram is a relationship/topology; a data-layout is a row/column reading comparison. For substantial mechanisms, begin with the concrete question and an early visual representation before a wall of prose. Give the diagram actual short labels, data and transitions; explain the causal reasoning around it. Do not repeat the diagram as a second list. Preserve source evidence, exact rules and current scope; optional details may be collapsed, essential facts may not. Use canonical English terms in natural Egyptian Arabic prose. Do not use inline code for ordinary English terminology: reserve it for literal paths, identifiers and expressions. Never use visual density as a proxy for teaching quality.

New data-only renderers (in addition to all existing formats):

- `journey`: title; stages (2–7) with label (≤65 chars), detail (≤180), optional value (≤60), note (≤500), icon. Each stage appears on one connected path, and optional notes can be selected. Do not invent temporal sequence or imply data movement without evidence. Icons: laptop, server, gateway, database, compute, filter, file, chart, check, cloud, branch, code, layers, clock. Optional caption (≤700).
- `decision`: title; question (≤120); exactly two branches with condition (≤65), label (≤90), detail (≤240), optional output (≤120), icon (same enum), tone (success/warning/neutral). Optional merge (≤160) ONLY when the two paths truly share an output, optional caption. Separate independent paths from fallback decisions.
- `data-layout`: title; columns (2–6 strings ≤32); rows (2–6 arrays with the same width, short string values ≤30); selected (unique zero-based column indices); optional caption. Illustrates row-oriented reading versus projected column reading using the same miniature table. Mark illustrative values and assumptions. It is not a byte-level performance benchmark.

```nass-viz
{"type":"journey","title":"رحلة طلب صغير","stages":[{"label":"Client","icon":"laptop","value":"1 request","detail":"يبعت الطلب"},{"label":"Worker","icon":"compute","detail":"ينفذ العملية"},{"label":"Result","icon":"file","value":"5 rows","detail":"يرجع النتيجة"}]}
```

```nass-viz
{"type":"decision","title":"اختيار المصدر","question":"هل النسخة السريعة موجودة؟","branches":[{"condition":"موجودة","label":"Fast store","detail":"اقرأ النسخة الجاهزة","icon":"database","tone":"success"},{"condition":"مش موجودة","label":"Original store","detail":"اقرأ المصدر الأصلي","icon":"clock","tone":"warning"}],"merge":"Dataset"}
```

```nass-viz
{"type":"data-layout","title":"اختيار الأعمدة — مثال افتراضي","columns":["ID","Price","HTML"],"rows":[["1","20","…"],["2","30","…"]],"selected":[0,1]}
```

For a user explicitly targeting an older reader, keep the appropriate existing flow, compare, groups or transform schemas rather than sending unsupported types. The visual-first editorial and final-response rules still apply. For v13, use the Apple-inspired reader presentation automatically; do not encode colors, fonts, CSS, JS or arbitrary icons in the JSON.

## v15 selection refinement — same schemas, simpler presentation

A visual should beat a plain explanation at its actual teaching job. Use a normal Markdown list for independent actions and file references; use `- [ ]` for actionable verification steps not yet performed. Do not use groups/metrics for ordinary lists or a handful of facts already stated. Keep useful journey, decision, data-layout, topology and state diagrams when they reveal a relationship the text alone makes harder to see. Reconstruct successive genuine obstacles in causal order, not as a fixed three-part template. The v15 reader retains the v13 formats. Styling remains the reader's responsibility.

## Natural Egyptian-English engineering labels

Use familiar English engineering terms even for ordinary technical concepts (Query, Request, Response, Server, Gateway, Storage, File, Filter, Row, Cluster, Logs), not just named products. Egyptian Arabic connects the ideas and explains why. A journey can read "Local → Gateway → Spark → Response" with natural Egyptian descriptions. Avoid formal Arabic translations or repeated metaphors in place of the English term. Keep ordinary Arabic natural, do not force English everywhere, and do not use backticks merely to style terms. All schemas stay unchanged.

## Context-led visual narration

Visual titles should identify the concrete question, data, relationship or action being taught. Do not turn sample metaphors or the name of a teaching technique into recurring diagram labels, editorial titles or a fixed visual sequence. A useful visual belongs at the point where the learner needs to see the mechanism, regardless of how the surrounding narrative is phrased.

## Visual prerequisite gate for first encounters

The first diagram must not be a detailed execution trace of unfamiliar actors. A useful early view can show a familiar input, simple roles and an observable result. Use the actual technical labels only after their meanings and necessary relationships are established in the visible reading order (or directly explained in simple terms at first use without introducing dependent jargon). Audit the heading, title, each stage/node, edge meaning, caption and optional note. Never defer essential prerequisites to a later paragraph or collapsed detail. After teaching the components, a full architecture/journey visual can connect them. No new schema or visual quota.

## v16 — topology and semantic lists

Markdown ordered lists express sequence, explanation and reading order; use `1.`, `2.`, `3.`. Use explicit headings for section titles. Unordered bullets express independent facts. Checkboxes are only for actual verifiable actions, not an alternate way to number ideas. The reader preserves these distinctions.

**topology** (data-only): a grouped diagram with circular nodes containing their actual labels and optional icons, with explicit edges. `title` is a short string. `nodes`: array of 2–12 objects, each unique `id` (nonempty string ≤40), `label` (≤24), optional `icon` (same allowlist as journey), optional `detail` (≤350). `groups`: 1–4 objects, each `label` (≤65) and `nodes` (array of 1–4 IDs in display order); assign every node exactly once. `edges`: 0–24 explicit pairs of distinct valid node IDs. Optional boolean `directed` (default false); true draws arrows from first to second. Optional `caption` (≤700). No raw SVG, coordinates, styles, arbitrary markup or fabricated edges. Group layout adapts to screen width. Node details can be selected, but essential meaning must be apparent without interaction. A grouped relationship is not necessarily runtime flow; label conceptual examples and clarify what edges mean. Use only if it beats an ordinary list or prose.

```nass-viz
{"type":"topology","title":"Shared resources — conceptual example","nodes":[{"id":"a","label":"Engineer A","icon":"laptop"},{"id":"b","label":"Engineer B","icon":"laptop"},{"id":"c","label":"Shared Pool","icon":"server","detail":"A shared resource pool, not a dedicated machine for each person."}],"groups":[{"label":"Engineers","nodes":["a","b"]},{"label":"Remote resources","nodes":["c"]}],"edges":[["a","c"],["b","c"]],"directed":false,"caption":"Conceptual access relationships, not a network trace."}
```

For older readers, use the documented graph/flow/groups formats when appropriate. No schema changes to existing visual types.

## v16.1 — clean transcript transport

For the matching reader, surround the final teaching Markdown with standalone plain-text NASS_FINAL_BEGIN and NASS_FINAL_END lines. These markers belong only to the final answer and are not rendered in Reading mode. Do not include execution scaffolding inside them. The original copied content remains available; older Copilot final banners may be recognized by the reader, but ambiguous transcripts cannot reliably recover an answer that was never copied. Explicitly older readers continue to use ordinary Markdown without markers. Visual schemas are unchanged.
