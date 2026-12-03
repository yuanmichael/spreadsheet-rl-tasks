# Waverly: Spreadsheet RL Tasks

Waverly was founded by a former Finance professional who worked for 5 years at Goldman Sachs and TPG (publicly traded PE firm). For the past 3 years, Waverly has built AI automations for investment diligence, with a focus on Excel automations. As a result, Waverly has extensive experience working with Agents on complex spreadsheets, and has a deep repository of real-world models that challenge frontier models.

## Summary

- **187 graded tasks across 14 task families** on real-world (anonymized) LBO models. For example, one model has 35 tabs, ~72,000 formulas, including stale tabs and defects that reflect real-world messiness of financial models.
- **Claude Opus 5.5 passes 30% (56/187).** By difficulty: 85% on Easy, 44% on Medium, 18% on Hard.
- **Agents are excellent at math.** Agents get most math and financial logic correct. They fail on modeling conventions - which is more subjective, but also what real Analysts/Associates would be evaluated on: Poor formatting, unintended downstream impacts from edits, duplicative tabs, numbers not fully tying out, etc.

|           | Overall          | Easy        | Medium      | Hard         |
| --------- | ---------------- | ----------- | ----------- | ------------ |
| Pass rate | **30%** (56/187) | 85% (11/13) | 44% (23/52) | 18% (22/122) |

![Share of rubric points earned, by bucket](report-images/rubric-buckets.svg)

In our opinion, this reflects the frontier of financial modeling today. In our experience, Agents are excellent at math and core financial modeling. But they do poorly at returning quality outputs that real professionals expect. Formatting and conventions do matter significantly. E.g. You cannot submit an unreadable model for Investment Committee, even if the numbers are mostly correct.

Interestingly, we also found that Agent performance was strongly correlated with how many edits were required to the original template. In our experience, this is because editing template cells causes downstream consequences (like relinking formulas that reference deleted cells). This was inspired by a classic financial modeling task - Updating an in-house template for a new deal. Our firsthand experience is that Agents struggle the most with complex edits to the original template. E.g. Rewiring a Revenue build for a SaaS template to a Services business is tough - But updating a SaaS template for a SaaS business is much simpler.

![Pass rate and fully correct outputs, by distinct edits to the template](report-images/edit-quintiles.svg)

## Tasks

Fourteen task families grouped into seven categories by what they test.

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

**What a brief looks like** (07 Hard-7, abridged). It reads as a MD's email to a junior Analyst, calibrated by former PE professionals:

> We've signed to buy a channel competitor mid-hold, and I need the add-on in our existing model before IC. Apart from what the integration plan below sets, our operating plan and the existing term loan's terms and accounting don't change. […] Closing is 1 July 2028. The target sells only through partners, to enterprise accounts: 75 customers paying $45,000 of MRR in total at closing. […] 15 of the 75 are already our direct enterprise customers […] On the last day of each fiscal quarter, beginning 30 September 2028, if the Total Leverage Ratio exceeds 1.80 to 1.00, the Borrower shall prepay the incremental term loan by 50% of the amount by which its cash exceeds $500,000 […]
>
> **For IC, in each case:** ARR by segment and Total ARR at Dec-28 and Dec-30; […] the sponsor's MOIC for the 2028 and 2030 exits and its IRR for the 2030 exit.

## Results

One run per level. Claude Opus 5.5 (1M context), medium effort, up to 200 turns.

**Harness.** We used native Claude Code out of the box, with no custom tools. To edit the spreadsheets, it often uses Python tools such as openpyxl. To grade, we recalculate each finished workbook in our own spreadsheet execution engine, built on top of Univer. We don't include that engine in the grader, since most labs have their own in-house logic for evaluating spreadsheet agents.

**By category.** The last column removes the squished-row rule.

| Category                         | Runs    | PASS   | Pass rate | Pass rate without the squished-row rule |
| -------------------------------- | ------- | ------ | --------- | --------------------------------------- |
| Revenue build restructure        | 14      | 8      | 57%       | 57% (8)                                 |
| Model type conversion            | 71      | 8      | 11%       | 11% (8)                                 |
| Error audit & repair             | 11      | 8      | 73%       | 73% (8)                                 |
| P&L / cost structure restructure | 6       | 2      | 33%       | 33% (2)                                 |
| Capital structure change         | 48      | 21     | 44%       | 46% (22)                                |
| Add-on acquisition               | 18      | 5      | 28%       | 28% (5)                                 |
| Revenue model rewiring           | 19      | 4      | 21%       | 21% (4)                                 |
| **All**                          | **187** | **56** | **30%**   | **30% (57)**                            |

