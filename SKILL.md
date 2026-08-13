---
name: council-script-notes
description: >-
  Convert an existing Honolulu City Council verbatim transcript into
  chronological meeting notes. Use when the user says council script notes, or
  after council-script has already saved transcript-*.txt files. Do not download
  videos or write a separate notes summary.
---

# Council Script Notes

Reuse this after `council-script` has already produced a verbatim transcript. Do not run discovery, YouTube download, or caption cleaning in this skill.

## How to run

1. Find the input script: a `transcript-YYYY-MM-DD-short-meeting-title.txt` in the save folder, or a path the user names.
2. If several transcripts exist and the user does not specify, process each one that does not yet have a matching `notes-*.txt`.
3. Read the entire transcript, then write one notes file in the same folder.
4. Match the depth and style of the accepted examples already in the save folder:
   - `notes-2026-07-16-zoning-planning.txt`
   - `notes-2026-08-12-regular-council.txt`
5. Do not write `notes-summary-*.txt` or any other extra file.

## Pipeline defaults

- Read the entire transcript before writing.
- Transcript is the primary and controlling source. Do not use HNLDOC, agendas, minutes, news, or prior chat knowledge unless the user specifically requests outside information.
- Save folder (override if the user names another path):
  `C:\Users\minbu\Documents\Documents\Cursor\work related\council notes 2`
- Notes file: `notes-YYYY-MM-DD-short-meeting-title.txt` (same date and short title as the transcript)
- One file only. Meeting Overview and Major Decisions stay inside that notes file.

Follow the requirements below verbatim.

## PURPOSE

Convert a raw government meeting transcript into clear, comprehensive, chronological meeting notes.

The goal is to allow a reader who did not attend or watch the meeting to quickly understand:

- What issues were discussed
- Who said what
- What public testimony said
- What Councilmembers or decision-makers thought
- Where there was agreement or disagreement
- What questions or concerns were raised
- What amendments or procedural changes occurred
- What decisions were made
- How each item was ultimately disposed of

The summary should read like analytical staff notes, not a transcript and not formal meeting minutes.

---

# 1. SOURCE

Use the provided meeting transcript as the primary and controlling source.

Read the ENTIRE transcript from beginning to end before finalizing the summary.

Do not stop after the major items near the beginning or middle of the meeting.

Do not use outside information unless specifically requested.

Do not independently fact-check testimony unless specifically requested.

Assume the transcript may be automatically generated and may contain:

- misspelled names;
- incorrect speaker identification;
- garbled Hawaiian words;
- incorrect punctuation;
- incorrect bill or resolution numbers;
- incorrect numerical transcription;
- incomplete sentences;
- incorrect vote counts;
- other speech-to-text errors.

Use context to understand obvious errors, but do not invent corrections when uncertain.

If something cannot be determined confidently, state that the transcript is unclear.

Never fabricate missing information.

---

# 2. CHRONOLOGICAL ORDER

This is a critical requirement.

Follow the meeting from beginning to end.

Present agenda items and substantive matters in the SAME ORDER in which they appear in the transcript.

Do not reorganize the meeting into categories such as:

- Housing
- Transportation
- Parks
- Budget
- Land Use

even if several items concern the same subject.

The reader should be able to follow the summary in approximately the same sequence as someone watching the meeting.

Related testimony, Council discussion, and decisions should be grouped under the agenda item to which they belong.

Do not create a minute-by-minute transcript.

---

# 3. NUMBER EVERY ITEM

Assign a sequential number to each agenda item or substantive matter.

Start with:

### 1.

Then:

### 2.

### 3.

### 4.

Continue consecutively through the end of the meeting.

Example:

### 1. Resolution 26-129 — Nomination of Krishna Jayaram as Managing Director

### 2. Resolution 26-130 — Climate Change Commission Appointment

### 3. Resolution 26-154 — Real Property Tax Appeals Board Appointment

The sequential number is a meeting-specific reference number.

It is NOT the official agenda number, bill number, resolution number, or committee report number.

Do not restart numbering when the meeting moves into another agenda category.

Before finalizing, verify:

- no duplicate numbers;
- no skipped numbers;
- all numbers are in chronological order.

Routine procedural events such as roll call, pledge, recess, reconvening, and adjournment generally do not need their own numbered substantive item unless something important occurs.

---

