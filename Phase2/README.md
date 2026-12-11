# Phase 2: Requirements Engineering

**Software Engineering — Sharif University of Technology — Fall 1405 (2026)**
Instructor: Dr. Mehran Rivadeh

📄 **The full assignment is in [`SE-Phase2.pdf`](SE-Phase2.pdf).** This README is a complete guide to the phase; if anything here differs from the PDF, the PDF wins.

---

## General

- Teams of **2**; each team has a **paired team** in the same domain.
- All deliverables go in the `phase2/` folder of your team repo. Upload the link to your last commit before the deadline on CW (one member is enough).
- **Deadline: Sun 6 Dey (Dec 27), 23:59.**
- This phase is worth **2.25 points** of the course grade and is graded out of **100**.
- Length limits are in **words**, not pages. Text beyond the limit is not read.
- AI tools are allowed and are part of the work. You are responsible for the correctness of everything you submit.
- **Late policy:** no penalty for the first 24 hours; after that, 1% per hour. Pair-work deadlines (1 Dey, 4 Dey) are fixed and the late policy does not apply to them.
- Written answers are in Persian; put the English term in parentheses when a translation is unclear.
- Questions: Telegram group `t.me/sharif_software_engineering_grp` or `sharif.software.engineering@gmail.com`.

## How this phase works

You act as a requirements analyst: find out exactly what your card's system should do, write it so that an AI could build the right thing from it, and see what a new request changes in the middle of the work. No code is written. The steps, in order:

| Step | What you do | Output | Question |
| --- | --- | --- | --- |
| 1. Predict | Before any interview, write what you think the stakeholders want and where they conflict; commit it. | `predictions/phase2-pre.md` | Q1 |
| 2. Interview | Give each persona file to a fresh chat so the LLM plays that stakeholder; interview all three to find the main conflict and a hidden need. | `transcripts/` | Q1 |
| 3. Specify | Build an SRS draft with an LLM from the interviews and fix it: stories, acceptance criteria, NFRs, two diagrams. Trace each story to an interview line. | `srs-draft.md`, `traceability.csv` | Q2 |
| 4. Freeze the draft | By end of 1 Dey, put the draft in your repo and stop changing it. | `srs-draft.md` | Q4 |
| 5. Spec test | Give two stories to a fresh chat, ask what the system does in 3 edge cases, and diagnose every mismatch. | `spec-test.md` | Q2 |
| 6. Pair inspection | By end of 4 Dey, list the defects in your paired team's SRS; then read their inspection of yours and decide what to accept. | `inspection-of-team-XX.md` | Q4 |
| 7. Change request | Read your domain's CR-01, find what it affects via traceability and whom it conflicts with, and decide: accept, reject or defer. | `ccb-cr01.md` | Q3 |
| 8. Final version | Write the final SRS with the results of the spec test, inspection and CR decision, and explain your key prioritization decision (what is *not* in the first release). | `srs.md`, `decision.md` | Q2, Q3 |
| 9. Wrap up | Compare your prediction with what you found, and log at least one AI output you rejected. | `phase2-post.md`, `ai-log.md` | Q5 |

**Example (clinic):** the doctor wants fast login without passwords and the security officer wants strict login — that is the main conflict. The doctor only mentions, when asked directly, that a few slots must stay free every day for urgent cases — that is a hidden need. CR-01 asks that guest students without university accounts can book too, which conflicts with what the security officer said.

## What this phase is about

You interview stakeholders with conflicting goals, write a specification precise enough that an agent could build the right thing from it, and respond to a change request. By the end you should be able to say what will be built, what will not, and why. Reading: Pressman, chapters 8–11. The only tool you need is an LLM chatbot.

### Inputs

- Your team's **scenario card** ([`../Phase1/SE-Scenario-Cards.pdf`](../Phase1/SE-Scenario-Cards.pdf)) and `AGENTS.md` from Phase 1.
- The **three persona files** for your domain in [`personas/`](personas/):

  | Domain | Folder | Stakeholders |
  | --- | --- | --- |
  | Clinic | [`personas/clinic/`](personas/clinic/) | customer (clinic manager), doctor, IT security officer |
  | Dining hall | [`personas/dining/`](personas/dining/) | customer (nutrition manager), kitchen contractor, student council rep |
  | Dormitory | [`personas/dorm/`](personas/dorm/) | customer (dorm manager), repairman, resident student |
  | Capstone supervisor selection | [`personas/capstone/`](personas/capstone/) | customer (vice dean), professor, final-year student |

- The SRS **inspection checklist**: ambiguous, untestable, contradictory, missing, inconsistent with the card.

### How to use the personas

