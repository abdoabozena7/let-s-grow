# Codebase Story Mode — style and acceptance examples

**Examples below are scoped to the specific learner question they illustrate, never defaults to copy.** A first-time project or infrastructure explanation must not imitate a focused feature example or start with its records, percentages or algorithms. Use the governing scope and opening rules in SKILL.md.

## Focused feature opening (fictional shop; not a project-level default)

عندنا تلات أسئلة عن متجر: فين طلبي؟ الشحنة هتوصل إمتى؟ إزاي أرجع المنتج؟ صاحب المتجر محتاج يعرف الناس مهتمة بإيه بدل ما يقرأ كل سؤال لوحده. طب ما نجمع الأسئلة اللي بتعبر عن نفس الاحتياج تحت اسم واحد؟ شكل النتيجة كده:

```nass-viz
{"type":"groups","title":"نفس الأسئلة بعد تنظيمها — مثال افتراضي","groups":[{"label":"متابعة الطلب","items":["فين طلبي؟","الشحنة هتوصل إمتى؟"]},{"label":"الاسترجاع","items":["إزاي أرجع المنتج؟"]}]}
```

كل مجموعة لها اسم وأسئلة توضّح المقصود. لو النظام الحقيقي بيسميها Topic، دلوقتي الاسم بقى ليه معنى. محتاجين نكتشف المجموعات أول مرة، نعرف السؤال الجديد ينتمي لفين، ونحدّث المجموعات لما احتياجات الناس تتغير. دي الصورة العامة؛ لو الكود يدعمها، اشرح المرور البسيط من السؤال للنتيجة، ثم اختار السؤال التالي للـzoom. لا تبدأ بتواريخ أو جداول قاعدة البيانات أو معادلات التشابه. استخدم مخطط صغير لو هيختصر المجهود.


These are **invented teaching scenarios**, not documentation of a real company, repository or codebase. Replace illustrative details with verified code facts, or state that the repository could not be inspected.

## A. Categorizing a very large collection of AI-related events/pages

**User:** "لسه داخل على جزء بيحاول ينظم آلاف الـ pages/categories؛ مش عايز syntax، عايز أفهم الـ approach والملفات بتتقسم ليه."

**Good explanation when code is NOT available:**

> بص، المشكلة هنا مش بالضرورة إننا مش عارفين نجيب الداتا؛ ممكن نكون بنجيب حاجات كتير جدًا، بس بالـ raw form صعب حد يطلع منها معنى. فإحنا محتاجين نحول العناصر المتناثرة لمجموعات مفهومة نقدر نحللها. كفكرة تصميم، ممكن نمشي من استقبال الـ item، لتجهيزه في شكل consistent، لتحديد معناه، وبعدها نربط الـ labels أو المجموعات بنتيجة مفيدة للمنتج.
>
> فيه فرق لازم ناخد بالنا منه: `classification` بيختار label من مجموعة معرّفة؛ `clustering` بيكتشف مجموعات من التشابه؛ `retrieval` بيرجع candidates، و`ranking` بيرتبهم. ممكن الحل الحقيقي يستخدم واحد أو أكتر، لكن **مش هقدر أجزم بمين مستخدم عندكم قبل ما أقرأ الكود**.
>
> أول ما نشوف الملفات هنوصل أربع قرارات: الداتا جاية منين، بتتحول لإيه، مين بيقرر الفئة أو الترتيب، والنتيجة بتتخزن/بتظهر فين. بعدين نربط كل قرار بمسؤولية verified من الملفات، مش نقرأ folder tree وخلاص.

If source is accessible, replace hypotheticals with **actual** entrypoints, categorization mechanism (LLM prompt vs embedding similarity vs static mapping vs clustering), postprocessing, confidence interpretation, tests and persistence. No invented metrics or paths.

**Bad:** "الكود فيه KMeans وLLM وEmbeddings و`CategoryService.cs`" without proof or a causal explanation.

## B. ASP.NET endpoint, Service and Repository

**User:** "أنا لسه جديد في .NET. لو كنت بصمم الـ feature دي من الصفر هفكر إزاي؟"

**Good explanation, assuming the actual code confirms the shape:**

