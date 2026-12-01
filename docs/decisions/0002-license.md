# D-0002: Licensing Policy

## Title
Apache-2.0 for Code, CC BY 4.0 for Docs, Specs, and Results

## Status
Accepted (2026-12-01)

## Context
KeyRAG comprises engine source code (Rust and C), formal specifications and documentation, published KeyRAG-Bench results, and references to third-party evaluation datasets. Clear licensing is required before making the repository public.

## Options
1. **MIT** for code — permissive and simple, but lacks an explicit patent grant and contributor patent retaliation clause.
2. **GPL / AGPL** for code — strong copyleft, but incompatible with proprietary or permissively licensed host applications embedding `kr-capi` or `kr-engine`.
3. **Apache-2.0** for code, **CC BY 4.0** for documentation, specifications, and published benchmark results, while third-party datasets keep their own licenses.

## Decision
Adopt **Option 3**:
- **Code:** Apache-2.0 (see `LICENSE` and `NOTICE`).
- **Documentation, specifications, and published benchmark results:** CC BY 4.0.
- **Third-party datasets:** retain their respective upstream licenses.

Note: the **KeyRAG** name and the term **"KeyRAG score"** are not licensed under Apache-2.0 or CC BY 4.0; a formal naming policy will follow in a separate document.

## Consequences
- Permissive adoption with explicit patent grant and `NOTICE` attribution requirements for downstream distributors.
- Specifications and benchmark results can be cited and reused with attribution under CC BY 4.0.
- Downstream embedders are not encumbered by copyleft obligations.

## Revisit when
A dual-licensing requirement arises, or when the formal naming/trademark policy for KeyRAG and "KeyRAG score" is finalized.
