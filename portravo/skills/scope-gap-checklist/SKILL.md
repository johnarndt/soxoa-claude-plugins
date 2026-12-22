---
name: scope-gap-checklist
description: Use when the user wants to find what an existing Portravo takeoff might be missing or what to ask the architect or GC about it, for example "what scope is missing from this takeoff", "write RFIs from my Portravo project", "what assumptions did the takeoff make", "give me a scope gap checklist for the Oak Lane project", "review uncertain quantities in my takeoff and draft questions for the GC", or "which sheets did it skip". Builds a checklist of assumptions, omitted or unshown scope, skipped sheets and unmapped lines from the takeoff's own notes, with draft RFI questions for the estimator to send.
---

# Scope gap and RFI checklist from a Portravo takeoff

This skill reads a takeoff and turns its own evidence (line notes, low-confidence lines, unmapped lines, scope notes, skipped sheets) into a checklist of things to verify, plus draft RFI (request for information) questions. It helps the estimator decide what to clarify before pricing.

It does not decide scope. Portravo's extractor only lists items it found evidence for on the sheets and deliberately leaves out standard items the plans do not show. A gap on this list is a question to ask, not a missing line to add.

## When not to use this skill

- The user has a bid invite, spec excerpt or pasted text and no project: use the bid-scope-scan skill. It needs no account.
- The user only wants quantities: use the review-takeoff skill.
- No takeoff exists yet: use the start-plan-takeoff skill.
- The user has an answer and wants a line changed or a missed line added: use the fix-takeoff-lines skill. A line is added or changed only on the user's own figure and their yes, never from this checklist alone.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. Reading a takeoff needs the user's Portravo account, because the lines belong to their project.

If the user pastes takeoff lines or Portravo's scope notes, build the checklist from that text and say so. Without either, you can offer a generic pre-bid checklist for their trade, clearly labeled as general guidance and not based on their plans.

## Inputs

| Need | Tool argument | Rules |
| --- | --- | --- |
| Which project | `project_id` for `get_takeoff` | Required. Use the id exactly as a tool returned it. Resolve a project name with `list_projects`. |
| Scope notes (if available) | `project_id` for `get_takeoff_status` | Use the completion limitations `get_takeoff_status` reports, or notes the user pastes. Quote them as given. Never run a takeoff to get them. |
| Trades the user bids (optional) | none | Ask "which trades are you pricing?" only if it changes the list. Use it to filter. |
| Recipient (optional) | none | Architect, engineer, GC or owner. Used only to phrase the RFIs. |

## Workflow

1. Resolve the project id (`list_projects`, page by page while `nextOffset` is not empty, if the user gave a project name).
2. Call `get_takeoff` with the project id. If the project status is `draft`, `extracting` or `failed`, there is nothing to check yet. Say so. Otherwise call `get_takeoff_status` with the same `project_id` for any completion limitations.
3. Collect evidence, ignoring lines whose status is `rejected`:
   - **Assumptions:** lines whose notes say a value was assumed, inferred or not applied.
   - **Low confidence:** lines with confidence below 60 percent (or the user's cutoff).
   - **Unmapped:** lines with no assembly mapped (`assemblyId` is empty).
   - **Flagged by Portravo:** if the user wants the full picture, call `get_review_queue` and include lines whose reason is flagged evidence, a conflict between sources, or no measurement.
   - **Scope notes:** completion limitations (if reported) about skipped sheets or scope left out because the plans did not show it.
   - **Trades with no lines:** only for trades the user says they bid. "No electrical lines" is a question, not a finding of missing work.
   - **Coverage:** compare each plan file's page count with the page numbers that appear on lines. Pages with no lines may be title, notes or detail sheets, or may be unread. The page numbers on lines do not show that every sheet was covered.
4. Turn each item into a checklist entry and, where a document answer is needed, a draft RFI. Use `references/rfi-patterns.md` for wording.
5. Present with the template below and end with `reviewUrl`.

## Output template

```
Scope check: <project name>  (<number of lines> lines, <number of plan files> plan files, <number of pages> pages)
Based only on Portravo's takeoff notes and confidence. Verify against the plans.

Assumptions to confirm
- <item> (<quantity with its unit>, page <page>): <quoted note>. Confirm <the assumed value>.

Low confidence
- <item> (<quantity with its unit>, <confidence as a percent>): <why, from notes>.

Not mapped to an assembly (cannot be priced yet)
- <item>

Scope Portravo did not take off
- <quoted or closely paraphrased scope note>

Pages with no takeoff lines
- page <page>: check whether this sheet carries scope.

Draft RFIs
1. RFI: <subject>
   Reference: sheet or page <page>
   Question: <one specific question>
   Why it matters: <what quantity or price depends on it>

Review the lines in Portravo: <project page link>
```

Leave out empty sections. Keep each RFI to one question.

## Guardrails

- Every item must trace to something the tool returned or text the user supplied. Do not invent code requirements, typical scope or quantities.
- Do not state that scope is missing from the project. Say the takeoff does not include it and the plans should be checked.
- A check of some lines or one sheet cannot establish that the whole plan set is covered. Say so when the user asks whether anything else is missing.
- Do not draft RFIs that claim errors in the drawings. Ask. Do not accuse.
- Do not send RFIs or contact anyone. Draft them for the user.
- Do not run or re-run a takeoff to recover scope notes. That would use credits.
- No legal, code-compliance or engineering conclusions.

## Worked example

User: "Make me an RFI list for the Riverside workshop takeoff. I'm the GC."

1. `get_takeoff` with the project id prj_7k2m9q returns status `review`, 1 file with 4 pages, and lines including:
   - drywall "Drywall sheets, interior walls", 2032 sq ft, confidence 40 percent, notes "254 linear feet of wall, 8 feet high, ceiling height assumed", no assembly mapped
   - roofing "Asphalt shingles", 1450 sq ft, confidence 65 percent, notes "plan area, pitch and overhang not applied"
   - lines on pages 1 to 3, none on page 4
2. `get_takeoff_status` reports these completion limitations: "Sheet A0 is a title block, skipped. No insulation or paint shown on wall types; not taken off."
3. Reply:

```
Scope check: Riverside workshop  (18 lines, 1 plan file, 4 pages)
Based only on Portravo's takeoff notes and confidence. Verify against the plans.

Assumptions to confirm
- Drywall sheets, interior walls (2032 sq ft, page 2): "254 linear feet of wall, 8 feet high, ceiling height assumed". Confirm ceiling height.
- Asphalt shingles (1450 sq ft, page 3): "plan area, pitch and overhang not applied". Confirm pitch and overhang.

Not mapped to an assembly
- Drywall sheets, interior walls

Scope Portravo did not take off
- No insulation or paint shown on wall types, so none was taken off.
- Sheet A0 skipped as a title block.

Pages with no takeoff lines
- page 4: check whether this sheet carries scope.

Draft RFIs
1. RFI: Interior ceiling height
   Reference: page 2
   Question: What is the finished ceiling height for the interior partitions?
   Why it matters: drywall area is calculated from it.
2. RFI: Roof pitch and overhang
   Reference: page 3
   Question: Please confirm roof pitch and eave and gable-end overhang dimensions.
   Why it matters: roofing area was taken from plan area only.
3. RFI: Wall insulation and finishes
   Reference: wall types
   Question: Are insulation and paint required at the interior partitions? None are shown on the wall types.
   Why it matters: neither is in the current takeoff.

Review the lines in Portravo: <project page link>
```