**About the squished-row column.** Both models put thin 5pt spacer rows between blocks. When an agent inserts or deletes rows with openpyxl, the contents shift but each row position keeps its old height, so real content can land on a 5pt row. Excel would move the height with the row, and a lab running its own spreadsheet engine may never see this. We keep the rule in the grader (a run fails above 15 squished rows) and show the result without it. The column counts a run as passing when everything else passes; it keeps the reviewer's recorded score, which also marked those rows down, so it is a floor.

- **Fails most where the business model changes.** The conversions pass 8 of 71 across both templates. A major factor is the Agent must rewire every downstream formula, if you remove say the revenue build. This is consistent with our observation when using Agents for complex real-world financial modeling.
- **Where the change is well-specified, the numbers are right but the Agent can fail on modeling convention.** Capital structure and add-on acquisitions get 88–94% of figures right, but pass only 28–44%. Most of those failures are poor modeling practices and formatting, not math.

## Grader / Rubric

The agent writes no answer file. It saves the workbook, and a grader reads it like a reviewer would.

| Part            | Points | What it checks                                                                                                                                                    | Fails the run when                                                                                                                                                                                  |
| --------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outputs**     | 30     | Deterministic. Every figure the brief asks for, wherever an IC reader would see it, in all three cases                                                            | Any figure is wrong in any case                                                                                                                                                                     |
| **Conventions** | 25     | Deterministic. The model still calculates monthly and was edited in place; squished rows (-2 each); fonts match each tab's convention                             | The monthly build structure is gone, the workbook was rebuilt from a script, the judge finds a parallel build (2 tabs doing the same thing), or more than 15 content rows are squished (unreadable) |
| **Tie-outs**    | 15     | Deterministic. Figures that must agree across tabs: the balance sheet balances; revenue, EBITDA and ARR agree on every IC tab; every ARR bridge ends at Total ARR | Any tie-out breaks                                                                                                                                                                                  |
| **Judge**       | 30     | LLM reviewer. A judge evaluates the output workbook for qualitative structure, integrity, summary tabs, instruction following, etc.                               | It scores below 50                                                                                                                                                                                  |

Two more gates fail the run: a new error cell (`#REF!`, `#DIV/0!`) the template didn't already have, and (only on certain tasks testing removal skills) leftover rows the prompt asked to remove.

## Evaluating subjective quality in a verifiable way

70% of our rubric is deterministic, with only 30% assigned to a subjective LLM judge. However, we know from firsthand experience that there can be many different ways at arriving at the "right" answer in financial modeling. To create an objective grader, we used the following approach:

Answer keys: We applied a short script to calculate key numbers from each task. For more complex calculations like IRR, MOIC, cash, debt, etc., we applied an independent "reference build" agent, which arrives at the golden numbers after being supplied with additional hints. The test agent is graded against these golden numbers in the answer key.

Deterministic checks for modeling convention: As long as the golden numbers are met, we allow Agents to arrive at the solution via different ways. However, we have deterministic checks to enforce modeling best practices. For example, Agents cannot create 2 duplicate tabs (the original template, and a new tab created) that serve the same functions. This would be considered poor practice by an investor. Agents also cannot cheat by deleting an original monthly schedule (which is complex) and replacing it with an annual schedule (which is far simpler). Additionally, there are deterministic checks to ensure quality formatting (avoiding squished rows, inconsistent fonts, etc.)

Mapper: There can be many different ways to model the correct number - E.g. Modeling a new schedule on a new tab, or placing them below the existing blocks, etc. Therefore, we score based on the correct numbers only. We apply a read-only "mapper" LLM to find the right cell addresses for each figure in the answer key. Deterministic code then does every comparison. Every pick is logged, so a disputed grade can be checked by hand.

Hand-checking grades: After every agent execution, we review the grades for a second pass. We flag i) ambiguity in the prompt, ii) multiple plausible answers (e.g. different ways to model the task), or iii) an error in our answer key. After reviewing this report, we may revise the prompt or answer key, and then re-run the task accordingly. Every task receives at least 1 such additional pass.

