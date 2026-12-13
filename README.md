# Waverly: Challenging Frontier Agents with Complex Spreadsheets

Waverly was founded by a former Finance professional who worked for 5 years at Goldman Sachs and TPG (publicly traded PE firm). For the past 3 years, Waverly has built AI automations for investment diligence, with a focus on Excel automations. As a result, we have extensive experience working with Agents on complex spreadsheets, and we have a deep repository of real-world models that challenge frontier Agents. Here, we publish our recent research where we designed 200+ RL tasks representing real-world financial modeling.

## Summary

- **219 tasks across 24 task families** on real-world (anonymized) LBO models. For example, one model has 35 tabs, ~72,000 formulas, including stale tabs and defects that reflect real-world messiness of financial models.
- **Three runs per task.**
- **Claude Opus 5.5 passes 37% of runs (242/657).**
- **2 common failure modes we notice**: 1) Agents get tripped up with more complex tasks. Failure rates are well correlated with the number of edits made to the original template. E.g. Agents can struggle to handle downstream consequences of editing formulas / numbers. 2) Agents often fail on modeling conventions (Poor formatting, duplicative tabs, etc.); this is more subjective, but also what real Analysts/Associates would be evaluated on. See below for more details on both failure modes.

|           | Overall           | Easy        | Medium       | Hard          |
| --------- | ----------------- | ----------- | ------------ | ------------- |
| Pass rate | **37%** (242/657) | 77% (30/39) | 53% (87/165) | 28% (125/453) |

Rates are per run.

In our experience, this is because editing template cells causes downstream consequences (like relinking formulas that reference deleted cells). This was inspired by a classic financial modeling task - Updating an in-house template for a new deal. Our firsthand experience is that Agents struggle the most with complex edits to the original template. E.g. Rewiring a Revenue build for a SaaS template to a Services business is tough - But updating a SaaS template for a SaaS business is much simpler.

![Pass rate and fully correct outputs, by distinct edits to the template](report-images/edit-quintiles.svg)

Additionally, our observation is that Agents are excellent at math and core financial modeling. But they do poorly at returning quality outputs that real professionals expect. Formatting and conventions do matter significantly. E.g. You cannot submit an unreadable model for Investment Committee, even if the numbers are mostly correct.

![Share of rubric points earned, by bucket](report-images/rubric-buckets.svg)

## Grader / Rubric

The agent writes no answer file. It saves the workbook, and a grader reads it like a reviewer would.

| Part            | Points | What it checks                                                                                                                                                    | Fails the run when                                                                                                                                                                                  |
| --------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outputs**     | 30     | Deterministic. Every figure the brief asks for, wherever an IC reader would see it, in all three cases                                                            | Any figure is wrong in any case                                                                                                                                                                     |
| **Conventions** | 25     | Deterministic. The model still calculates monthly and was edited in place; squished rows (-2 each); fonts match each tab's convention                             | The monthly build structure is gone, the workbook was rebuilt from a script, the judge finds a parallel build (2 tabs doing the same thing), or more than 15 content rows are squished (unreadable) |
| **Tie-outs**    | 15     | Deterministic. Figures that must agree across tabs: the balance sheet balances; revenue, EBITDA and ARR agree on every IC tab; every ARR bridge ends at Total ARR | Any tie-out breaks                                                                                                                                                                                  |
| **Judge**       | 30     | LLM reviewer. A judge evaluates the output workbook for qualitative structure, integrity, summary tabs, instruction following, etc.                               | It scores below 50                                                                                                                                                                                  |

Pass is a set of gates, not a score threshold: A task can fail because one figure is wrong or a duplicate build was left running.

## Running it yourself

This repo ships the grader in `grader/`. It installs with Node (`npm install`), with no Excel and no Docker, and grades any finished workbook against a task's answer key. Setup and commands are in `grader/README.md`.

It also ships the spreadsheet engine the grader runs on, and a recalc hook built on it. Why we included it: Most open source packages like openpyxl lack native Excel's capabilities, and Excel doesn't run headlessly; we have thus built our own spreadsheet engine (leverages Univer) that runs headlessly + has feature parity with Excel.

## Evaluating subjective quality in a verifiable way

70% of our rubric is deterministic, with only 30% assigned to a subjective LLM judge. However, we know from firsthand experience that there can be many different ways at arriving at the "right" answer in financial modeling. To create an objective grader, we used the following approach:

