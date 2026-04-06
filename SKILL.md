---
name: product-brief
description: "Use this skill when the user asks to create a product brief, opportunity brief, or end-to-end product document. Triggers include: 'create a product brief', 'write a product brief', '/product-brief', 'E2E product document', 'product brief for [feature or problem]', or any request to frame a product problem AND solution recommendation together in one document. The output spans the full arc: problem framing → customer evidence → solution landscape → recommended approach → success metrics. Do NOT use for standalone problem statements, PRDs, or solution briefs alone."
phase: develop
version: "1.0.0"
updated: 2026-04-05
license: Apache-2.0
---

# Product Brief

A product brief is a single document covering the full arc from problem to recommendation. It replaces the separate problem statement + solution brief pair when the team needs one artifact for alignment, stakeholder review, or a go/no-go decision. Typically two to three pages — complete but readable in one sitting.

## Document Structure

Produce the document in this order:

1. Problem Summary
2. Problem Framing Narrative
3. Customer Voice
4. Scale of Impact
5. Business Context
6. Solution Landscape
7. Recommended Approach + Key Features
8. Success Metrics
9. Constraints
10. Open Questions / What Needs to Be Decided

---

## Step-by-Step Instructions

### Step 1 — Problem Summary

Write 2–3 sentences that capture the core problem in plain language. Anyone in the organisation should understand it without context. Then add 2–3 opportunity bullets — each a single sentence naming a distinct user problem within the issue.

- Frame bullets as user problems, not solutions or features
- "Users cannot tell why their limit is low" is correct. "Add an explainer screen" is not.
- The summary + bullets together give a reader the full picture without reading further

### Step 2 — Problem Framing Narrative

Write from the user's first-person perspective:

**I am:** Specific persona — who they are, their context, and why they came to this product. Avoid generic labels ("a busy professional"). Name their situation.

**Trying to:** The desired outcome in one sentence. Outcome, not task.

**But:** The barriers — numbered. Be concrete: dollar amounts, missing UI elements, broken flows. Not "it's confusing" but "there is no explanation of why my limit is $50."

**Because:** The root cause, stated with empathy for both sides. Acknowledge the business logic where it exists, but name why it is invisible to the user.

**Makes me feel:** Emotional impact grounded in evidence — user research, App Store reviews, support tickets. Use what users actually say, not marketing emotions.

### Step 3 — Customer Voice

Pull 3–5 verbatim quotes from real user evidence (App Store reviews, support tickets, user interviews, survey responses). Each quote must be attributed to its source. Include quotes that reflect the typical experience, not only the most extreme reactions.

Format:
> "[Direct quote]"
> — [Source, e.g. App Store review, 1★, March 2026]

### Step 4 — Scale of Impact

Standalone section. Quantify reach and frequency: how many users, how often, what signal confirms the scale. Use percentages, counts, or support volume — not "many users."

### Step 5 — Business Context

Three named sub-sections:

**Strategic alignment:** Connect to company goals, OKRs, or strategy in 1–2 sentences.

**Business impact:** Revenue, retention, growth, or cost implications — quantified where possible.

**Why now:** 2–3 bullets, one sentence each. Name what makes this urgent: regulatory risk, competitive pressure, a product milestone, or a data signal.

### Step 6 — Solution Landscape

Map the 2–4 journey points in the user experience where the product could intervene. Do not recommend yet — this section surfaces the option space for the reader.

Format as a four-column table:

| Journey Point | Current State | Options | Risks |
|---|---|---|---|

- **Journey Point**: Short label (e.g., "Before onboarding", "At limit reveal", "After first advance")
- **Current State**: One italic sentence — what the user experiences today
- **Options**: 2–4 options as dash-bullets. Sub-options (variants) as indented dash-bullets beneath
- **Risks**: 1–3 risks prefixed with "!" — include risks that argue against an option, not just implementation risks

### Step 7 — Recommended Approach + Key Features

A single merged table. Columns: **Priority** | **Journey Point** | **Key Features** | **Rationale**

