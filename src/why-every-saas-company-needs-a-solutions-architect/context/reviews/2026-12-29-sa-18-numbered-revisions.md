# SA-18 — Reviewed numbered revisions — 2026-12-29

## Basis and scope

Source: [5f0dd1b5453493d6c1732653d69c20d3cc74676f](https://github.com/stas-sultanov/media/commit/5f0dd1b5453493d6c1732653d69c20d3cc74676f), the version after the author-requested rollback of the previous SA-18 pass.

This implements the later 14-item review plan accepted by the author with one condition:

> давай только без уточнений что такое Deman и Capability

The complete “Why is making optimal decisions hard?” section, including the existing Demand/Capability definitions and equations, is identical to the source. No new definitions or expanded explanations of these terms were added. The conclusion is also identical to the source.

The previous SA-18 commit remains reverted in Git history. This is a new revision based on the reviewed numbered list, not a reversal of that rollback.

See the [discussion record](../conversations/2026-12-29-sa-18-numbered-revisions.md), [decisions](../decisions.md) and [current article](../../article.md).

## Numbered plan and coverage

| Review item | Proposal discussed with the author | Implementation changes |
| --- | --- | --- |
| 1 | Убрать повтор во вступлении. | 1 |
| 2 | Точнее обозначить причину проблем. | 2, 3 |
| 3 | Уточнить смысл “optimal decisions”. | 5 |
| 4 | Исправить объяснение отсутствия владельца баланса. | 6 |
| 5 | Чётче разделить два раздела о работе SA. | 9, 10 |
| 6 | Исправить предложение про “real, tangible value”. | 10 |
| 7 | Уточнить одного владельца при нескольких SA. | 14, 16 |
| 8 | Уточнить фразу про комитет. | 15 |
| 9 | Подчистить раздел о квалификации. | 17, 19 |
| 10 | Разграничить внешнего SA и vendor-архитектора. | 20 |
| 11 | Переименовать “Why isn’t there an alternative?”. | 21 |
| 12 | Согласовать аргумент про CTO с оговоркой о должности. | 22 |
| 13 | Разгрузить подраздел про внутреннее развитие. | 25, 26 |
| 14 | Отдельно исправить английский и опечатки. | 3, 4, 5, 7, 8, 11, 12, 13, 17, 18, 23, 24 |

Item 3 clarifies what makes a decision optimal for the business. It adds no explanation of Demand or Capability. The author’s minimum-year recommendation, experience requirements, one-mind vision statement, formal-title quote and vendor-incentive distinction are retained. The changes keep the author’s direct wording and production metaphors.

## Validation

- All changes are documented below and reverse exactly to the source article.
- All 14 reviewed items have corresponding changes.
- The model section and conclusion are identical to the source; no additional Demand/Capability references were introduced.
- Core author positions and the specific software/platform experience wording are checked for preservation.
- Section order is unchanged; the workaround section is the only renamed heading.
- Article CRLF line endings are retained.
- Relative file targets in changed context files are checked against the repository tree and new paths.
- The final commit diff is reviewed and files are read back from main after saving.
- Whitespace word count: 1938 → 1918.

## Exact changes

### Change 1 — Introduction

**Reviewed item(s):** 1.

**Why:** Remove the business-dependency sentence already covered by the scope paragraph and move directly to the consequences.

**Before:**

> A SaaS company’s business model depends entirely on the IT solution it builds and operates. If the solution is well-made, it supports the business and enables growth. If it’s made poorly, the business starts to struggle.

**After:**

> If the solution is well built, it supports the business and enables growth. If it’s built poorly, the business starts to struggle.

### Change 2 — Introduction

**Reviewed item(s):** 2.

**Why:** Distinguish incident triggers from recurring weaknesses and their business consequences.

**Before:**

> This isn’t bad luck. It’s a structural issue that won’t fix itself.

**After:**

> Bad luck can trigger an incident. It does not explain why the same weaknesses keep hurting the business. That is a structural issue, and it won’t fix itself.

### Change 3 — What causes the problem?

**Reviewed item(s):** 2, 14.

**Why:** Scope the causal argument to the recurring weaknesses identified above and fix the lifecycle phrasing.

**Before:**

> The root cause is a stream of suboptimal, often simply bad, decisions made through the lifecycle of the IT solution.

**After:**

> These recurring weaknesses come from a stream of suboptimal, often simply bad, decisions made throughout the IT solution’s lifecycle.

### Change 4 — What causes the problem?

**Reviewed item(s):** 14.

**Why:** Use natural cause-and-subject wording.

**Before:**

> Under business pressure or through lack of experience,

**After:**

> Under business pressure or because they lack experience,

### Change 5 — What causes the problem?

**Reviewed item(s):** 3, 14.

**Why:** Make the criterion for optimality explicit without adding definitions of Demand or Capability; correct quotation punctuation.

**Before:**

> From the outside, the fix seems obvious: “Just start making optimal decisions”.
> In reality, it isn’t that simple.

**After:**

> From the outside, the fix seems obvious: “Just start making optimal decisions.”
> In reality, it isn’t that simple. An optimal decision serves the business as a whole while respecting the solution’s constraints.

### Change 6 — Why does no one own the balance?

**Reviewed item(s):** 4.

**Why:** Explain the gap through divided responsibility rather than the absence of framework labels, and connect the explanation directly to the group-priority list.

**Before:**

> Even though every decision must balance Demand and Capability, inside most SaaS companies there is no shared understanding of the four forces that define that balance — Business, Domain, Software, and Infrastructure. Because these forces aren’t explicitly named or understood, the need to balance them is invisible. As a result, nobody is assigned to own it.
>
> Instead, each group defends its own priority:

**After:**

> In most SaaS companies, responsibility is divided between functions and teams. Each has its own goals, but no one is explicitly assigned to own the trade-offs across the whole solution.
>
> Each group defends its own priority:

### Change 7 — What does a Solutions Architect actually do?

**Reviewed item(s):** 14.

**Why:** Add the missing determiner and make the roadmap reference concrete.

**Before:**

> without destroying future roadmap or operational stability.

**After:**

> without destroying the product roadmap or operational stability.

### Change 8 — What does a Solutions Architect actually do?

**Reviewed item(s):** 14.

**Why:** Correct punctuation while keeping the author's production metaphor.

**Before:**

> “Yes, this is possible — here is how it must be done so it won’t explode six months from now”.

**After:**

> “Yes, this is possible — here is how it must be done so it won’t explode six months from now.”

### Change 9 — What does a Solutions Architect actually do?

**Reviewed item(s):** 5.

**Why:** End the responsibility section with direct business effects rather than repeated sentence openings and abstract nominalizations.

**Before:**

> The SA keeps Demand and Capability in balance.
>
> The SA provides margin protection, reputational protection, and delivery‑risk control.

**After:**

> The SA keeps Demand and Capability in balance. That protects margin and reputation and reduces delivery risk.

### Change 10 — How does the SA do this in practice?

**Reviewed item(s):** 5, 6.

**Why:** Let the process section follow a change through its lifecycle, rather than repeat the previous responsibility definition. Changes fit and run in the solution; value is their outcome.

**Before:**

> To keep a SaaS product running, a solution architect must continually translate business intent into real, tangible value that integrates with what already exists and reliably operates in production—without unexpected costs, disruptions, or deviations from the roadmap.

**After:**

> The SA follows each proposed change from the initial request through implementation and operation. The change must deliver tangible business value, fit the existing solution, and run reliably within the agreed cost, availability, and delivery constraints.

### Change 11 — How does the SA do this in practice?

**Reviewed item(s):** 14.

**Why:** Restore the intended term compliance obligations.

**Before:**

> map real workflows, compliance, obligations, and rules that cannot be broken.

**After:**

> map real workflows, compliance obligations, and rules that cannot be broken.

### Change 12 — How does the SA do this in practice?

**Reviewed item(s):** 14.

**Why:** Fix the coordination of confirm and make.

**Before:**

> confirm that it can be built with the current stack, safely, on time, and make visible the debt or risk created.

**After:**

> confirm it can be built safely and on time with the current stack, and make any resulting debt or risk explicit.

### Change 13 — How does the SA do this in practice?

**Reviewed item(s):** 14.

**Why:** Correct the typo and remove the repeated cost reference.

**Before:**

> - **Validate it against Infrastructure realtiy**: ensure that it can run at scale, securely, cost‑effectively, and with the uptime and cost profile the company is willing to own.

**After:**

> - **Validate it against Infrastructure reality**: ensure it can run at scale, securely and cost-effectively, with the uptime the business requires.

### Change 14 — How does the SA do this in practice?

**Reviewed item(s):** 7.

**Why:** Resolve the ambiguous pronoun following the solution-vision sentence.

**Before:**

> When it is fragmented, every group protects its own priority, and nobody owns the balance.

**After:**

> When ownership is fragmented, every group protects its own priority, and nobody owns the balance.

### Change 15 — How does the SA do this in practice?

**Reviewed item(s):** 8.

**Why:** Remove the unclear they reference and distinguish assembling contributors from creating shared context and accountability.

**Before:**

> A committee of partial views does not create one complete mind; they lack shared context and unified accountability.

**After:**

> A committee of partial views does not create one complete mind. Bringing people together does not automatically create shared context or unified accountability.

### Change 16 — How does the SA do this in practice?

**Reviewed item(s):** 7.

**Why:** Distinguish multiple contributors from the accountable owner and remove the duplicate ownership requirement.

**Before:**

> Large products may have more than one Solutions Architect, but accountability for the end-to-end solution must be clearly owned.
>
> Only when a single role owns this process end to end does the balance hold and the product remain viable.

**After:**

> Large products may have more than one Solutions Architect, but one person must still own the end-to-end solution.

### Change 17 — Who can play this role?

**Reviewed item(s):** 9, 14.

**Why:** Use idiomatic English and state what the architect recognizes.

**Before:**

> This is a person who has already lived the consequences of bad decisions across multiple environments and can recognize them before they repeat.

**After:**

> This is a person who has already lived through the consequences of bad decisions across multiple environments and can recognize the patterns before they repeat.

### Change 18 — Who can play this role?

**Reviewed item(s):** 14.

**Why:** Complete the familiar-with phrase without weakening the author's contrast.

**Before:**

> Not “familiar with”, but battle-tested.

**After:**

> Not just familiar with the stack, but battle-tested.

### Change 19 — Who can play this role?

**Reviewed item(s):** 9.

**Why:** Make the period apply to developing competence and remove the second rare-profile statement. Keep the experience thresholds.

**Before:**

> This is not a role that can be filled by “a smart engineer with potential in six months”.
>
> This profile is rare.

**After:**

> This is not a role you fill by taking “a smart engineer with potential” and giving them six months.

### Change 20 — How can a company get a Solutions Architect?

**Reviewed item(s):** 10.

**Why:** Distinguish external sourcing from vendor representation through the architect's mandate and ability to challenge suppliers.

**Before:**

> The company must bring in someone who has already seen these failure patterns in multiple environments, already paid the price for getting them wrong, and is motivated to protect the business.

**After:**

> The company must bring in someone who has already seen these failure patterns in multiple environments, already paid the price for getting them wrong, and is motivated to protect the business.
>
> That person needs a mandate to act in the SaaS company’s interests and challenge suppliers when their proposals are wrong for the solution.

### Change 21 — Workarounds

**Reviewed item(s):** 11.

**Why:** Make the section concern attempts to substitute for the capability, consistently with the formal-title quote and legitimate hiring options.

**Before:**

> ## Why isn’t there an alternative?
>
> When companies understand what the Solutions Architect actually does, they assume that they can easily cover the capability with a workaround.
>
> What happens in practice is always some variation of the same assumption which is failure by nature:

**After:**

> ## Why do the usual workarounds fail?
>
> When companies recognize the need for this capability, they often assume they can cover it with a workaround.
>
> In practice, the same mistake keeps coming back: assigning the work does not create the competence, time, or accountability needed to do it.

### Change 22 — Give it to the CTO

**Reviewed item(s):** 12.

**Why:** State the qualified, empowered CTO case explicitly and explain the real capacity problem without making the title itself decisive.

**Before:**

> The CTO role is crucial, but it’s an executive function: organization design, budget, hiring, vendor strategy, certifications, board work, and customer engagement. The expertise required for CTO is fundamentally different from that of an SA.
>
> Even if a CTO personally meets the SA bar, they almost never have the time or focus to do deep SA work week in, week out.
> Using a CTO as a substitute for an SA usually means neither job is done properly.

**After:**

> The CTO role is crucial, but it’s an executive function: organization design, budget, hiring, vendor strategy, certifications, board work, and customer engagement. That is a different job from maintaining the solution’s end-to-end vision.
>
> A CTO who meets the SA bar can perform the role, provided they have the time, authority, and focus it requires. Adding it to an already full executive workload usually means neither job is done properly.

### Change 23 — Cover with multiple people

**Reviewed item(s):** 14.

**Why:** Correct quoted-sentence punctuation.

**Before:**

> Assumption: “Senior people together can cover it”.

**After:**

> Assumption: “Senior people together can cover it.”

### Change 24 — Cover with multiple people

**Reviewed item(s):** 14.

**Why:** Use ordinary capitalization for functions rather than the framework's named forces.

**Before:**

> Companies put Engineers, Operations, Product Management, and Compliance in one room, aim for consensus, and expect the group to collectively “own” decisions.

**After:**

> Companies put engineers, operations, product management, and compliance in one room, aim for consensus, and expect the group to collectively “own” decisions.

### Change 25 — Level up an internal employee

**Reviewed item(s):** 13.

**Why:** Name the recipient of mentoring.

**Before:**

> Without an experienced SA to mentor, a SaaS company rarely develops one.

**After:**

> Without an experienced SA to mentor the candidate, a SaaS company rarely develops one.

### Change 26 — Level up an internal employee

**Reviewed item(s):** 13.

**Why:** Remove the repeated rarely-success claim and make the list of experience and consequences easier to read.

**Before:**

> This rarely succeeds. Correct judgment in this role comes from years of exposure to different pressures and failures across different customers and business models, domains with different regulatory traps, technology stacks and scaling problems, production outages and cost crises.

**After:**

> Correct judgment in this role comes from years of working across different customers, business models, domains, and technology stacks — and dealing with regulatory traps, scaling problems, production outages, and cost crises.