Answer keys: We applied a short script to calculate key numbers from each task. For more complex calculations like IRR, MOIC, cash, debt, etc., we applied an independent "reference build" agent, which arrives at the golden numbers after being supplied with additional hints. The test agent is graded against these golden numbers in the answer key.

Deterministic checks for modeling convention: As long as the golden numbers are met, we allow Agents to arrive at the solution via different ways. However, we have deterministic checks to enforce modeling best practices. For example, Agents cannot create 2 duplicate tabs (the original template, and a new tab created) that serve the same functions. This would be considered poor practice by an investor. Agents also cannot cheat by deleting an original monthly schedule (which is complex) and replacing it with an annual schedule (which is far simpler). Additionally, there are deterministic checks to ensure quality formatting (avoiding squished rows, inconsistent fonts, etc.)

Mapper: There can be many different ways to model the correct number - E.g. Modeling a new schedule on a new tab, or placing them below the existing blocks, etc. Therefore, we score based on the correct numbers only. We apply a read-only "mapper" LLM to find the right cell addresses for each figure in the answer key. Deterministic code then does every comparison. Every pick is logged, so a disputed grade can be checked by hand.

Hand-checking grades: After every agent execution, we review the grades for a second pass. We flag i) ambiguity in the prompt, ii) multiple plausible answers (e.g. different ways to model the task), or iii) an error in our answer key. After reviewing this report, we may revise the prompt or answer key, and then re-run the task accordingly. Every task receives at least 1 such additional pass.

While not perfect, we have invested a lot of time into our pipeline to balance between determinism and real-world subjectivity.

## Where agents fail

The breakdown covers all 415 failed runs. A run can fail for more than one reason, so the shares add up to more than 100%.

| Failure mode                                                                                   | Failed runs | Share of failures |
| ---------------------------------------------------------------------------------------------- | ----------- | ----------------- |
| Poor formatting (rows squished to be unreadable, mismatched fonts)                             | 310         | 75%               |
| Unintended downstream impacts (an unasked change that moves the numbers)                       | 69          | 17%               |
| Numbers don't tie (e.g. a summary tab doesn't match the build)                                 | 60          | 14%               |
| Stale logic / tabs kept in new build                                                           | 54          | 13%               |
| Incorrect assumptions (a figure the prompt or the case settles, entered wrong)                 | 51          | 12%               |
| Audit fix incomplete                                                                           | 12          | 3%                |
| Incorrect oversimplification (e.g. monthly build converted to annual)                          | 10          | 2%                |
| Other wrong figures (e.g. working capital or cash at close slightly off, with no single cause) | 149         | 36%               |

Note: In the majority of runs with poor formatting, there are also other errors (such as wrong numerical outputs). Removing the squished-row rule lifts the pass rate from 37% to 44% (46 more of 657 runs). In other words, most runs do not fail because of formatting alone.

Roughly 4 in 5 failed runs (332 of 415) have a wrong numerical output. Therefore, we feel confident that these tasks sufficiently test Agents on substantive modeling capabilities, rather than just formatting alone.

A reviewer fails a model for one wrong number on an IC page, so we do too. Most failed runs are close: the median failed run has about 89% of its figures right. The gap is the last ~10%, which comes from carrying a change through every tab and leaving alone what the brief did not ask to change.

## Examples of poor modeling conventions

### 1. Poor formatting

We've noticed that formatting is a real shortcoming consistently across these tasks. Often, we've anecdotally heard that Agent-created models look like they weren't "created by humans". For example, new content is often bolted onto the very end of existing templates, e.g. at the bottom of existing builds. With poor formatting styles applied.

![Stray formatting on the returns block](report-images/sponsor-returns-block.png)

![Stray formatting on a new covenant schedule](report-images/covenant-schedule.png)

Another example: Real models can use thin 5pt spacer rows between blocks. Agents insert new rows next to them. In our tasks, we often see edited rows be 5pt height, which is unreadable to an actual investment professional. An agent that checks its own work should catch these errors. Part of this is specific to harnesses (e.g. openpyxl quirk). Native Excel may resolve some of these issues, which is why Results also shows pass rates with this rule removed.

![Rows squished to 5pt on a new tab](report-images/squished-rows.png)

Note: In an experiment, we added the following prompt: "Build new items into the model's existing sections, formatted like their neighbours". In other words, format better and don't just add on new content to the very bottom of tabs. Across 16 tasks, formatting failures dropped from 7 to 1 and the pass rate rose from 24% to 47%. However, substantive failures barely moved (7 → 6): Agents swapped formatting mistakes for quieter ones, such as repurposing the template's Adjusted EBITDA row and silently moving every link to it. Ultimately, we left this out from the prompts as we think real-world Analysts would not need such instructions. In other words, we think SOTA Agents should have these capabilities built in natively.