> عندنا user بيطلب يغيّر حاجة. الموضوع مش مجرد تعديل field؛ محتاجين نفهم الطلب، نتأكد إنه valid ومسموح، نطبّق business rule، وبعدها نحفظ التغيير ونرجع نتيجة مفهومة. عشان كده توزيع المسؤوليات بيساعد: الـ endpoint بيستقبل ويعرض الـ request، الـ service بياخد قرار الـ business، والـ repository بيتعامل مع التخزين. بس مهم نتأكد من الكود مين بينفذ validation والauthorization فعلًا.
>
> الرحلة: user action → request → checks → domain decision → database → response. هنربط ده بالـ real files اللي بتعمل كل خطوة، وبعدين نقرر نحتاج technical details فين. أول AI-review question: هل الـ response بيتقال عليه success قبل ما الـ write تتم؟ ده احتمال للفحص، مش bug أثبتناه.

**Bad:** Start with teaching `async`, `Task<IActionResult>`, `DI` or `DbContext` syntax before explaining the feature.

## C. A huge file with many helpers

**User:** "الملف ده كبير؛ عايز أعرف هو مسؤول عن إيه والapproach اللي وراه."

**Good:** First place it in the verified feature. Identify 2–5 coherent responsibilities (e.g., choosing records, normalizing, deciding, dispatching). Show input/output and why each exists. Map known callers, dependencies, and downstream results. Distinguish "this file owns X" from "this file delegates X." Offer one real decision to zoom into.

**Bad:** 200-line summary or function-by-function inventory without a problem story; claim a single file represents the entire feature when code shows otherwise.

## D. Technical on explicit request

**User:** "تمام، دلوقتي technical اشرح الجزء اللي بيختار label."

**Good:** Focus on the *real* label-selection function/path only. Show actual input contract, decision branches, fallbacks, model or provider call, returned shape, where the output is consumed, and a targeted test or trace. Explain unfamiliar language features just in time. Do not restart the full feature story or add an exam quiz.

## E. AI-assisted code review

**User:** "الـ AI ممكن يكون عامل إيه غلط هنا؟"

**Good:** Start with implemented behavior confirmed in code. Identify 1–3 plausible failure modes specifically tied to observed contracts or data flow, mark each `confirmed` or `to verify`, and give an inspection/test that would settle the question. Never invent a passing test, real bug, or a framework method.

## F. No logical leaps — explain a sampling-and-filter decision fully

**Invented public-domain teaching scenario, not a real repository or employer pipeline.** A scheduled process produces a shortlist of support topics from recent customer messages. Assume code *actually confirms* that it reads recent messages, sorts by `occurrence_count` descending, keeps at most 3, and only generates a report if at least 2 valid candidates remain.

**Too compressed (FAIL):** "The background pipeline gets the top 3 recent messages. If fewer than 2, it skips reporting."

**Better (PASS, illustrative only):**

> بص، عندنا كل يوم رسائل دعم جديدة. لو عملنا تقرير من أسماء المشاكل اللي فاكرينها من الأسبوع اللي فات، هنفوت الأسئلة اللي الناس بتسألها فعلًا دلوقتي. عشان كده مهمة الـbackground بتقرأ الرسائل الحديثة، وتطلع منها موضوع كل رسالة وعدد مرات ظهوره. بالمثال ده عندنا: `login=8`، `billing=3`، `delivery=5`، `refund=1`. الرقم هنا **عدد المرات اللي ظهر فيها الموضوع**، مش عدد المستخدمين الفريدين. بنرتب تنازليًا: `login(8) → delivery(5) → billing(3) → refund(1)`. وبعدين بناخد **بحد أقصى 3 موضوعات**، يعني محتمل ناخد أقل لو الداتا قليلة. كده الناتج اللي بنسلمه للمرحلة الجاية بقى `[login, delivery, billing]` بدل الأربع موضوعات الخام. وده بيساعد التقرير يركز على الحاجات الأكثر تكرارًا.
>
> بس فيه مشكلة تانية: لو عندنا موضوع واحد صالح بس، تقرير مبني عليه ممكن يكون محدود جدًا. فعشان كده هنا فيه guard في المثال بيتأكد إن فيه **على الأقل موضوعين صالحين بعد الاختيار**. لو أقل، التقرير مش بيتولد في التشغيل ده. أما ليه اتختار رقم `2` تحديدًا، فلو الكود مش موثّق سببه، دي **فرضية تصميم** عن جودة العينة، مش حقيقة نقدر ننسبها للفريق.
>
> إحنا كده عندنا shortlist من موضوعات حقيقية مرتبة، لكن لسه محتاجين نحوّلها لتقرير مفهوم. وده بالظبط اللي المرحلة التالية بتعمله باستخدام نفس القائمة.