While not perfect, we have invested a lot of time into our pipeline to balance between determinism and real-world subjectivity.

## Where agents fail

The breakdown covers 140 failed runs: 62 from the first 82 Orion runs and all 78 failed Kestrel runs. A run can fail for more than one reason, so the shares add up to more than 100%.

| Failure mode                                                                  | Failed runs | Share of failures |
| ----------------------------------------------------------------------------- | ----------- | ----------------- |
| Poor formatting (content rows squished to 5pt or hidden, mismatched fonts)    | 81          | 58%               |
| Incorrect assumptions (a figure the brief or the case settles, entered wrong) | 24          | 17%               |
| Unintended downstream impacts                                                 | 24          | 17%               |
| Stale logic / tabs kept in new build                                          | 12          | 9%                |
| Numbers don't tie (e.g. a summary tab doesn't match the build)                | 24          | 17%               |
| Incorrect oversimplification (e.g. monthly build converted to annual)         | 10          | 7%                |
| Audit fix incomplete                                                          | 3           | 2%                |
| Other (a template error surfaced on an IC tab, small numeric drift)           | 12          | 9%                |

### 1. Poor formatting

We've noticed that formatting is a real shortcoming consistently across these tasks. Often, we've anecdotally heard that Agent-created models look like they weren't "created by humans". For example, new content is often bolted onto the very end of existing templates, e.g. at the bottom of existing builds. With poor formatting styles applied.

![Stray formatting on the returns block](report-images/sponsor-returns-block.png)

![Stray formatting on a new covenant schedule](report-images/covenant-schedule.png)

Another example: Real models can use thin 5pt spacer rows between blocks. Agents insert new rows next to them. In our tasks, we often see edited rows be 5pt height, which is unreadable to an actual investment professional. An agent that checks its own work should catch these errors. Part of this is specific to our harness: openpyxl moves cell contents without their row heights, where Excel moves both, which is why Results also shows pass rates with this rule removed.

![Rows squished to 5pt on a new tab](report-images/squished-rows.png)

Note: In an experiment, we added the following prompt: "Build new items into the model's existing sections, formatted like their neighbours". In other words, format better and don't just add on new content to the very bottom of tabs. Across 16 tasks, formatting failures dropped from 7 to 1 and the pass rate rose from 24% to 47%. However, substantive failures barely moved (7 → 6): Agents swapped formatting mistakes for quieter ones, such as repurposing the template's Adjusted EBITDA row and silently moving every link to it. Ultimately, we left this out from the prompts as we think real-world Analysts would not need such instructions. In other words, we think SOTA Agents should have these capabilities built in natively.

### 2. Incorrect assumptions

The prompt states every fact that moves a number, and the template runs three cases side by side. Agents still enter some of those figures wrong: they carry Base-case values into the other cases, or do the opposite of what a stated business fact says.

- **02 Medium-3:** Jul–Dec 2025 costs frozen to Base, which moved Downside and Upside returns.
- **04 Hard:** 2025 opex assumptions swapped to Base in every case.
- **02 Medium and Medium-2:** built a sales commission line although the brief says "the business pays no sales commissions". 05 Medium-2 did the opposite: zeroed the commissions the brief said stay.

### 3. Unintended downstream impacts

There are real defects in our model template, which is representative of real-world models. Sometimes, Agents spot the template's defects and can't leave them alone. The brief says "our operating plan doesn't change"; the agent fixes a quirk next to the change it was asked for, and the fix cascades through cash, covenants and returns. We view this as a real failure, as often real-world models have quirks built into them in order to solve some task, which gets maintained over time.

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

## Limitations

This is a first look, not a leaderboard.

- **One run per level, one model, one effort setting, one harness.** We haven't measured run-to-run variance or compared models due to our limited compute
- **The grader includes minor LLM steps** A LLM judge is 30% of our rubric, though we think this is an essential component of the rubric; while you can have many ways to model the same math, _quality_ does matter, which is subjective. We also have a "mapper" step in our grading logic, which helps reconcile the template's golden cells with the Agent's output (e.g. Agent may have shifted rows around)

## What's in each task

- The brief, the template workbook and any data-room files
- The answer key: values per case, tolerances, and the tie-outs, with "X, NOT Y" descriptions for each figure
- An accepted reference build and an independent calculation script that agree on every keyed value
- The grader and a per-component score
- Full agent transcripts and the graded workbook with every changed cell highlighted