1. `customer.md` has two blanks: `{{شخصیت}}` (personality) and `{{اولویت}}` (priority). Replace them with **exactly** the "customer personality" and "business priority" text from **your** card. The other two persona files have no blanks.
2. Open a **fresh chat** for each persona and send the whole file as the first message. Do not change anything else — the TA team uses the same files to check your transcripts.
3. Save the full text of each conversation in `phase2/transcripts/` (copy-paste is fine) and **number the lines** so you can cite them.
4. If the model breaks character or contradicts itself, clarify it right there with a question and keep it in the transcript. A recorded contradiction earns credit, not a penalty.

## Questions

### Q1 — Elicitation (20 points)

a) **Before your first interview**, write your assumptions, questions and your guess about the stakeholder conflict in `predictions/phase2-pre.md` and commit it.

b) Interview all three personas at least once (at least 8 questions per session); continue the same chat for follow-up questions. The goal is to discover the **main conflict** between stakeholders and **at least one hidden need** — something a stakeholder does not volunteer and only reveals when asked a direct, specific question about it. When a stakeholder says "everything is important", force a choice with a concrete two-option question. You may read the persona files; the points here are for the **question** that drew the need out, so ask about a concrete situation and do not repeat the file's wording.

### Q2 — Specification quality (25 points)

a) Get an SRS draft from an LLM, inspect it with the checklist, and fix it. The final `srs.md` must contain:
- 8–12 **user stories** with **acceptance criteria** in Given/When/Then form;
- at least 3 **non-functional requirements** with numbers and measurement conditions;
- one **use case diagram** and one **state diagram** for the main entity of your domain (image or Mermaid).

b) **Spec test:** give two stories, with no extra explanation, to a fresh LLM chat. Choose 3 edge cases yourself (in total, across both stories) and ask the model what the system does in each. In `spec-test.md` make a table with columns *case, model answer, your expectation, diagnosis*. For each deviation say whether it was a spec ambiguity or a model error, and fix real ambiguities in `srs.md`.

c) Build `traceability.csv`: which stakeholder and which interview line each story comes from (`story_id,stakeholder,transcript_file,line`). If a story comes from a card constraint, write `card` as the stakeholder.

### Q3 — Change management (20 points)

The change request **CR-01** for each domain is in [`CR-01.md`](CR-01.md). Timing is up to you, but apply it **after** your SRS draft is fixed (Q4): the draft must not include the CR, because the impact analysis is done against it. The personas do not know about the CR; base your analysis on your earlier interviews and your card. Do an impact analysis and hold your two-person **Change Control Board (CCB)** meeting.

In `ccb-cr01.md` write: which stories and NFRs are affected (from the traceability matrix), whether CR-01 conflicts with the card's constraints or with what stakeholders said, and your decision (accept, reject or defer) with reasons. **Any of the three decisions can get full marks.**

Also write the phase's most important prioritization decision in `decision.md`: what is *not* in the first release and why, citing interview lines.

### Q4 — Inspecting the paired team (15 points)

Put your SRS draft in your repo as `phase2/srs-draft.md` by **Tue 1 Dey** (it must not include the CR; do not change it after 1 Dey). Then inspect your paired team's SRS with the same checklist and put the result in `inspection-of-team-XX.md` (XX = your paired team's number) in **your own** repo by **Fri 4 Dey**: each defect with its section number and defect type. Then read your paired team's inspection of your SRS and add a short **"Changes after inspection"** section at the end of `srs.md`: which defects you accepted and which you rejected, one line of reason each.

If your paired team has not posted its draft by 1 Dey, tell the TA team and you will get another SRS to inspect. Your grade does not depend on another team's work.

### Q5 — Evidence (20 points)

Evidence of your process, 5 points each:
- `predictions/phase2-pre.md` is committed **before** your first interview (commit dates are checked).
- The full text of all three interviews is in `transcripts/` with numbered lines, and every citation in `traceability.csv` and `decision.md` points to a real line.
- `ai-log.md` shows at least one agent output you **rejected**, with the reason.
- In `predictions/phase2-post.md` (max 200 words) compare your predictions with what you found in the interviews: what was right, what was wrong, and what you did not predict at all.

## Deliverables

Everything goes in the `phase2/` folder of your team repo. Limits are in words (one "page" ≈ 350 words); text beyond the limit is not read.

| File | Content | Limit |
| --- | --- | --- |
| `decision.md` | Most important prioritization decision, with interview citations | 700 words |
| `srs.md`, `srs-draft.md` | Stories with Given/When/Then, numeric NFRs, use case and state diagrams | — |
| `traceability.csv` | story → stakeholder → interview line | — |
| `ccb-cr01.md` | Impact analysis and CCB decision | 350 words |
| `spec-test.md` | case, model answer, expectation, diagnosis | — |
| `inspection-of-team-XX.md` | Defects found in the paired team's SRS | 350 words |
| `ai-log.md` | task, prediction, result, decision | 350 words |
| `predictions/phase2-pre.md`, `phase2-post.md` | Predictions before, comparison after | post: 200 words |
| `transcripts/` | Full interviews, numbered lines | — |