**Test the response for:** what starts the process, what the inputs represent, origin of the score, concrete sorting order, maximum vs exact cap, what the count threshold applies to, what is skipped, rationale vs inferred rationale and next handoff. If any link is not proven in real code, mark it as open rather than substituting the fictional scenario.

## G. Anti-jump test for any technical subject

The user points to a statement like "The classifier normalizes inputs before inference" or "An API caches results for 30 minutes." A passing explanation introduces **what inputs**, why normalization/caching is needed, a concrete before/after, what the time window/normalization rule actually means and its provenance, failure/expiry behavior if verified, and how the downstream consumer uses the result. It avoids starting at a low-level method signature or declaring the magic constant "for performance" without documentation.

## H. First-time learner: mental movie before jargon (fictional generic example)

**Bad:** "Scheduled worker loads active domains, applies a freshness gate and routes selected projects to a message queue." The reader has never learned what a project or domain means, what the data looks like, or why checks occur.

**Better (illustration only, not actual system behavior):**

> بص، تخيل إن محل كتب عنده موقع اسمه `books.example`. وإحنا عايزين معلوماته اللي بنعرضها تفضل حديثة. عندنا كارت بسيط للموقع: `shopName = محل كتب`، `website = books.example`، `lastChecked = السبت`. **دي داتا افتراضية للتوضيح، مش قرأتها من قاعدة بيانات**.
>
> طيب مش منطقي نراجع كل المواقع كل دقيقة. فإحنا كل فترة بنبص على الكروت دي ونشوف مين فعلًا محتاج مراجعة. تخيل إن يوم الفحص الخميس والقاعدة بتقول لازم يعدي 5 أيام من آخر مراجعة. الموقع اللي اتراجع السبت دخل عليه 5 أيام، فنختاره. موقع تاني اتراجع امبارح لسه بدري عليه، فنسيبه. إذن **موعد الفحص حاجة، وقرار إن الموقع يتحدّث حاجة تانية**. الناتج عندنا دلوقتي قائمة المواقع اللي محتاجة شغل، مش كل المواقع الموجودة.
>
> لما نوصل للمرحلة اللي بتعمل المراجعة، هنشوف هي بتاخد من القائمة إيه، وبتطلع إيه، وبعدين نربط ده بالملف الحقيقي. لكن الأول لازم نثبت شكل المعلومات اللي الكود بيقراها فعلًا.

**Acceptance:** explain the ordinary record, show before/after, keep same item, distinguish check from eligibility, only introduce exact technical names after meaningful example, explicitly state fictional values and read-only access boundaries.

## I. Live database access claim

If user asks for the shape of the stored dataset, code presence alone is insufficient. PASS: inspect accessible authorized read-only data tools and show safe genuine sample only when access exists; else inspect schema/fixtures and show verified keys with invented clearly labeled values. FAIL: "I opened the database" after reading an SDK class or repository method.


## Design reconstruction example (fictional generic service)

Assume inspected code in a fictional report service confirms two scheduled checks per week and a separate minimum report age of seven days. The design motivations below are illustrative, not documented facts.

FAIL: “The system checks twice weekly and refreshes reports older than seven days.” Even adding an age calculation and a final rationale does not show how the two decisions arise.

PASS: “إحنا عملنا تقرير للمتجر، بس الداتا بتتغير. طب نعيد بناء التقرير مع كل عملية جديدة؟ ينفع لو محتاجين تحديث لحظي، بس ممكن نكرر شغل كتير. فممكن بدل كده نعمل فحص دوري؛ يوميًا أو أسبوعيًا مثلًا. الكود في المثال اختار فرصتين للفحص في الأسبوع. بس لو متجر اتحدث من يومين، هل كل فرصة فحص معناها نعيد بناء تقريره؟ لأ، ممكن نفصل بين ميعاد الفحص وعمر تقرير المتجر. الكود هنا اشترط مرور سبعة أيام. لو عمر التقرير خمسة أيام هيتساب؛ لو ثمانية أيام هيدخل، مع افتراض تحقق باقي الشروط. ليه سبعة تحديدًا مش خمسة؟ ده محتاج دليل على قرار المعايرة، مش مجرد وجود الرقم في الكود. كده المرحلة الجاية هتاخد المتاجر المؤهلة بس.”

