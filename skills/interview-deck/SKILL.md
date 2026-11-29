---
name: interview-deck
description: Use when creating, tailoring, rebuilding or reviewing a technical interview slide deck, a portfolio master deck or its speaker notes, so each project tells one evidence-backed story.
---

# Interview Deck

Build interview decks that let the work speak: one project at a time, story first, every number traceable
to a source the candidate can show. Start from one deck the candidate has already reviewed and treat it as
the baseline for tone, layout and wording.

## Principles

1. **No sales pitch.** Do not add a "Role Fit" or "Why I match your JD" slide. Cover badge:
   `<Company> · <Role> Interview`. Close with an Engineering Principles slide, then a minimal
   Thank You / Q&A slide.
2. **Complete, honest cover.** Show the full career scope (roles, research, leadership, awards) without
   shrinking or inflating it. Leave commodity tool lists off the cover.
3. **Supplementary, never Backup or Appendix.** Extra projects are `Supplementary A / B / C`, each with a
   plain-language title on the Agenda and a Closing card showing its computed `Slides X–Y`.
4. **Story first, calibrated depth.** Every project runs WHY → challenges (WHY / ISSUE / LIMITATION /
   FINDING) → approach → measured outcome. Keep the Agenda conceptual; move hyperparameters and dense
   tables to the speaker notes unless the number is the point of the slide.
5. **Plain engineering tone.** Prefer concrete nouns and measured results. Ban hype and metaphor
   (`Flywheel`, `Scars`, `Dogma`, shouting capitals, `!` after metrics) and terms the audience reads
   differently (for example `SLA` for a manufacturing product specification).
6. **Role calibration.** Individual-contributor roles: no `Mentored …` tags on project slides.
   Staff, principal, lead or customer-facing roles: one leadership signal on the cover, the principles
   slide and team-delivered projects. Keep a master deck with every project so company decks are
   selections from it.

## Structure

- 16:9, one project per slide, one to three points per slide, readable body text and generous white space.
- Order: Cover → Agenda → core projects (usually two) → Engineering Principles → Closing → Supplementary.
- A progress ribbon or section marker shows where the talk is; colours follow the section.
- Paper projects embed the paper's own figures; put the summary result figure on the last results slide.
- Page numbers, section labels (`PROJECT n · …`, `SUPPLEMENTARY L · …`) and Closing ranges are computed from
  the ordered slide list, never typed by hand.
- Speaker notes are written in the language the candidate will speak, in natural spoken style. Notes
  reused from another deck must not keep project ordinals ("the second project") or another company's
  name or job code.

## Workflow

1. **Inputs.** Read the tailored resume, the job title and a claim-to-source table. Every number on a slide
   matches a source or a decision the candidate recorded; unsupported numbers stay out until the candidate
   answers.
2. **Select.** Choose core and supplementary projects for the role and record the choice in a deck matrix.
3. **Build from the baseline.** Name every shape by role (title, section label, card, bar, value, page
   number). Build each new deck by cloning baseline slides and replacing text per role, keeping each
   paragraph's own formatting; add a new project by cloning the problem, architecture and results
   archetypes. Generate cover badge, agenda, principles and closing from the deck matrix.
4. **Audit, all zero.** Malformed XML, client or internal codenames, `Backup` / `Appendix`, notes in the
   wrong language or missing, page-number parity, Closing-range parity, another company's name, banned
   style words, known typos.
5. **Visual QA.** Render every deck and inspect every slide image for clipped or overlapping text, titles
   wrapping to two lines and unreadable charts. A renderer without the deck's fonts shifts wrapping; confirm
   borderline slides in the presentation application.
6. **Review.** For a new deck set, run two independent read-only reviews from different model families on a
   packet with contact details removed: slide text and notes, thumbnails, audit output, the evidence table
   and the deck matrix. Verify each finding against the evidence before changing a slide.

## Do not

- Do not publish decks or the underlying work documents; they often contain internal material.
- Do not name clients or internal codenames; describe clients by category.
- Do not rewrite the reviewed baseline's wording beyond typo fixes without the candidate.
