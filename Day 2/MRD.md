# Market Requirements Document: PolicyDesk

## Product summary

**MY ANSWER:** PolicyDesk is an internal policy assistant for people managers that answers travel and expense questions using only documents they are authorized to read.

**MY ANSWER:** The initial scope covers all people managers and authoritative travel and expense documents; it does not replace HR or Finance judgment or final approval workflows.

## Problem and users

**MY ANSWER:** People managers currently ask HR or Finance to find travel and expense answers, creating avoidable waits and repeated support work.

**MY ANSWER:** Today, managers lose time waiting for a response, while HR and Finance repeatedly explain the same rules and cannot guarantee consistent interpretation.

**MY ANSWER:** The primary user is a people manager. The primary support beneficiaries are HR and Finance teams that handle policy inquiries.

**ASSUMPTION:** The main job to be done is: “Give me a fast, source-cited answer I can trust, and tell me when I should ask a specialist.”

## Alternatives

**ASSUMPTION:** The status quo is slower than a well-governed assistant because it depends on manual searching and specialist availability.

**ASSUMPTION:** A stronger intranet search or FAQ could reduce search effort but would still require managers to interpret documents and would not provide reliable personal authorization checks.

**ASSUMPTION:** A commercial product could accelerate launch, but may create integration, data-location, licensing, or document-access concerns.

**MY ANSWER:** PolicyDesk should reuse the existing cloud platform rather than introduce a new platform where possible.

## Product intent

**MY ANSWER:** For an employee question, PolicyDesk will retrieve only travel and expense content within that person’s permissions, generate a concise answer, and cite the source passages.

**MY ANSWER:** When the evidence is missing, outdated, conflicting, or low confidence, PolicyDesk will say it cannot answer and route the user to the relevant HR or Finance process.

**MY ANSWER:** The pilot must protect against wrong or outdated guidance, unauthorized document access, and answers that cannot be audited.

## Pilot value and success measures

**MY ANSWER:** The pilot is for a low-cost, fixed-budget quarter using the existing cloud platform.

**ASSUMPTION — MEASURED: $0:** The existing cloud cost baseline has not yet been measured.

**ASSUMPTION — ASSUMED: 60%:** of pilot questions should receive a correct, current answer with an authoritative citation.

**ASSUMPTION — ASSUMED: 30%:** fewer repeat travel and expense questions should reach HR or Finance after the pilot month.

**ASSUMPTION — ASSUMED: 50%:** reduction in median answer time should be considered useful for the pilot.

**ASSUMPTION — ASSUMED: 0:** unauthorized-document disclosures are acceptable.

**ASSUMPTION — ASSUMED: 90%:** of cited answers should link to the exact approved passage rather than a page or document with unrelated content.

## Requirements

**MY ANSWER:** The assistant must enforce the same document permissions as the source system and deny or filter content before the answer is generated.

**MY ANSWER:** Every answer must identify the source document, relevant passage, document owner, and effective or review status.

**MY ANSWER:** Every answer must include confidence or evidence limits and offer an escalation path for unresolved policy questions.

**MY ANSWER:** Administrators must be able to review queries and sources without exposing restricted answer content to unauthorized users.

**ASSUMPTION:** Users must receive no answer if authorization, source freshness, or evidence quality cannot be verified.

## Pilot plan and stop conditions

**MY ANSWER:** Run a quarter-long pilot with representative people managers and a review panel from HR and Finance.

**MY ANSWER:** Measure answer correctness and freshness through reviewer judgments, not model self-confidence alone.

**MY ANSWER:** Measure time to answer and HR or Finance repeat-request volume before and during the pilot.

**ASSUMPTION:** Stop the pilot if correct-cited-answer performance remains below **40% ASSUMED** after fixes, or if a permissions failure cannot be repaired and independently tested.

**ASSUMPTION:** Stop the pilot if operating cost exceeds the independently measured value of manager and support time saved.

**ASSUMPTION:** Stop or escalate if an answer is based on a stale, conflicting, or unapproved policy source.

## Three reasons the idea could fail

- **ASSUMPTION:** Policies are frequently ambiguous or inconsistent, so even a perfect retrieval system may produce answers users cannot safely act on.
- **ASSUMPTION:** The assistant may be trusted despite uncertainty, causing employees to act on stale, incomplete, or misinterpreted guidance.
- **ASSUMPTION:** Document permission mapping or maintenance could be more expensive than the support volume saved, preventing a sustainable fixed-budget pilot.