The example demonstrates a design argument, not an account of what the actual authors thought. Use real code to resolve equality boundaries and preserve the same record throughout.

## Concept-before-name and reader-native visual example

FAIL: "هنراجع الخريطة كل أسبوع." The learner has no idea what the object is, its contents, or why it exists. A later picture does not fix the initial unexplained dependency.

PASS (generic fictional shop): "وصلنا تلات أسئلة عن المتجر: سؤال عن سعر كتاب، وسؤال عن الشحن، وسؤال عن وقت التوصيل. لو سبنا كل سؤال لوحده، هنصعّب على نفسنا معرفة الاهتمامات المشتركة. طب ما نعمل مجموعتين: واحدة للأسعار، وواحدة للشحن والتوصيل؟ تخيل شكلها كده، وكل مجموعة ليها اسم والأسئلة اللي تحتها."

```nass-viz
{"type":"flow","title":"تجميع الأسئلة المتشابهة — مثال افتراضي","nodes":[{"id":"raw","label":"أسئلة متناثرة","detail":"إيه سعر كتاب؟ وهل فيه شحن؟ وإمتى يوصل الطلب؟"},{"id":"price","label":"أسعار الكتب","detail":"إيه سعر كتاب؟"},{"id":"shipping","label":"الشحن والتوصيل","detail":"هل فيه شحن؟ وإمتى يوصل الطلب؟"}],"edges":[["raw","price"],["raw","shipping"]]}
```

"كده بدل ما عندنا ٣ نصوص متناثرة، عندنا مجموعتين نقدر نستخدمهم لفهم الناس بتسأل عن إيه. لو الكود الحقيقي بيسمي التجميعة دي topic map، دلوقتي نقدر نسميها خريطة المواضيع ونبدأ نفكر إزاي نحافظ عليها مع تغيّر الأسئلة." This is a conceptual sketch, not a claim about a real storage structure. Use the exact actual schema when explaining the implementation.

Use the same reader-native format for later concepts and decisions, not just this first picture. See [NASS format](nass-visual-reader.md).


## Local Depth, Global Simplicity — one mechanism, not a compressed inventory

Generic fictional shop, no workplace data. Assume an inspected illustrative system really compares numeric semantic representations, uses a representative direction, and rejects insufficient matches. The drawings below are teaching simplifications, not measured model outputs or a claim about any specific production centroid formula.

**FAIL:** "النظام بيعمل sampling، وبعدين LLM وembeddings، ويطلع centroid ويستخدم threshold في classification." Even if accurate, it introduces a stack of dependent concepts without building their meaning.

**PASS global orientation:** "عندنا مجموعات بتعبّر عن احتياجات الناس. محتاجين نكتشفها، ونعرف السؤال الجديد ينتمي لفين، ونحدّثها لو الاهتمامات اتغيرت." Show a small input and useful grouped output before this map. Then choose one question: how do we decide where a new question belongs?

**PASS local explanation:**

"فين طلبي؟ والشحنة هتوصل إمتى؟ نصين مختلفين، بس الاتنين عن متابعة الطلب. لو الكمبيوتر قارن الحروف بس، ممكن ما يلاحظش الشبه. طب لو عندنا طريقة تحول كل نص لأرقام بحيث المعاني القريبة تطلع في اتجاهات قريبة؟ تخيل التلات أسئلة كأنهم أسهم:"

```nass-viz
{"type":"vectors","title":"اتجاهات مختلفة للمعاني — مثال ثنائي الأبعاد افتراضي","vectors":[{"label":"أين طلبي؟","x":1,"y":0.2},{"label":"متى تصل الشحنة؟","x":0.8,"y":0.4},{"label":"كيف أسترجع المنتج؟","x":0.1,"y":1}]}
```

"السهمين بتوع الطلب قريبين من بعض، والاسترجاع اتجاهه مختلف. ده مجرد مثال مرسوم في بُعدين؛ الأرقام الحقيقية بتنتج من الموديل. التمثيل الرقمي للنص اسمه Embedding."

