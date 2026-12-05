# Concept-wise mastery system V2.0

## Scope and identity
SQL first (SQLite and SQL Server only), extend later to other data engineering subjects. Stable topic IDs and atomic child concept IDs, canonical notes and cross-links. Separate concept coverage from independent competence and retention. Current JOIN milestone IDs SQL-JOIN-001 through SQL-JOIN-016; split into atomic children as taught. Do not label a group mastered from a single quiz.

## Concept record
ID, prerequisites, learning objectives, definition, syntax/dialect, worked inputs and intermediate/final outputs, grain/cardinality, pitfalls and golden rules, source links, practice IDs, original and corrected attempts, independent/guided status, revision cards, weak areas, next review and mastery evidence. Use one canonical note per atomic concept (cross-link related concepts). Existing consolidated notes remain until individually backfilled.

## Practice bank
PNP 205 files identified (100 P, 100 A, 5 X); BossCoder 126 is learner-reported and inventory pending. Inspect actual source content and record stable source locator, primary concept, secondary tags, difficulty, prerequisites, status, attempt dates, time, original code, approach and implementation scores, tests and retry date. No double counting across tags. Preserve source coverage even when near-duplicate problems are consolidated for initial learning; revisit remaining questions in mixed practice. Do not republish proprietary source material in public repo. Supplement with fresh coach problems if a concept lacks coverage. Typical starting dose: 2–3 basic, 3–5 intermediate, 2–3 advanced where meaningful, adaptive not a quota; simpler concepts may need fewer, complex or weak concepts more. All source items accounted for, not falsely marked solved.

## Mastery gates
Not assessed -> learning -> guided -> independent -> retained -> mastered. Explain concept and predict edge cases independently; solve fresh relevant problems without hints; verify actual code/outputs including edge cases; target >=90% medium and >=80% hard across multiple fresh questions; pass delayed recall on at least two separate sessions including a 7-day-or-later review, with no unresolved critical grain/preservation/metric errors. Targets are coaching rules, not standardized certification. Reopen if retention fails.

## Revision workflow
Active study session: ~60 minutes (25 min due recall, 20 min weakness repair with fresh problem, 15 min mixed practice); Sunday lighter, adjust to capacity. Initial spaced intervals 1,3,7,15,30,60 days after learning or successful review as appropriate. Again: reteach/retest then next day; Hard: 1–3 days; Good: next interval; Easy: advance one interval after evidence. Do not infer review completion. Weekly cumulative mixed test; monthly cumulative mock. Keep old scores and log all independent/guided attempts. Priority: repeated/high-impact errors first, overdue cards next, routine recall thereafter. Separate question and answer files; hide answers until attempt. No reminders or unattended work implied.

## Weakness priorities as of Dec 5
R041 projected grouping/JOIN keys; R040 metric propagation; R043/R057 missing child aggregates and NULL-safe arithmetic; R056 SUM vs arithmetic; R058/R059 multi-child grain and multiplication; R047–R050 ON/WHERE outer join preservation; R045/R046 population loss and join choice; R020/R049 requirement completeness; R027/R028 fan-out and SUM DISTINCT. Retest fresh examples, not copied answers. Historical cards R001–R039 await full individual backfill. J008-G, self join and FULL emulation independent retention pending.

## Persistence
Save and verify substantive changes during active sessions. Record actual runtime only if executed; SQL Server currently untested. Earlier historical unverified runtime assertions are not evidence. Track missing source access, unclassified questions and unsaved artifacts explicitly. No background sync or reminders.
