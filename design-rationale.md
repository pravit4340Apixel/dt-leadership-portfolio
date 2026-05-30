# Design Rationale — Leadership Portfolio Redesign
**DeepThought · Product Management Assignment**
**Candidate: Pravit Chandra · VIT Chennai · 2026**

---

## The Core Reframe

Before any pixel, I asked: *who is this document for, and what do they do with it?*

The answer from the brief is clear — the employee opens this once a month, usually after submitting their monthly report. They're not monitoring a dashboard. They're reading a summary of their own month. The emotional register should be: *"this is mine, this tells my story."*

The enemy the brief names is **metric soup** — equal visual weight on everything, no signal, no hierarchy. My design makes one aggressive editorial choice to solve this: **the narrative paragraph is the hero of every section, and the data is its evidence.**

---

## Design Challenges — My Positions

### Challenge 1: The Signal

**My position:** The signal is a human sentence, but written like a *chapter title*, not a stat readout.

The brief's Experiment 2 found that *"Strong delivery month — 78% completion. Growing in 4 of 5 areas."* still felt clinical. My version: **"A breakthrough month — the strongest since joining. Composite score climbed 7 points. Tracking ahead for V3."**

The difference: I lead with the adjective that means something to *this person* (breakthrough), anchor it to their personal history (strongest since joining — from `tenureMonths: 19`), and the numbers become elaboration, not the headline.

The composite score (71) appears as a secondary stat, not the hero. A number alone communicates nothing — its trend does. The delta (`+7 from Feb`, derived from `compositeScore: 71` vs `previousMonthScore: 64`) is more meaningful than the raw score.

### Challenge 2: Story vs Data Ordering

**My position:** Narrative first for employees; data always accessible but not forced.

I put the narrative paragraph at the top of every section. Below it, the data. For sections with detailed data (KPI Impact, Constraints), the full table is behind a "Show detail" toggle — but a collapsed teaser shows the headline numbers (3 hit / 2 miss) so a supervisor scanning the page gets the summary without reading the narrative.

This satisfies both audiences: the employee reads their story; the supervisor sees numbers immediately from the teaser chips, then can expand for detail. No separate modes required.

### Challenge 3: Six Sections — Too Many?

**My position:** 3 always-open, 2 collapsed by default, sections 1 + 6 merged.

The executive summary (Section 1 in the data model) is not a separate section in my design — it's dissolved into the **Signal Block**, which appears above all sections. The composite score, pace status, and level all live there.

Always open (rich data): What I Shipped (contribution), How I Grew (capability), Where I'm Headed (career trajectory).

Collapsed by default (thinner data): Did I Hit My Targets (KPI), Obstacles & How They Were Handled (constraints).

Collapsed doesn't mean hidden — each collapsed section has a teaser row showing the critical numbers before you expand. This maintains data completeness without overwhelming the primary reader.

### Challenge 4: The Constraint Section — Honesty Without Anxiety

**My position:** Rename it, lead with resolution rate, frame every item as professional diagnosis.

Three changes:
1. **Name:** "Constraint Patterns" → "Obstacles & How They Were Handled." The active phrase "how they were handled" shifts tone from complaint to agency.
2. **Lead with resolution rate (62.5%)** — this is the most important number. It tells the reader: 5 of 8 are closed. The employee is not passive about blockers.
3. **Each item is a two-part diagnostic:** what blocked work, and what the outcome was. Resolved items show the resolution date. Open items show what's still in progress. No blame, no victimhood — just professional documentation.

### Challenge 5: Portability and Identity

**My position:** Identity bar above everything. Plain language throughout. UID visible but not dominant.

The identity block (name, role, program, organization, tenure, level) appears before any data, in the largest type on the page. The document announces: *this is Rajan Iyer's record, from March 2026, at Vayura Lifesciences.*

Internal terms are replaced throughout:
- "IP Commits" → "Original Work Items"
- "Rituals" → "Engagement"
- "QA Pending" → "Awaiting Review"
- "Frameworks" → "Structured Thinking"
- V-levels are shown with plain descriptions: "V2 · Senior / Manager"

The UID (`PDGMS-EMP-00512`) appears in the top nav, and prominently in the footer with the label "Permanent ID." Someone outside the organization can understand what it signifies from context alone.

---