"دلوقتي عندنا سهم لكل سؤال في المجموعة. لو عايزين نعرف السؤال الجديد قريب من المجموعة، ممكن نقارن بكل أمثلتها. أو نعمل سهم يمثل اتجاهها العام، زي متوسط الأسهم، ونقارن بيه."

```nass-viz
{"type":"vectors","title":"اتجاه يمثل المجموعة — مثال مبسط","vectors":[{"label":"أين طلبي؟","x":1,"y":0.2},{"label":"متى تصل الشحنة؟","x":0.8,"y":0.4},{"label":"متوسط السهمين","x":0.9,"y":0.3}]}
```

"السهم المتوسط هنا بيسهّل المقارنة. ده تصور مبسط لفكرة Centroid؛ لو الكود بيطبّع المتوسط أو يدخل اسم المجموعة في الحسبة، اشرح ده لما يبقى لازم للفهم، وما تدعيش إن الرسم هو الحساب الفعلي."

"بس لو سؤال الاسترجاع أقرب لمجموعة الشحن من كل الاختيارات التانية، مش معناه إنه عن الشحن. محتاجين نسمح للمجموعة تقول: السؤال بعيد، مش بتاعي. شوف الفرق بين درجتين افتراضيتين:"

```nass-viz
{"type":"bars","title":"قبول السؤال — درجات وحد افتراضيان","max":1,"threshold":0.7,"items":[{"label":"متابعة طلبي","value":0.9,"note":"قريب كفاية"},{"label":"استرجاع المنتج","value":0.3,"note":"لا يدخل هذه المجموعة"}]}
```

"حد القبول ده بنسميه Threshold. لما نختار من المجموعات المعروفة اللي عدّت الحد، أو نسيب السؤال بلا مجموعة لو مفيش اختيار مؤهل، دي فكرة Classification. كده فهمنا إزاي نستخدم المجموعات بعد ما اتبنت. لسه فيه سؤال منفصل: إمتى نغيّر تعريف المجموعة لو ظهر نوع جديد من الأسئلة؟"

These are several short connected beats serving one learning outcome. If the actual mechanism differs, preserve the actual behavior. In a real answer do not introduce a separate mechanism such as scheduling, extraction or repair within this focused teaching unit. No forced quota; each visual has a distinct job.

## Editorial teaching design — formatted opening (generic fictional example)

The following illustrates visual hierarchy and reading rhythm, not a complete explanation or a mandatory template. Use a natural title, then real headings for meaningful transitions.

> FAIL: two giant paragraphs with inline bold labels, several unfamiliar terms, and a final diagram. Even a good reader cannot infer a missing teaching structure.

For this particular feature, the following shows one possible editorial structure. It is not a general opening template:

# إزاي نفهم الناس بتدور على إيه؟

تخيل إنك صاحب متجر وعايز تعرف احتياجات الناس بدل ما تقرأ كل سؤال لوحده.

## من أسئلة متفرقة لمجموعات مفهومة

Show a small concrete groups visual and explain the representation before naming it. A definition may then be highlighted if useful:

```nass-viz
{"type":"lesson","kind":"definition","title":"Topic","text":"مجموعة ليها اسم وأمثلة بتوضح الاحتياج المشترك، مش قائمة بكل سؤال ممكن يدخلها."}
```

## طيب هننفذ الفكرة دي إزاي؟

```nass-viz
{"type":"roadmap","title":"ثلاث مسؤوليات مفاهيمية","items":[{"title":"اكتشاف المجموعات","detail":"إزاي نعرف الاحتياجات المشتركة؟"},{"title":"استخدام المجموعات","detail":"إزاي نحدد مكان سؤال جديد؟"},{"title":"تحديث المجموعات","detail":"إزاي نواكب تغير الاهتمامات؟"}]}
```

Then develop one local mechanism with its own question heading, connected prose and the appropriate actual visual. Do not introduce every algorithm in the roadmap. A takeaway block is optional at a meaningful closure. Avoid duplicating prose inside the blocks. Use verified code evidence and label examples fictional.

## Layered depth and English terminology — worked generic mechanism

Fictional support-message grouping system; assume inspection confirms an extraction step followed by a refinement step. The examples are hypothetical, not actual model responses or an actual storage schema. Do not copy this behavior into an unrelated system.

