# D-0003: Repository Visibility

## Title
Public Repository Visibility

## Status
Accepted (2026-12-01)

## Context
The repository was initially scaffolded as private (`KitiLab/KeyRAG`) while `PLAN.md`, `SPEC.md`, and licensing were being prepared. Now that the plan, specification, license, and decision records are in place, the repository visibility must be decided.

## Options
1. **Keep the repository private** until Phase 1 or later milestones are implemented.
2. **Make the repository public immediately.**

## Decision
Adopt **Option 2**: make `KitiLab/KeyRAG` public now. KeyRAG aims to become an open standard for native AI retrieval and benchmarking, and developing in the open builds trust in both the specification and benchmark methodology.

## Consequences
- All commits, specs, decision records, and benchmark harnesses are publicly visible from Phase 0 onward.
- Contributors and reviewers must strictly avoid committing secrets, proprietary datasets, or unverified claims.

## Revisit when
Sensitive material (such as embargoed security disclosures or private partner artifacts) is ever needed and cannot be kept out-of-band.