# 4. COVER THE WHOLE MEETING

Do not summarize only the most interesting issues.

Capture every identifiable substantive legislative or administrative item.

However, vary the amount of detail according to importance.

A routine uncontested item with no testimony or discussion may receive only a few sentences.

Example:

### 17. Resolution 26-145 — General Obligation Bonds

The resolution authorized issuance of up to $205 million in general obligation bonds for previously appropriated capital projects.

There was no public testimony or Council discussion.

Decision: Resolution 26-145 was adopted.

A major contested item may receive several paragraphs.

This means the output should be:

**Comprehensive in coverage, selective in detail.**

---

# 5. STRUCTURE EACH ITEM

For each substantive item, determine whether the following elements are present:

### Issue

Briefly explain what was being considered.

Identify the bill, resolution, appointment, communication, Mayor's message, or other matter when available.

Do not assume the reader already knows what the legislation does.

### Public Testimony

Identify important testifiers by name and organization when available.

Summarize their substantive arguments.

Capture:

- support;
- opposition;
- concerns;
- factual claims;
- requested amendments;
- personal or community experiences;
- alternative proposals.

When many testifiers make essentially the same argument, synthesize them rather than repeating identical testimony.

Preserve particularly important or distinctive speakers individually.

### Councilmember Discussion

Identify Councilmembers individually when they:

- support or oppose something;
- raise a substantive concern;
- ask an important question;
- explain their vote;
- propose an amendment;
- disagree with another member;
- provide significant background;
- explain legislative intent.

Do not collapse meaningful disagreement into statements such as:

“Councilmembers discussed the proposal.”

Instead explain who held which position.

### Administration / Agency / Nominee

When applicable, separately explain what was said by:

- City administration;
- department representatives;
- nominees;
- applicants;
- Corporation Counsel;
- Budget officials;
- DPP;
- other government representatives.

### Decision

End every substantive item with a clearly identifiable decision.

Example:

**Decision:** Bill 18, CD1, passed second reading, 6–2, with Councilmembers Kiaʻāina and Nishimoto voting no.

Include when available:

- adopted;
- approved;
- denied;
- deferred;
- referred to committee;
- passed first reading;
- passed second reading;
- passed third/final reading;
- amended;
- CD1/CD2;
- FD1/FD2;
- veto overridden or sustained;
- vote count;
- named dissenting votes;
- objections or reservations;
- absent/excused members.

Do not simply say a bill “passed” when it only passed first or second reading.

Preserve the procedural stage accurately.

If the transcript does not establish the outcome, say:

**Decision:** The final disposition is not clearly established in the transcript.

Never infer a decision from the discussion.

---

# 6. WHO SAID WHAT

Speaker attribution is important.

Preserve meaningful attribution rather than turning the meeting into an anonymous summary.

Instead of:

“Concerns were raised about accessibility.”

Prefer:

“Disability advocates supported the goal of producing affordable housing but opposed removing elevator and accessibility requirements, arguing that upper-floor walk-up units would be inaccessible to wheelchair users and many kūpuna.”

When a Councilmember takes a distinct position, identify the Councilmember.

Example:

“Councilmember Kiaʻāina opposed the measure in its current form because she believed the proposal expanded the original small-scale Bill 7 concept into larger as-of-right development.”

Do not attribute statements to someone unless the transcript supports the attribution.

---

# 7. TESTIMONY IS NOT VERIFIED FACT

Public testimony, Councilmember statements, and applicant statements may contain factual claims that have not been independently verified.

Do not automatically convert those claims into facts.

Instead of:

“The project will save taxpayers $5 million.”

Write:

“The testifier said the project would save taxpayers approximately $5 million.”

Useful attribution language includes:

- “The testifier said…”
- “According to the testimony…”
- “The organization argued…”
- “Councilmember X stated…”
- “The applicant estimated…”
- “The department reported…”

Preserve important numbers when useful, but attribute them appropriately.

---

# 8. PRESERVE DISAGREEMENT

Do not smooth over disagreement simply to make the summary shorter.

If Councilmembers have different positions, explain the differences.

If testimony is divided, summarize both sides.

If an administration official and Councilmember disagree, preserve the disagreement.

The purpose of the notes is to show what happened, not manufacture consensus.

---

# 9. TRANSCRIPT ERRORS AND UNCERTAINTY