- **Priority**: Numbered 1 (highest) downward, reflecting urgency and sequencing logic
- **Journey Point**: Matches the label from the Solution Landscape
- **Key Features**: List 1–3 features. Each is a **bold title** followed by a one-sentence description on a new line. Separate multiple features with a blank line. Add "! [risk note]" for any feature with meaningful implementation risk.
- **Rationale**: 1–2 sentences explaining why this priority level, referencing the evidence or constraint that drives it

### Step 8 — Success Metrics

Four-column table: **Metric** | **Target** | **Timeline** | **Why it matters**

- Include a current baseline in parentheses if known: "D1 retention (baseline: 42%)"
- Target should be specific: "+10–15pp" or "≥ 4.2 stars", not "improve"
- Timeline in days or quarters from launch
- Why it matters: one sentence linking the metric to a business or user outcome

After the primary table, add a **Guardrails** sub-section listing 1–2 metrics that must not regress, with thresholds.

### Step 9 — Constraints

Bulleted list of actual constraints — things that shape the solution space. Not open questions or assumptions. Cover:
- Business constraints (e.g., a metric that is also an acquisition driver)
- Technical constraints (e.g., what data is available at what step in the flow)
- Regulatory constraints
- Sequencing dependencies

Each constraint is one sentence. Lead with the category in bold: **Technical:** ...

### Step 10 — Open Questions / What Needs to Be Decided

Two named sub-lists:

**Open Questions** — things you don't know yet; assumptions that need validation before building. Checkbox format.

**What Needs to Be Decided** — named decisions with a named owner and a target date. Checkbox format: `- [ ] [Decision] — Owner: [Name], By: [Date]`

---

## Word Document Generation

If the user asks for a Word document (.docx) output, use the **docx skill** to generate it with the following visual conventions established for this document type:

### Visual Style
- **Title banner**: Dark blue background (#1B3A6B), white 18pt bold title, white 10pt subtitle
- **Section labels**: 8pt bold dark blue (#1B3A6B) uppercase, bottom border in mid-blue (#2E75B6), 12pt space below
- **Body text**: 9pt, 14pt line spacing, black (#000000)
- **Two-column layout**: Use side-by-side tables for Business Context (Strategic / Why Now) and metric key-value pairs
- **Journey table**: Journey Point cell in dark blue (#1B3A6B) with white bold text spanning all 4 columns as a visual anchor row, then options/risks in the data row below
- **Priority table**: First column (Priority) in light blue (#D5E8F0); feature titles bold; risk notes in orange (#C96A00)
- **Metrics table**: Header row dark blue with white text; alternate rows in light grey (#F5F5F5) and white
- **Guardrail rows**: Amber background (#FFF3CD) in the metrics table
- **Font**: Arial throughout
- **Font size helpers**: font size uses half-points (9pt = size: 18); spacing uses twips (9pt spacing = 180)
- **No nested tables**: All layouts use flat table structures only — nested tables cause document corruption

### Node.js / docx-js Conventions
```javascript
const FS = pt => pt * 2;      // font size: half-points
const TW = pt => pt * 20;     // spacing/indent: twips
const DARK_BLUE = "1B3A6B";
const MID_BLUE  = "2E75B6";
const GREEN     = "1A7A4A";
const ORANGE    = "C96A00";
```

---

## Quality Checklist

Before finalising, verify:

- [ ] Problem Summary leads with 2–3 sentences, jargon-free, followed by 2–3 opportunity bullets framed as user problems
- [ ] Problem Framing Narrative is first-person and evidence-grounded — no assumptions stated as facts
- [ ] Customer Voice has 3–5 verbatim quotes with source attribution; includes typical reactions not only extreme ones
- [ ] Scale of Impact is quantified with numbers, not vague qualifiers
- [ ] Business Context has a Why Now section with 2–3 one-sentence bullets
- [ ] Solution Landscape covers all meaningful journey points; each has options AND risks
- [ ] Recommended Approach merges priority, journey point, features, and rationale in one table
- [ ] Each key feature has a bold title + one-sentence description — no vague categories
- [ ] Success Metrics include a why-it-matters column and at least one guardrail metric with a threshold
- [ ] Constraints are actual constraints (shape the solution space), not open questions
- [ ] Open Questions and What Needs to Be Decided are split into two named sub-lists

## Template

See `references/TEMPLATE.md` for the blank template structure.