**FAIL:** "نختار الاستعلامات ونطلع المواضيع وبعدين ننقّيها." This neither preserves the English engineering vocabulary nor shows how the process works. Also FAIL: a paragraph listing Extraction, Refinement, Embedding and Classification without teaching their data flow.

**PASS (local mechanism):** بعد ما اختارنا النصوص اللي هنعرضها على الموديل، معانا Input شكله كده:

```nass-viz
{"type":"groups","title":"Input — fictional support Queries","groups":[{"label":"Selected Queries","items":["track my order","where is my parcel","return an item","return deadline"]}]}
```

إحنا محتاجين نطلع اسم مفهوم لكل احتياج وأمثلة توضّح معناه. عشان كده ندي الـLLM النصوص ونطلب منه يقترح مجموعات حسب المعنى. دي مرحلة Topic Extraction. تخيل إن الرد الأول طلع بالشكل ده:

```nass-viz
{"type":"groups","title":"Topic Extraction — possible Output","groups":[{"label":"Order Tracking","items":["track my order"]},{"label":"Parcel Tracking","items":["where is my parcel"]},{"label":"Returns","items":["return an item","return deadline"]}]}
```

بص على أول مجموعتين. الاتنين بيتكلموا عن تتبع الطلب، فلو نشرناهم منفصلين ممكن نفس الاحتياج يتقسم على اسمين. محتاجين خطوة تراجع المجموعة كاملة، مش كل Query لوحدها. نسميها Topic Refinement. في النظام الافتراضي، Input بتاعها هو الاقتراحات بالأسماء والأمثلة. ممكن تدمج الاقتراحات المتشابهة وتحافظ على اللي مختلف:

```nass-viz
{"type":"transform","title":"Topic Refinement — illustrative change","frames":[{"label":"Before Refinement","items":[{"label":"Order Tracking","value":"track my order"},{"label":"Parcel Tracking","value":"where is my parcel"},{"label":"Returns","value":"return an item; return deadline"}]},{"label":"After Refinement","items":[{"label":"Delivery Tracking","value":"track my order; where is my parcel","status":"changed"},{"label":"Returns","value":"return an item; return deadline","status":"kept"}]}]}
```

كده الـOutput بقى تعريفين قابلين للاستخدام، بدل تلاتة منهم اتنين متداخلين. في الكود الحقيقي، وضّح المدخلات وشكل الرد والتحقق من الرد الفاضي أو الفاشل لو السلوك ده مؤثر في المسار الحالي. المرحلة اللي بعدها محتاجة تستخدم التعريفات دي عشان تحدد مكان Query جديدة. لسه ما شرحناش آلية Classification؛ دي وحدة تعليمية منفصلة هنكملها بدل ما نحشرها في فقرة Refinement.

```nass-viz
{"type":"detail","title":"Implementation notes — optional","text":"In a real system, inspect the actual response schema, validation and model configuration. This fictional example does not assert a particular provider, limit or exact response fields."}
```

In a real answer, optional detail must contain useful verified facts, not a generic instruction to inspect code. This note merely marks the fictional example's limits. Preserve all requested substantive mechanisms with a small coverage map, not an exhaustive report or a promise of future work without user continuation.


## Worked Visual Explanation — generic greedy coverage

This is an invented workshop example, not a description of any workplace algorithm. Assume an illustrative implementation chooses the kit covering the most currently uncovered tasks, breaks ties alphabetically, and stops when all tasks are covered. The greedy algorithm is not guaranteed optimal in general.

**FAIL:** "Greedy selects maximum coverage, resolves ties, then stops. It also has limits and fallback." This leaves all execution to the reader.

**PASS:** معانا أربع شغلانات لازم نغطيهم بأدوات، وكل Kit فيه أدوات مختلفة. عايزين نختار Kits قليلة من غير ما نسيب شغلانة ملهاش أداة. الـInput شكله كده:

```nass-viz
{"type":"groups","title":"Input — fictional tool kits","groups":[{"label":"Kit A","items":["Cut","Drill","Measure"]},{"label":"Kit B","items":["Sand","Measure"]},{"label":"Kit C","items":["Drill","Sand"]}]}
```