## Key Design Decisions

**1. Narrative paragraph as section lead (not footnote)**
Every section opens with a prose paragraph in a serif font (Lora) — visually distinct from the data below. The serif signals: *this is for reading, not scanning.* Data appears below as supporting evidence. This is the single most important structural decision, and the most direct answer to the brief's core problem.

**Tradeoff:** Supervisors who want numbers first must scroll past the narrative, or use the teaser chips in collapsed sections. I accepted this tradeoff because the primary audience is the employee.

**2. Threshold markers on capability bars**
Each capability bar shows a dashed line at 60 (V3 minimum) with a label. Bars that clear the threshold are green; bars that don't are amber, with a "Gap: X pts" badge. This gives the employee one clear action: *"I need 8 more points in structured thinking."*

**Tradeoff:** The threshold marker assumes V3 is the always-relevant next level. For a new V1 employee, this needs to adapt. I've assumed V3 for this mock (Rajan is at V2) and noted this would be dynamically set from `nextLevel` in the data model.

**3. Collapsed sections with always-visible teasers**
KPI Impact and Constraint sections are collapsed by default, but expose 2–3 headline numbers in teaser chips before the fold (e.g., "3 hit · 2 missed"). This prevents the page from being overwhelming while ensuring zero data is hidden — the most important signals are always visible.

**Tradeoff:** Some employees may want these sections open by default. A user preference (saved per-user) would solve this, but is out of scope for a read-only surface.

---

## Data Fidelity

Every element in the prototype maps to a real field in the data model or mock JSON:

| UI Element | Source Field |
|---|---|
| Composite score (71) | `sections[0].data.compositeScore` |
| Delta (+7) | `compositeScore (71) - previousMonthScore (64)` |
| Pace status (Ahead) | `sections[0].data.paceStatus` |
| Completed deliverables (16) | `sections[1].data.completed` |
| IP commit count (7) | `sections[1].data.ipCommitCount` |
| IP commit descriptions | `sections[1].data.recentCommits[].description` |
| All capability scores | `sections[2].data.*` |
| KPI rows (names, targets, actuals, status) | `sections[3].data.details[]` |
| Constraint items (labels, types, statuses) | `sections[4].data.topConstraints[]` |
| Resolution rate (62.5%) | `resolved (5) / totalConstraints (8)` |
| Career milestones | `sections[5].data.milestones[]` |
| Projected date | `sections[5].data.projectedDate` |
| Gap drivers | `sections[5].data.gapDrivers[]` |
| UID | `uid` |
| Portfolio ID | `portfolioId` |

No invented fields. The only derived value is `resolution rate`, computed from `resolved / totalConstraints`, both of which exist in the data.

---

## What I Would Do Differently With More Time

1. **Month-over-month trend sparklines** on capability bars — the score alone is less meaningful than whether it's moving up or down. `CareerRunrateSnapshotEnriched` has the history to power this.

2. **Mentor share flow** — the brief says the portfolio follows the employee via UID. I'd build a "Share with mentor" button that generates a read-only link using the UID, outside the org's auth wall. The data model supports this since `uid` is independent of `orgId`.

3. **Contextual V3 gap actions** — rather than "Gap: 8 pts in structured thinking," I'd show: "You applied frameworks 6 times this month without documenting them in your daily report. That's where the gap is coming from." This requires `capabilityDetail.frameworks` from the monthly report enrichment — the data exists, it's just not in the portfolio endpoint yet.

4. **Supervisor mode** — a toggle that reorders sections (numbers first, narrative as expandable annotation) for the V2 review conversation. Same data, different default hierarchy.

---

## Assumptions

- Employee name, role, and organization come from user session/auth (as specified in the brief's "What Does NOT Exist" section). I rendered these from the `employee` object in the mock JSON, which mirrors what session data would provide.
- Narratives are server-generated and rendered as-is; no frontend text manipulation.
- The `previousMonthScore: 64` field in the mock data (not in the TypeScript type definitions) is treated as available via the career snapshot history (`CareerRunrateSnapshotEnriched`).
- V3 threshold of 60 per axis is used from the brief's description; in production this would come from `LadderLevel.criteria[].minScore`.

---

*Submitted as Part A. Part B (hand-drawn wireframe + 3 design decisions in text) submitted via Internshala chat.*
