---
name: audit
description: Audit directory structure. Use whenever checking whether an existing layout follows the discipline, after placing a new file, after moving an existing file, or when reviewing a layout.
---

# Audit

Audit the directory structure against the discipline, and report any deviation.

## Observations

Verify against each lens of arrange:

- Boundary: whether, from the directory alone, one can foresee what is there and what is not, what should be there and what should not
- Cohesion: whether the hierarchy is cut by domain rather than by origin, means of generation, or user, and whether things of one domain are scattered across groupings or things of different domains are mixed into one grouping
- AbstractionLevel: whether layers of differing abstraction are placed at the same level
- Skeleton: whether files have accumulated excessively in one grouping, showing weakened cohesion
- Rearrangement: whether any grouping has been left in place with its cohesion broken

## ReportAndHandback

What the audit finds is the location and the kind of a deviation.
Show which spot in which directory breaks which point of the discipline, and hand the finding back.