ممكن نختار كل الـKits، بس هنكرر أدوات كتير. طب نبدأ بالـKit اللي يغطي أكبر عدد من الشغلانات اللي لسه محتاجة أدوات؟ بعد كل اختيار نشيل الشغلانات اللي اتغطت من قائمة المطلوب ونحسب الاختيار اللي بعده على الباقي، مش على العدد الأصلي. ده Greedy Coverage.

```nass-viz
{"type":"transform","title":"Greedy coverage — fictional workshop example","frames":[{"label":"Initial state","items":[{"label":"Selected kits","value":"None"},{"label":"Uncovered tasks","value":"Cut · Drill · Measure · Sand"}],"note":"Goal: cover every task with as few kits as this greedy run finds."},{"label":"Choose Kit A","items":[{"label":"Selected kits","value":"A","status":"added"},{"label":"Uncovered tasks","value":"Sand","status":"changed"}],"note":"A covers three uncovered tasks; B and C cover two each."},{"label":"Choose Kit B","items":[{"label":"Selected kits","value":"A, B","status":"changed"},{"label":"Uncovered tasks","value":"None","status":"changed"}],"note":"B and C each cover Sand; the fictional alphabetical tie-break chooses B."}]}
```

في أول خطوة Kit A غطى Cut وDrill وMeasure. فضل Sand بس. دلوقتي Kit B وKit C متعادلين: كل واحد هيغطي Sand. في المثال الافتراضي الـTie-break بالأبجدية، فاختارنا B. الـOutput هو A وB؛ الأربع شغلانات اتغطوا.

لو فيه شغلانة زي Paint ولا Kit بيغطيها، الخوارزمية مش المفروض تفضل تختار أدوات للأبد. لازم يبقى فيه قرار واضح لما مفيش أي اختيار بيقلل المطلوب. المثال هنا مش بيحدد الـFallback الحقيقي؛ في شرح كود فعلي ارجع للسلوك المؤكد قبل ما تقول بيحصل إيه.

لاحظ إننا فهمنا الحركة الأساسية قبل أي شروط إضافية. لو الكود الحقيقي فيه minimum count أو quality gate، اشرح كل شرط بعد ما يبقى سبب وجوده مفهوم، وبيّن تأثيره على نفس الحالة أو حالة حدية صغيرة. ما تحذفش الشرط ولا ترميه وسط قائمة أرقام. Use the real algorithm, not this hypothetical rule, in source-grounded explanations.

## Engagement examples — illustrate intent, not reusable wording

Illustrative situation A (large dataset): the learner wants to analyze a day of events and might first try downloading the files locally. Explain the practical transfer/storage limitation, then why remote processing makes sense. Continue into the next verified design question. A vivid expression for those constraints is optional; it must not become a named lesson or repeated heading.

Illustrative situation B (cache): the learner requests the same report twice. Show the repeated work, then what reusing the first result changes and why invalidation matters. This is a different opening, with different terminology and no prescribed number of problems.

Anti-example: opening with all technology names, saying the lesson is a certain metaphorical story, and naming every section after that metaphor. This copies surface wording but misses the learner's situation. These examples are not text to reproduce. Adapt the underlying engagement principle to actual context and evidence.

## First encounter — dependency-order examples (generic, not scripts)

**FAIL:** “A client sends an authenticated request to a scheduler, which allocates containers on a cluster; a driver coordinates executors.” This may be a correct execution summary, but a newcomer has not learned what machines exist, who uses them, what resources are being allocated, or why these roles exist. A diagram of the same labels is not a repair.

**PASS principle:** A learner wants to analyze a dataset too large for an ordinary local workflow. Give the concrete scale with its evidence or assumptions. Establish that the work can run on other machines; introduce a cluster as cooperating computers, and distinguish shared team resources from the learner's device where evidence supports that model. Teach storage, compute and resource allocation when each becomes relevant. Explain what a request carries and how authorized access works before using a specific authentication mechanism as a premise. Only then connect the real component names in the runtime diagram. Verify the actual deployment; this is a learning-order illustration, not a universal architecture or mandatory outline.

**Different domain:** For a model inference service, first explain what a prediction request contains and what result is needed, then why batching multiple inputs could help; introduce batching and its trade-offs before discussing a batch scheduler. Do not assume knowledge of queues or GPUs if the learner has not demonstrated it. Use direct answers for familiar or narrow topics. The aim is prerequisite closure, not definitions of every English word.
