# Study My Way 👑

**Your portable Egyptian-Arabic tutor and AI-first codebase explainer — for GitHub Copilot and ChatGPT.**  
مذاكرة أي مادة بطريقتك، وكمان فهم الـcodebase كقصة: المشكلة → الـapproach → مسؤوليات الملفات → مراجعة قرارات التصميم، من غير الغرق في syntax.

## 🧠 NEW: Codebase Story Mode for GitHub Copilot

Use **the same skill** for two modes: **Codebase Story Mode** when exploring real engineering code, or **Exam Study Mode** when studying lectures and solving instructor problems. The original exam-tutoring rules remain intact.

With Copilot connected to the files your workplace permits, the code mode explains: **the actual problem → why this approach → real input/decision/output flow → verified groups of files → architectural trade-offs → AI-generated-code review questions**. It deliberately avoids syntax, invented file responsibilities and forced quizzes until you ask for technical depth. **Mental Model First:** show the desired result early, explain a small responsibility map, then zoom into coherent mechanisms. Precise constants and rare branches are deferred unless relevant; no logical gaps within the current learning goal.

**[Copilot setup and copyable prompts](COPILOT-SETUP.md)** · **[Codebase storytelling protocol](references/codebase-storytelling.md)** · **[Example explanations](references/codebase-examples.md)**

Recommended personal installation path: `%USERPROFILE%\.copilot\skills\study-my-way\SKILL.md` (Windows). Install this repository's **root contents** into that directory, then verify the skill in Copilot Agent Mode. Follow the guide for steps and enterprise-policy caveats.

```text
/study-my-way اشرحلي الـ feature دي من أول المشكلة للـ approach،
وبعدين اربط كل خطوة بالملفات الحقيقية. من غير technical تفاصيل دلوقتي.
```

### First-Encounter Story Mode (new)

For a new feature, show a recognizable input and useful output before mechanics. If the reader says `مش فاهم`, repair the specific missing mental picture instead of restarting or expanding the whole feature unless necessary. Use a tiny example and local before/after states for consequential decisions at the current learning level. Real data is used only with authorized read-only access; illustrative values are labeled.

## 📥 Use in another ChatGPT account

**Repository:** https://github.com/abdoabozena7/let-s-grow