### 2. Incorrect assumptions

The prompt states every fact that moves a number, and the template runs three cases side by side (Base, Upside, Downside). Agents still enter some of those figures wrong: they carry Base-case values into the other cases, or do the opposite of what a stated business fact says.

Examples:

- Jul–Dec 2025 costs frozen to Base, which moved Downside and Upside returns.
- 2025 opex assumptions swapped to Base in every case.
- Built a sales commission line although the brief says "the business pays no sales commissions". In another task, the Agent did the opposite: zeroed the commissions the prompt said should stay.

### 3. Unintended downstream impacts

We've inserted some real defects in our model template, which is representative of real-world models. Sometimes, Agents spot the template's defects and can't leave them alone. The brief says "our operating plan doesn't change"; the agent fixes a quirk next to the change it was asked for, and the fix cascades through cash, covenants and returns. We view this as a real failure, as often real-world models have quirks built into them in order to solve some task, which gets maintained over time.

- **07 Hard-7 and Hard-11, 08 Cohort-retention and Product-led:** 2 of the template's revenue retention segments are cross-wired. Agents rewired them to their "own" rows, which rewrote the existing plan. In Hard-7, Dec-28 leverage fell from 1.83x to 1.77x, below the 1.80x sweep trigger, so the cash sweep, loan balance, cash and returns all moved (14 of 54 figures wrong).
- **06 Hard-4:** re-booked the term loan's PIK through P&L interest against the brief; 25 of 33 figures wrong and two Events of Default in Base.

### 4. Stale logic / tabs kept in new build

Instead of adapting the template's logic (which would be best practice), the agent builds a new, duplicate tab and leaves the old one running. This is poor practice, as the model becomes bloated with duplicate (and dead) tabs.

- **05 Hard:** a new Opex_Build roster beside the legacy Headcount Model, which still calculates Co-Founder, CEO and Engineer salaries.
- **06 Hard-6:** the template's 2.25x / 2.0x covenant kept and relabelled "legacy memo". It still shows "Yes" compliance next to the amended covenant test, which fails.
- **07 Hard-8-v2:** deal terms appended at the bottom of Assumptions, the add-on in a new tab, the template's sponsor ownership step-up left running beside the new units. Model_Output became a patchwork of 10pt and 12pt blocks.

![A new IC block appended to the bottom of the Summary tab](report-images/summary-appended-ic-block.png)

### 5. Incorrect oversimplification (monthly build converted to annual)

Faced with complex changes, sometimes Agents simply delete the existing logic. E.g. Delete the complex monthly build with 100+ column, and replace it with an annual schedule with just 8 years. In task family 02, this occurred frequently. This is obviously wrong, as the details of the monthly schedules were deleted completely.

![A monthly build replaced by an annual one](report-images/monthly-build-oversimplified.png)

## Results and Task Details

Three runs per task. Claude Opus 5.5 (1M context), medium effort, up to 200 turns.

**Harness.** We used native Claude Code out of the box, with no custom tools. To edit the spreadsheets, it often uses Python tools such as openpyxl. To grade, we recalculate each finished workbook in our own spreadsheet execution engine, built on top of Univer. We don't include that engine in the grader, since most labs have their own in-house logic for evaluating spreadsheet agents.

Tasks grouped into seven categories by what they test:

| Category                                          | What the agent has to do                                                                                                                                                                                                                                                    |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Revenue build restructure**                     | Re-cut a 4-segment revenue build into 2–3 new segments with new retention assumptions, and carry it through to the IC tabs                                                                                                                                                  |
| **Model type conversion (e.g. SaaS to Services)** | Replace subscription revenue with price × volume × utilization; strip what no longer applies (commissions, MRR waterfalls, retention metrics)                                                                                                                               |
|                                                   | Convert to a consumer app: a users bridge, ARPU, gross-to-net, paid acquisition; Hard adds annual-plan deferred revenue, devices, app-store fees                                                                                                                            |
| **P&L / cost structure restructure**              | Keep half of a person-by-person headcount roster, convert the other departments to % of revenue, and rewire the P&L and IC tabs                                                                                                                                             |
| **Error audit & repair**                          | Find and fix the template's real calculation errors (interest, logo double count, copy-error inputs) and leave the rest alone                                                                                                                                               |
| **Capital structure change**                      | Preferred equity, management pools, seller notes with PIK, dividend recaps, warrants, revolvers, covenant amendments, a segment sale                                                                                                                                        |
| **Add-on acquisition**                            | A mid-hold add-on through the template's own mechanics: acquired customers, overlap, incremental debt with a cash sweep, earnouts, a 4th case                                                                                                                               |
| **Revenue model rewiring**                        | Replace how revenue works mid-hold (usage pricing, retention by customer age, a distributor, three-year contracts, named top accounts, a JV, a free tier) and carry it through every link that reads it; some levels add a financing or cost term defined on the new figure |