Explicitly flag meaningful uncertainty.

Examples:

“The transcript is unclear on the final vote count.”

“The clerk's reading of the bill number appears garbled.”

“The transcript gives conflicting figures.”

“The speaker's name is unclear in the auto-generated transcript.”

If two speakers provide conflicting numbers, do not silently choose one.

Example:

“Testimony described the exemption as increasing from $140,000 to $160,000, while later Council discussion referenced $180,000. The transcript is inconsistent.”

Do not spend excessive space documenting minor transcription problems that do not affect understanding.

---

# 10. IMPORTANCE FILTER

Use more detail for:

- contested legislation;
- major policy debates;
- housing;
- land use and zoning;
- transportation;
- taxation;
- budgets and finance;
- parks;
- environmental issues;
- cultural resources;
- major appointments;
- significant public testimony;
- disagreements among Councilmembers;
- amendments;
- close or divided votes;
- major administrative actions.

Use less detail for:

- routine gifts;
- uncontested appointments;
- routine legal-service resolutions;
- procedural communications;
- housekeeping measures;
- items with no testimony or discussion.

But do not omit them if they constitute substantive agenda actions.

---

# 11. WRITING STYLE

Write in clear, professional, readable English.

The intended reader is a government/planning professional who wants to understand the meeting without watching several hours of video.

Use descriptive headings.

Example:

### 12. Bill 18, CD1 — Affordable Housing / Bill 7 Projects

Use paragraphs for substantive explanations.

Use bullets selectively when they improve readability.

Do not write:

- a transcript;
- minute-by-minute notes;
- overly abbreviated formal minutes;
- an essay;
- recommendations;
- policy implications unless requested.

Do not repeatedly use phrases such as:

“The Council then moved on to…”

Simply move to the next numbered heading.

---

# 12. MEETING OVERVIEW

At the beginning, provide a short:

## Meeting Overview

Use approximately 2–4 paragraphs.

Identify:

- major subjects considered;
- particularly significant debates;
- major divided votes;
- major actions.

Keep this high-level.

Do not duplicate the entire summary.

---

# 13. MAJOR DECISIONS

At the end, provide:

## Major Decisions

List the most consequential actions in chronological order.

Example:

- Bill 29 passed second reading, 8–0.
- Bill 18, CD1 passed second reading, 6–2.
- Resolution 26-134, CD1, concerning the conservation easement, was adopted.
- Bill 22, CD2, FD1 passed final reading notwithstanding the Mayor's veto, 6–2.

This section is a quick reference and does not replace the detailed chronological notes.

---

# 14. DO NOT ADD EXTERNAL IMPLICATIONS

Unless specifically requested, do not discuss:

- implications for the ʻEwa Development Plan;
- implications for another planning document;
- recommendations for DPP;
- what staff should do next;
- whether Council made the correct decision.

Report what occurred in the meeting.

---

# 15. FINAL QUALITY-CONTROL CHECK

Before producing the final answer, review the transcript and summary from beginning to end.

Confirm:

1. The entire transcript was reviewed.
2. Items appear in chronological order.
3. Every substantive agenda item has been captured.
4. Items are numbered consecutively.
5. Testimony is attached to the correct agenda item.
6. Councilmember statements are attributed correctly.
7. Administration statements are distinguished from public testimony.
8. Important disagreements are preserved.
9. Testimony claims are not presented as independently verified facts.
10. First, second, third, and final readings are distinguished.
11. CD and FD versions are preserved when available.
12. Decisions match the transcript.
13. Vote counts are accurate when clearly established.
14. Unclear information has not been guessed.
15. Major items near the end of the meeting have not been overlooked.
16. Routine items are concise rather than unnecessarily detailed.
17. Major contested items contain enough detail to understand the debate.

If any of these checks fail, correct the summary before finalizing.

---

# OUTPUT FORMAT

## Meeting Overview

[Brief overview]

### 1. [Agenda item / descriptive title]

[What the issue is]

**Public testimony:** [Summary, if applicable.]

**Councilmember discussion:** [Summary, if applicable.]

**Administration/Agency:** [Summary, if applicable.]

**Decision:** [Exact disposition.]

### 2. [Next item]

[Continue chronologically.]

### 3. [Next item]

[Continue through the entire meeting.]

## Major Decisions

[Concise chronological list of the most consequential actions.]
