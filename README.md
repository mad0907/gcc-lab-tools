# GCC and AI Leader Toolkit

Prepared by [Dr. Munmun Das](https://www.linkedin.com/in/dr-munmun-das-5aa05316) · [moons2star.in](https://moons2star.in)

Version 1.3, 3 December 2026 (beta: see Testing and Known limits). All figures are invented (synthetic). No real company, client, employer or person is named in any file.

## What is in this folder

| Item | What it is |
|---|---|
| `GCC_AI_Leader_Toolkit.xlsx` | 52 one-sheet tools, a Start here page, a Glossary and a Version and review sheet (55 sheets). |
| `Cases/` | Four practice cases. Each has a participant file and a facilitator file (8 Word files). |
| `Practice_Skill/gcc-leader-practice/` | An optional practice skill that runs the four cases as a practice partner. |
| `Practice_Skill/gcc-leader-practice.skill` | The same skill, zipped for installing. |

## How to use the workbook

1. Open the workbook and go to **Start here**. Find the question you are being asked and click the tool name.
2. Change only the **yellow** cells. Grey cells are calculated. The **green** box is the answer and the next action.
3. If the answer says **Need more evidence**, fill the yellow cells marked with `*` first. The tools will not give a confident answer from blanks.
4. Every tool has the same layout: the question it answers, inputs, workings, answer, a decision and next action, a watch-out, and a footer with source, version and limits.

Tools are grouped by the question they answer: Is this AI worth it (1 to 10), What does this cost and earn (11 to 18), When will it be done (19 to 24), What could go wrong (25 to 30), Who decides and who must back it (31 to 36), Is this company or board sound (37 to 43), People and capability (44 to 49), and Where am I and where next (50 to 52).

## How to use the cases

1. Give participants the participant file only. They read, then fill in Part A (their decision) and keep it.
2. The facilitator reads the update from the facilitator file only after everyone has committed, then asks the recommit question.
3. Share the worked response last. Several choices can be defensible; judge the reasoning and numbers.

Cases: (1) The Quiet Pilot (AI benefits, capacity versus cash); (2) Six Weeks to the Deadline (capacity and estimates); (3) Bigger Mandate, Same Budget (scope, budget, negotiation); (4) Sensitive Data, Tempting Tool (private versus cloud, fixed versus per-unit cost). Each case names the toolkit tools to use.

## How to use the practice skill (optional)

Install `gcc-leader-practice.skill`, then say "run case 1" (or 2, 3, 4). The skill presents the case, asks for your decision first, checks your numbers, reveals the new facts only after you commit, and then debriefs. It will not invent figures or accept real company data.

## Design rules built in

- A tool shows "Need more evidence" instead of a confident answer when required inputs are blank, and "Check your inputs" when a value is negative or not a number.
- Capacity (freed time) is kept separate from cash (money banked) throughout.
- Each tool names the decision it supports and the next action.
- Velocity and estimates use only the same team's history. Attrition is shown at team level only. Risk is shown as components, not one hidden score.
- Tools that depend on law, tax or regulation give questions to ask and say a qualified adviser must confirm. Nothing here is legal, tax or financial advice.

## Review checklist before sharing

Ask three people to review, and record changes in the change log below.

1. **A leader who runs a GCC or AI programme:** Where is this unrealistic? Which sheet would you use at work?
2. **A finance colleague:** Are the cost, payback and break-even definitions acceptable? Which defaults would you change?
3. **Someone responsible for adoption:** Would a manager use this without help? Where does the wording confuse?

## Testing done for v1.3

Workbook (recalculated in LibreOffice; the file is saved with its calculated values):
- 0 error cells with the example data, with every numeric input blank, and with every numeric input zero or negative.
- Error-free is not the same as correct, so these behaviours were also tested:
  - A blank required input, or a partly filled table row, gives "Need more evidence" and never a confident answer.
  - Out-of-range entries (percentages above 100, scores outside their scale, yes/no cells other than 1 or 0) and impossible combinations (shares of a cut not adding to 100, more joiners than offers, more repeat users than last week's users) give "Check your inputs", and the workings and summaries beneath show n/a instead of impossible numbers.
  - Tool 2 now treats the three adoption steps as nested groups. Tool 7 never ranks an idea held by the risk gate. Tool 14 counts the set-up cost at month 0. Tool 16 accepts a first-year loss.
  - Tool 46 counts single points of failure separately from the training or hiring action. Tool 47 counts direct reports per manager, assuming one head with no manager above. Tool 50 needs written evidence for a high score.
  - Tool 40 flags zero or negative EBITDA and equity before any ratio is read. Cash from operations above 150% of EBITDA is shown as a prompt to investigate working capital, not as an input error.
  - Tool 6 says not to test on live data until data and access are approved. Tool 9 asks whether controls are in place for sensitive data, instead of counting the sensitivity itself as a gap.
- Each tool sheet prints on one page, with the answer, sensitivity and next action together.
- No real company or person names appear in any file.

Cases: the arithmetic in all four was rechecked. Case 1 now shows the cash timeline (notice period and hiring-hold start). Case 2 states the week-10 workload and that the 1.24 factor applies to effort. Case 3 labels its rounding and no longer treats the 25% gain as impossible, only as unsubstantiated. Case 4 lists the assumptions behind its numbers.

Practice skill: scripted multi-turn conversations were simulated by independent agents that read only the skill, then graded check by check. Round 1 (five scripts) found six problems: a copied footer line, four debrief questions instead of two, a late decision-sheet handoff, an insistence on the case's tool list, withheld timeline help, and two scripts that stopped before the end. Those were fixed and rerun in round 2 (a regression of the first script, extended versions of two others, and an assisted-mode script); all rerun checks passed. One new cosmetic flaw (an awkward self-correction mid-reply) and one minor assisted-mode debrief issue are recorded; the first has a new rule that is awaiting retest.

Cases: reasons are now asked for as "supported by evidence, with numbers where they apply", and Case 1's first-year cash is calculated at full precision (-₹0.075 lakh, about -₹7,500; first positive month is month 13).

Not done: these were simulated conversations, not live sessions in the product; there has been no review by a GCC leader, a finance reviewer or an adoption owner. Treat this release as a labelled beta. Share it directly with three to five leaders first and ask each to finish one case and use one tool without your help; fix where they get stuck, then rerun the skill tests, before any public launch. Installation of the `.skill` package has not been tested.

## Known limits

- Examples are illustrative, not benchmarks. Replace them with your own figures.
- Break-even uses a simple 36-month linear ramp and counts the set-up cost at month 0; payback and NPV use a flat discount rate you enter. Thresholds and wording in the tools are judgement-based illustrations, not benchmarks.
- The governance and independence tools are question lists, not tests of compliance.

## Change log

- v1.3, 3 Dec 2026: no formula changes. Case 1 timeline arithmetic at full precision; reasons may be qualitative; the practice skill accepts other tools, has an assisted mode, shows worked calculations after a reasonable attempt, and was retested (see Testing).
- v1.2, 3 Dec 2026: second review round (invalid inputs blank the workings, Tool 2 nested steps, Tool 50 written evidence, Tool 46 single points of failure, Tool 47 reporting lines, Tool 40 losses and negative equity, cash rule as a prompt, Tool 6 data approval, Tool 9 sensitivity as context, one-page print layout; Case 1 timeline, Case 2 week 10, Case 3 rounding, Case 4 assumptions; five multi-turn skill tests and two skill fixes).
- v1.1, 3 Dec 2026: fixes after an independent test review (input checks, ranges, cross-field checks, Tool 7 ranking, Tool 14 month 0, Tool 16 signed flows, honest source wording, Case 1 reveal boundary, Case 2 weeks 5 and 6 gap, decision-sheet reference for the skill, file saved with calculated values).
- v1.0, 3 Dec 2026: first release (workbook, four cases, practice skill, README).

---
Prepared by [Dr. Munmun Das](https://www.linkedin.com/in/dr-munmun-das-5aa05316) · [moons2star.in](https://moons2star.in)
