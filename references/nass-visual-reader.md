# NASS Visual Reader v8 — authoring contract

The user reads copied agent replies in NASS, not necessarily in the agent's chat UI. This contract is based on the v8 reader's fenced Markdown parser and allowlisted JSON renderers. No proprietary source, reader HTML or workspace data is stored here.

## Mandatory visual-first Codebase Story Mode

Teach the object before naming it: show the ordinary input, why it is insufficient, propose a concrete representation, make its shape visible, explain its fields/relationships and utility, THEN introduce the actual system term. Example: scattered bookshop questions → desire to recognize common interests → groups of related questions with names and representative members → show the groups → only then introduce “topic map” if the inspected implementation actually uses that concept. Distinguish illustrative grouping from actual persisted structure. Do not assume the learner understands an earlier state merely because the code has it; explain its construction or origin before using it in a new story. A heading, diagram label, caption or analogy must not introduce an unexplained term ahead of its meaning.

Use frequent meaningful visuals inline: one for each major new conceptual object, data transformation, consequential branch/choice or quantitative relationship that benefits from seeing it. For a substantial multi-stage explanation, normally several blocks, distributed throughout the story (often one or more per major stage). Never impose a global 1–3-block cap. No visual for trivial answers or where it would be misleading; don't draw decorative duplicates. Explain briefly what to look at before each block, and interpret the result and handoff after it. Preserve exact data and all branches in surrounding prose, not solely hidden in clickable details.

## Output transport — independent of chat capabilities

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

- Every significant new term is earned through purpose, example and visible shape before naming it.
- Visuals appear at the point of learning, not only after the full story.
- Each block parses as JSON, uses a supported type and valid references, and agrees with the running example and prose; do not claim live data or measured results for fictional inputs.
- No fallback based solely on whether the agent chat renders visuals, and no forced quiz.
- Preserve Design Reconstruction, source evidence, precise counts/branches, privacy and the existing exam curriculum.
