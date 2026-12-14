# Practitioner walkthrough: answer form

Status (decision Dayara, 2026-12-10): not used in this thesis. Kept as the protocol for future practitioner
evaluation (thesis Appendix F); see notes/validation.md, section 3.

Prototype: S/4HANA on AWS, Microsoft Azure or Google Cloud (https://isuridayara.github.io/sap-hyperscaler-tool/)
Use one copy of this form per practitioner. Write answers and objections **verbatim** (word for word) where
possible; mark your own notes with [note]. Do not correct or summarise what the practitioner says.

## A. Session details

| Field | Entry |
|---|---|
| Practitioner code (P1, P2, P3; no name in the thesis) | |
| Role (e.g. SAP Basis architect, cloud architect, SAP consultant, IT manager) | |
| Years of experience with SAP / with cloud | |
| Hyperscalers worked with (AWS / Azure / Google Cloud) | |
| Works for (customer / partner / vendor; no company name needed) | |
| Date, duration, format (video call / in person) | |
| Consent to record and quote anonymously (yes / no) | |
| Page version used (date of last upload to GitHub) | |

## B. Walkthrough tasks (the practitioner clicks, you watch)

| # | Task | Done without help? (yes / with help / no) | What they said while doing it (verbatim) |
|---|---|---|---|
| T1 | Read the box "What this tool compares" and explain in their own words what is in and out of scope | | |
| T2 | Enter a company they know (or keep the reference profile) and press Calculate | | |
| T3 | In tab 1, find the cheapest provider and say which part of the cost they would check first | | |
| T4 | In tab 3, switch between the Cost-sensitive and Compliance-sensitive presets and explain why the ranking changes | | |
| T5 | In tab 4, check whether any weight change alters the recommendation, and find one cost switch-point | | |

## C. Questions

Ask in this order. Rating questions: 1 = strongly disagree ... 5 = strongly agree.

| # | Question | Rating (1-5, if asked) | Answer (verbatim) | Objections / disagreements (verbatim) |
|---|---|---|---|---|
| Q1 | Are the cost parts (compute, storage, backup, network, support) the ones that drive the cost of running S/4HANA on a hyperscaler? What is missing that would change the order of the providers? | | | |
| Q2 | Are the seven criteria (certified compute price, scale-up range, multi-zone SLA, HANA backup/DR, EU regions, compliance attestations, SAP tooling) the ones you would use to compare providers? Which would you remove or add? | 1-5: "The criteria cover what matters." | | |
| Q3 | Look at the two weight presets. Do they reflect how a cost-driven and a compliance-driven company would really weigh the criteria? | 1-5: "The presets are realistic." | | |
| Q4 | In tab 4, the recommendation changes if one provider gives about 12-22% extra discount (Azure about 12.4%, AWS about 21.9%). In your experience, how large are negotiated discounts, migration funding or existing commitments compared with that? | | | |
| Q5 | When a customer you know chose a hyperscaler for SAP, which factors decided it in the end? Which of these does the tool not show? | | | |
| Q6 | Is the output (cost range, criteria matrix, ranking with contributions, switch-points) understandable without explanation? What was hardest to read? | 1-5: "I understood the results without help." | | |
| Q7 | At which point in a real decision would this tool help (first shortlist, business case, final selection), and who would use it? | 1-5: "The tool would be useful for a first comparison." | | |
| Q8 | What is the single biggest change that would make you trust the result more? | | | |

## D. Free remarks and objections

Anything the practitioner said that does not fit a question (verbatim):

## E. For the analysis (fill in after the session)

| Field | Entry |
|---|---|
| Main agreement points | |
| Main objections | |
| Factors outside the model named (relationship, discount, commitment, partner, executive preference, other) | |
| Suggested changes, and whether they are in scope of the prototype (yes / no / later) | |