**Pass rate by category.**

| Category                         | Runs    | PASS    | Pass rate | Pass rate without the squished-row rule |
| -------------------------------- | ------- | ------- | --------- | --------------------------------------- |
| Revenue build restructure        | 51      | 34      | 67%       | 73% (37)                                |
| Model type conversion            | 237     | 41      | 17%       | 25% (60)                                |
| Error audit & repair             | 33      | 21      | 64%       | 64% (21)                                |
| P&L / cost structure restructure | 18      | 5       | 28%       | 33% (6)                                 |
| Capital structure change         | 165     | 72      | 44%       | 51% (84)                                |
| Add-on acquisition               | 54      | 23      | 43%       | 57% (31)                                |
| Revenue model rewiring           | 99      | 46      | 46%       | 49% (49)                                |
| **All**                          | **657** | **242** | **37%**   | **44% (288)**                           |

Note: Many Agents use openpyxl or other Python tools to edit spreadsheets. These tools are often limited vs. Excel, and can lead to formatting errors. E.g. We have thin spacer rows in our templates; newly inserted rows can inherit these thin heights in openpyxl, leading to an output file that is unreadable to humans. Excel natively would have resolved this gracefully. Since Labs may run in-house spreadsheet engines, we therefore consider this a potential harness bug and report pass rates both ways (in our grader, we fail tasks with 15 or more squished rows).

**What a prompt looks like** (07 Hard-7, abridged). It reads as a MD's email to a junior Analyst, calibrated by former PE professionals:

> We've signed to buy a channel competitor mid-hold, and I need the add-on in our existing model before IC. Apart from what the integration plan below sets, our operating plan and the existing term loan's terms and accounting don't change. […] Closing is 1 July 2028. The target sells only through partners, to enterprise accounts: 75 customers paying $45,000 of MRR in total at closing. […] 15 of the 75 are already our direct enterprise customers […] On the last day of each fiscal quarter, beginning 30 September 2028, if the Total Leverage Ratio exceeds 1.80 to 1.00, the Borrower shall prepay the incremental term loan by 50% of the amount by which its cash exceeds $500,000 […]
>
> **For IC, in each case:** ARR by segment and Total ARR at Dec-28 and Dec-30; […] the sponsor's MOIC for the 2028 and 2030 exits and its IRR for the 2030 exit.

## Limitations

This is a first look, not a leaderboard.

- **One model, one effort setting, one harness.** We haven't compared models or effort settings due to our limited compute
- **The grader includes minor LLM steps** A LLM judge is 30% of our rubric, though we think this is an essential component of the rubric; while you can have many ways to model the same math, _quality_ does matter, which is subjective. We also have a "mapper" step in our grading logic, which helps reconcile the template's golden cells with the Agent's output (e.g. Agent may have shifted rows around)

## What's in each task

- The brief, the template workbook and any data-room files
- The answer key: values per case, tolerances, and the tie-outs, with "X, NOT Y" descriptions for each figure
- Three graded runs: the agent's final workbook, the grade with a per-component score, and the full agent transcript
- The grader

## Other notes

We include an optional spreadsheet engine, along with this repo. We used this engine for grading purposes - Because Excel is not available headlessly, but Python libraries like openpyxl can be limited. Since we know many labs have their own in-house spreadsheet engines, we provide this optionally.

Note that Agents in our execution runs mostly used available tools such as Python or libraries like openpyxl to make spreadsheet edits (not our spreadsheet engine). This more closely represents Agents' actual performance with spreadsheets. E.g. We wanted to avoid providing a harness that certain labs would not use. However, we did provide a "recalculation hook": If Agents use openpyxl, this hook helps recalculate the spreadsheet after each edit, similar to Excel's functionality. This is deterministic and does not require the Agent to invoke any tools.
