# Install Study My Way in GitHub Copilot / VS Code

This is the **same original portable study skill**, now with an additional **Codebase Story Mode** for architecture-first understanding of real workplace code. The repository contains generic instructions only; **no company source code or proprietary data**.

## Recommended: personal agent skill (keeps company repositories unchanged)

1. Download the GitHub repository ZIP (Code → Download ZIP), or clone it locally.
2. The **root of this repository** already has `SKILL.md`, `references/`, and `agents/`. Put these contents together inside `study-my-way`, directly under:
   - Windows: `%USERPROFILE%\.copilot\skills\study-my-way\SKILL.md`
   - macOS/Linux: `~/.copilot/skills/study-my-way/SKILL.md`
3. Quick clone on **Windows PowerShell** (when folder does not already exist):
   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.copilot\skills" | Out-Null
   git clone https://github.com/abdoabozena7/let-s-grow.git "$HOME\.copilot\skills\study-my-way"
   ```
4. Open your approved company workspace in VS Code and use GitHub Copilot **Agent Mode**. Open the Command Palette and `Chat: Open Customizations` to inspect Skills; if listed, invoke `/study-my-way`.
5. Automatic selection is not guaranteed: if necessary, use the explicit slash command and ask for a *codebase story*. Company/enterprise policy can restrict skills or agent access; don't bypass those rules.

## Update an existing personal installation

The clone command above is for a new installation only. For a Git-based installation, check the existing copy before updating it:

```powershell
$skill = "$HOME\.copilot\skills\study-my-way"
git -C $skill remote -v
git -C $skill status --short
```

If the remote points to this repository and the working tree is clean, run `git -C $skill pull --ff-only`. If the remote differs, local changes exist, or the pull fails, stop and inspect the existing copy rather than overwriting or resetting it. For a ZIP-based installation, back up the current skill folder and replace the skill files with the latest extracted root contents; do not create a second nested installation.

Reopen Copilot's agent session, verify the discovered skill path, and use the fresh-session test below. Updating files alone does not prove that the host loaded the new instructions.

## Copyable first prompts

**First look at a feature:**

> /study-my-way أنا أول مرة أدخل الـfeature دي. اقرأ الكود المتاح ليك في الـworkspace وابدأ بالقصة بالمصري: المشكلة اللي بنحلها، الـapproach والقرارات اللي وراه، رحلة input → decision → output، وبعدها وزّع الخطوات على الملفات الحقيقية ومين بينادي مين. مثال صغير، من غير syntax أو line-by-line. افصل confirmed عن inference، وماتغيّرش أي ملفات.

**Opened a large file:**

> /study-my-way اشرحلي الملف المفتوح من وجهة نظر المشكلة اللي بيحلها والـapproach. حدد مسؤولياته، الـinput/output لكل جزء، ومكانه بين الـcallers والـconsumers اللي اتأكدت منهم. بلاش قائمة functions أو شرح C# syntax دلوقتي.

**Go technical after understanding the story:**

> /study-my-way تمام، دلوقتي technical deep dive في الجزء اللي بيحدد النتيجة، بالـverified code paths والـbranches والفشل المحتمل. ما تعيدش overview من الأول.

**AI-first review:**

> /study-my-way بعد ما توضح الـapproach، إيه اللي الـAI-generated implementation ممكن يكون ناسيه؟ فرق بين bug مثبت وrisk محتاج اختبار، ووريني طريقة التحقق من الـworkspace من غير edits.

**Follow up when Copilot skips reasoning or overloads the reader (same chat):**

> /study-my-way مش فاهم الفكرة دي. ارجع بس للجزء اللي ناقصني: وريني المشكلة والشكل اللي عايزين نوصله، وبعدين قرار واحد بمثال صغير ورسم NASS لو هيساعد. اشرح ليه القرار مهم، وإيه اللي اتغير، من غير ما تعيد المشروع كله أو تدخل في الأرقام والتفاصيل اللي مش لازمة دلوقتي.

**Start from zero (new chat):**

> /study-my-way أنا أول مرة أفهم الـfeature دي. اشرحلي من الصفر عشان أقدر أفهم وأصمم الـapproach بنفسي. استخدم NASS v10.

**Test the installed skill:** Use the short new-chat prompt above with a selected feature or file. Do not paste a giant teaching prompt that masks whether the skill works. Read the response in NASS, apply the fresh-session checks in references/acceptance-scenarios.md, then send `كمل` and a focused technical question to test progression. Fail dense summaries that name several dependent unfamiliar mechanisms in one paragraph, even if the response is short. Local Depth, Global Simplicity reduces breadth rather than shortening the causal explanation.

## If Copilot returns only "Task completed"

A completion banner is not the teaching response. Collapse the agent steps and verify that the final chat message itself contains the explanation and its literal NASS Markdown blocks. If the final message only says the explanation is above, use the recovery prompt in the same chat:

> اعرض الشرح نفسه بالكامل في الـfinal chat response، بالـMarkdown وnass-viz blocks. ما تكتفيش برسالة إن التاسك خلصت، وما تعتمدش على الخطوات اللي فوق.

Then verify the installed skill path and refresh the session using the update instructions above. A repository update cannot by itself prove that Copilot loaded the new skill or that its UI preserved the final response.

## Company privacy and scope

The skill is generic and does not grant new access. Copilot can only see files allowed by your existing company setup. Don't paste private code into personal external chats or public repos; explanations should remain inside the approved workspace. For simple explanations, stay read-only.

## Documentation

- https://code.visualstudio.com/docs/agent-customization/agent-skills
- https://docs.github.com/en/copilot/concepts/customizations/agent-skills

For codebase explanations, use Mental Model First (complete conceptual overview before technical zooms) and the [NASS v10 authoring contract](references/nass-visual-reader.md). Update your personal installed skill files and reopen the agent session if discovery is cached. No company repo change is required.

Use the v10 reader for the new lesson and roadmap blocks. Evaluate editorial hierarchy as well as understanding: meaningful headings, short connected paragraphs, local diagrams, and no dense or decorative cards.

For a new feature, the short test prompt should produce English engineering terminology in Egyptian-Arabic prose, an early mental model, and actual worked mechanisms (Input, operation, Output and defining rules). Judge both comprehension and information preservation, not only response length or presentation. NASS v10 remains compatible.


For the fresh-session test, inspect a nontrivial mechanism: the explanation should perform the intermediate calculations or state changes for the learner using existing NASS v10 blocks. A static graph with a dense paragraph of rules is not a pass. Keep English terminology and verified actual rules, and check that older minimal-heading or exhaustive-story preferences do not override the active skill. No memory changes are required.

## NASS v13 visual-first test

Use the matching v13 HTML reader for the new journey, decision and data-layout blocks. Start a fresh session with /study-my-way and request an explanation of a multi-stage process with a real fallback. The final response should show connected handoffs, the actual branching condition and both outcomes, not a list of independent transform tables. No extra prompting to force visuals should be needed. If using an earlier reader explicitly request its compatible formats. Verify the final response and render the resulting Markdown; successful repository update does not prove the host used the skill.

## v16 reader test

With the matching v16 reader, request an ordered explanation and a real shared-resource relationship. The final Markdown should use a numbered list for the learning sequence, checkboxes only for actionable verification, and a valid topology only when it improves understanding. Existing visual schemas remain supported. A Git update alone does not establish actual Copilot behavior.
