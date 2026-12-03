# Case 4: Sensitive Data, Tempting Tool

_A cloud AI service is the cheapest and fastest way to process documents, and 40% of them contain personal data._

## Role
You lead technology for a shared-services centre. The business wants an AI service to summarise and classify incoming documents, starting next quarter.

## Situation
- The centre receives about 12 lakh documents a year (1.2 million). The business wants each one summarised and classified. About 40% contain personal data about customers or staff.
- A standard cloud AI service would be live in a month at ₹6 per document and no fixed cost. The legal team has not yet reviewed it. The security team prefers that sensitive data stays in-country and is not kept by the provider.
- Two other routes exist: a private model hosted in-country under contract, and a model run on the centre's own servers. Your team has little experience running models itself.

## Facts (the only figures you may use before the reveal)
- Documents a year: 12 lakh
- Share with personal data: 40%
- Cloud service: ₹6 per document, no fixed cost
- Private hosted, in-country: ₹48 lakh a year fixed + ₹2 per document
- Own servers: ₹120 lakh once + ₹60 lakh a year staff + ₹0.5 per document
- Planning period: 3 years
- Assumed equal for all three routes: Output quality, speed and service levels (to be tested in a pilot)

## Decision
Which route do you recommend, and what do you do about the personal data?

## Options
- **A. Standard cloud service**: Use the standard cloud service for all documents. Cost and effect: At 12 lakh documents: ₹72 lakh a year; ₹216 lakh over three years. Live in a month; no fixed cost; no new skills. Risk: Personal data may leave the country and be kept by the provider; no legal review yet.
- **B. Private hosted, in-country**: Use a privately hosted model in-country under contract with no data kept by the provider. Cost and effect: ₹48 lakh + (₹2 x 12 lakh) = ₹72 lakh a year; ₹216 lakh over three years. Same yearly cost as A at today's volume; data stays in-country. Risk: Fixed cost whether or not volume arrives; set-up takes longer than A.
- **C. Own servers**: Build and run the model in the centre's own servers. Cost and effect: ₹120 lakh once + (₹60 lakh + ₹6 lakh) x 3 = ₹318 lakh over three years. Maximum control of data. Risk: Highest cost; needs skills the team lacks; slower improvement.

## Ask the learner (all four, before any reveal)
- Which option do you choose? (A, B, C, or your own.)
- Give three reasons supported by evidence (numbers where they apply; a legal, people or operational reason may be qualitative).
- What one number or fact, if it turned out different, would change your mind?
- Which tool(s) in the toolkit would you run first, and what would you enter?

## Related toolkit tools
- Tool 8 Private vs cloud AI
- Tool 27 Data readiness
- Tool 5 Build, buy or hybrid
- Tool 10 AI risk tier
- Tool 28 Vendor dependence
Use only the figures in the case when you enter values into these tools.

## Reusable decision sheet
See references/decision-sheet.md.

---
# FACILITATOR ONLY: do not show until the learner has committed in writing

## Reveal
- Two things come back.
- First, the forecast: volume will be 12 lakh documents in year 1 and 18 lakh in years 2 and 3. Second, legal advice: documents with personal data (40%) must stay in-country and must not be kept by the provider. The cloud provider offers an in-region, no-retention option at 15% more on all documents. A redaction tool, which removes personal data before sending to the cloud, costs ₹0.8 per personal-data document, but legal says it is not reliable enough to be the only protection.

### New facts
- Documents, years 1 / 2 / 3: 12 / 18 / 18 lakh
- Cloud in-region, no retention: +15% on all documents
- Redaction tool: ₹0.8 per personal-data document
- Legal view on redaction alone: Not enough on its own

### Tool entries for the debrief
Tool 8: answer the questions on sensitivity, in-country needs, skills and volume. Tool 5: enter the three cost lines over three years. Tool 27: check data readiness before the pilot. Tool 28: record vendor dependence.

## Recommit prompt
Do you keep your choice, change it, or build a fourth option? Say what in the new information moved you, or why it did not.

## Worked response
- Starting position. Cloud and private hosted tie at today's volume (₹72 lakh a year each) because the break-even is exactly 12 lakh documents: 6x = 48 + 2x gives x = 12 lakh. Own servers cost ₹318 lakh over three years against ₹216 lakh, and need skills the team lacks. Before any other data, the tie is broken by the personal-data question, not by cost: option B protects the 40% at no extra yearly cost.
- Before the reveal, option B is the most defensible. Option A is defensible only for the 60% of documents without personal data, and that would need a way to sort the two kinds first. Option C is not justified at this volume.
- After the reveal. Total documents over three years = 12 + 18 + 18 = 48 lakh. Standard cloud = 6 x 48 = ₹288 lakh. Private hosted = ₹48 lakh x 3 + ₹2 x 48 lakh = 144 + 96 = ₹240 lakh. Cloud in-region = 288 x 1.15 = ₹331 lakh. Own servers = 120 + 180 + 0.5 x 48 = ₹324 lakh. Cloud with redaction = 288 + (0.8 x 48 lakh x 40%) = about ₹303 lakh, but it fails the legal test as a sole control.
- A hybrid (send the 60% non-personal documents to the cloud, the 40% to a private service) looks clever but costs more: cloud 6 x 28.8 lakh = ₹173 lakh plus private 144 + 2 x 19.2 = ₹182 lakh gives ₹355 lakh, because the fixed cost is paid for fewer documents.
- Conditions behind the numbers. The comparison holds only if: output quality, speed and service levels are equal across the routes (test on a sample first); security and legal approve the contract, because in-country hosting does not by itself prove compliance; set-up and exit costs, which are not in the figures, are added; and document complexity is similar, because a 40% share of documents is not automatically 40% of cost. The legal limits in this case are facts of the case, not general law.
- Recommendation: option B for all documents. It is ₹48 lakh cheaper than the standard cloud over three years, ₹91 lakh cheaper than the in-region cloud option, and meets the legal need for the 40%. Risks to name: the fixed cost is paid even if volume falls (break-even is about 12 lakh documents a year); set-up time is longer than the cloud route; and dependence on one vendor, so write an exit plan. Ask for a 4-week pilot at the cloud price only on non-personal sample data while the private service is set up.

## Defensible conclusions
- Private hosted for everything (strongest after the reveal).
- Private hosted for personal data and cloud for the rest, if volumes make the fixed cost worth it (they do not here).
- Cloud in-region for everything, if the speed to start matters more than cost and legal accepts it.

## Common mistakes to listen for
- Choosing on price per document without the fixed cost.
- Treating redaction as full protection.
- Ignoring volume growth when comparing fixed and per-document pricing.
- Assuming the team can run models it has never run.
- Not naming vendor dependence and an exit plan.

## Debrief questions
- Where is the break-even volume, and how far is the forecast from it?
- What did legal's view change?
- What is the exit plan if the private vendor fails?
- Which questions about the data would you ask before the pilot?

---
Prepared by [Dr. Munmun Das](https://www.linkedin.com/in/dr-munmun-das-5aa05316) · [moons2star.in](https://moons2star.in)
