# Jolien's Skills

Custom Claude Code skills for product management work.

## Install

In Claude Code, run:

```
/plugin install local:/Users/jolienvangaalen/Dropbox/AI Tooling/Jolien's Skills
```

## Skills

### `/product-brief`

Generates an end-to-end product brief spanning problem framing through solution recommendation.

**Triggers automatically when you say:**
- "create a product brief for [problem]"
- "/product-brief"
- "write an E2E product document"

**Output sections:**
1. Problem Summary + Opportunity Bullets
2. Problem Framing Narrative (I am / Trying to / But / Because / Makes me feel)
3. Customer Voice (verbatim quotes)
4. Scale of Impact
5. Business Context (strategic alignment / business impact / why now)
6. Solution Landscape (journey table: journey point | current state | options | risks)
7. Recommended Approach + Key Features (priority table)
8. Success Metrics (with why-it-matters column + guardrails)
9. Constraints
10. Open Questions / What Needs to Be Decided

Optionally generates a Word document (.docx) in the established visual style when asked.