1. Open this repository and choose **Code → Download ZIP**.
2. Extract the archive. The skill entry point is **SKILL.md**, alongside **references/** and **agents/**.
3. On the target account, if custom Skills upload is available, upload a ZIP that contains these files directly at its root (not in an extra nested folder). You can create such a ZIP from the extracted folder contents.
4. Start a new chat, upload your lectures, then type:

> ذاكر معايا المادة دي بطريقتي. حلل المحاضرات كلها، استخرج المسائل والنظري، وابدأ بأول مسألة.

**If custom Skills upload is unavailable:** give the target ChatGPT a link to `SKILL.md` in this repository and ask it to read and follow that document, along with the linked files in `references/`. This is prompt-based use, not a guaranteed native Skill installation. You can also copy the files into the chat if GitHub access is unavailable.

## 🔍 Core workflow

**Audit lectures → map questions and theory → solve lecturer-worked problems one micro-step at a time → exam-ready theory → active-recall and cheat sheets.**

- Egyptian Arabic explanation + English technical terms and exam answers.
- Don't assume what page hints were omitted; audit supplied documents.
- Ask one decision-based question per step (not mindless arithmetic).
- Show complete resulting tables and matrices when skipping repetitive calculations.
- End every completed problem with a full ordered recap.
- Use mental links, comparison prompts, practical exam answer forms, and spaced recall.
- Distinguish a slide typo from validated calculations; never invent lecturer outputs.

## 📂 Files

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Routing between codebase-story mode and original exam tutor |
| [Copilot setup](COPILOT-SETUP.md) | Personal install, approved workspace use and prompts |
| [Codebase storytelling](references/codebase-storytelling.md) | Problem-first reasoning and verified file map |
| [Codebase examples](references/codebase-examples.md) | Egyptian-style conceptual explanations |
| [Intake and coverage](references/intake-and-coverage.md) | Lecture auditing and coverage |
| [Procedural tutoring](references/procedural-tutoring.md) | Numerical problems, code, diagrams |
| [Theory and retention](references/theory-and-retention.md) | Exam theory and mental links |
| [Output templates](references/output-templates.md) | Maps, tables, checkpoints, recap |
| [Acceptance scenarios](references/acceptance-scenarios.md) | Behavior test cases |
| [Agent metadata](agents/openai.yaml) | UI metadata |

## ⚠️ Portable, not account-synced

This repository contains the actual tutor instructions, independent of any one ChatGPT account's memory. Sharing a repository URL does not automatically install a native Skill in someone else's account; the account must have suitable skill functionality or read the instructions manually. Changes to this repository do not automatically update a previously uploaded ZIP.

MIT-style sharing is not presumed; please respect the repository owner's preferred licensing terms.

### Design-reconstruction teaching

Codebase Story Mode builds the design problem before revealing the major choices that matter to the current learning goal. It distinguishes plausible rationale from documented intent and defers implementation details until useful. The cognitive-load gate checks early payoff, local examples, purposeful visuals and meaningful closure. Local Depth, Global Simplicity also prevents compressed technical inventories: explain one local mechanism with prerequisite concepts and visible representations, while keeping the global overview simple. Exam Study Mode is unchanged.

### Mental-model visuals and editorial design with NASS v10

Codebase explanations teach the purpose and concrete shape of each important concept before naming it, and include purposeful inline reader-native `nass-viz` JSON blocks. Copilot does not need to render them: copy the Markdown reply into NASS Visual Reader v10. See the [NASS authoring contract and supported examples](references/nass-visual-reader.md). No ASCII or chat-specific fallback based on Copilot's display capabilities.

NASS v9 adds groups, equal-scale 2D vectors, step-through transformations, timelines, undirected graphs and collapsed optional detail. Choose visuals for comprehension, not quantity. All v8 types remain compatible.

NASS v10 adds a clearer heading/body hierarchy, narrower reading measure, and native `lesson` (definition/question/takeaway) and `roadmap` blocks. The skill now requires semantic Markdown hierarchy for substantial explanations, short connected paragraphs, selective emphasis, and purposeful visuals without losing local reasoning depth. All previous visual formats remain compatible.

### English-first terminology and layered mechanism depth

Codebase Mode keeps canonical English engineering terms in Egyptian-Arabic explanations and visuals. A from-scratch or design-oriented request moves from the mental model to concrete mechanism teaching: Input, operation, Output, consequential rules and handoff. Optional implementation notes use existing NASS v10 detail blocks; remaining substantial mechanisms stay in a compact coverage map for continuation. No arbitrary word limit or summary-only response.


### Worked Visual Explanation

Nontrivial mechanisms now include a concrete execution trace with meaningful intermediate states and reasons, not just an algorithm summary or a before/after picture. Existing NASS v10 transform, graph, vectors and bars blocks show what changes and why. Explain defining rules at their point of use, then separate additional safeguards, exact configuration and fallback. Preserve local depth without expanding every unrelated mechanism in one reply. Older stylistic preferences do not override the current teaching protocol.

## NASS v13 — visual-first teaching

Current authoring contract: **v13**. The new reader supports connected `journey` diagrams, labeled `decision` branches and `data-layout` comparisons, in addition to existing visual types. The skill chooses diagrams by their semantic teaching purpose and puts them close to the relevant question. Full paths are visible, not just isolated state tables. The final-response delivery gate, existing teaching modes and older supported formats remain intact. Use the matching v13 HTML reader; explicitly older readers can use their supported equivalent formats. See [authoring contract](references/nass-visual-reader.md) and [manual acceptance scenarios](references/acceptance-scenarios.md).

### v15 — comprehension before decoration

The v15 teaching refinement starts from a familiar, concrete task and the learner’s plausible first attempt, then lets real consequences motivate design decisions. Example metaphors and hooks illustrate how to engage the learner; they are not reusable scripts, headings, mandatory problem counts or vocabulary. It applies a per-visual usefulness gate: simple verification procedures use Markdown checklists, independent items use ordinary lists, and diagrams reveal actual relationships or transformations. The v13 visual schema remains compatible; there is no new format requirement.

### Natural Egyptian-English engineering speech

English-first now covers familiar everyday engineering vocabulary (Query, Request, Response, Server, Filter, Storage, Row, Logs), not only named algorithms and products. Egyptian Arabic remains the story and reasoning language; no literal technical translation or forced English for ordinary words. Applies to prose and visuals without changing reader formats.

### First-encounter prerequisite gate

A first-time project explanation assumes general engineering literacy, not knowledge of the project's environment or specialized architecture. It teaches the necessary conceptual dependencies and shared/local/remote context before relying on new terms. Early payoff uses familiar roles; detailed architecture diagrams and verification steps follow the relevant teaching. A silent first-use audit covers headings, prose, visuals and examples. Meaningful real-world stakes motivate the story; no forced hooks or unverified deployment claims. Reader formats remain unchanged.

### v16 — semantic navigation and diagrams

The v16 authoring contract separates numbered explanations from actionable checklists and adds grouped circular-node topology diagrams with explicit connections. Older formats remain supported. Use the matching v16 HTML reader for topology; all teaching and evidence rules remain in place.

### Scope-first opening refinement

First-time explanations match the user's actual question: project, architecture, feature or algorithm. A clear title and recognizable real situation come before specialized examples. No mandatory early numerical result, fixed input count or arbitrary worked subfeature. Deep explanations cover real mechanisms at the requested level, and worked traces remain required when the selected mechanism needs them. Existing formats and exam study remain unchanged.
