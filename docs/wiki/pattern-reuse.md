# Pattern reuse

**Summary**: New apps derive from a reference implementation, standards bind every agent tier, and deviations are recorded as scoped, expiring exceptions or escalated — never improvised.

**Sources**: [Pattern reuse and deviation](../model/pattern-reuse-and-deviation.md).

**Last updated**: 2026-12-11

---

## Reuse

A reference implementation demonstrates every standard and carries a pattern version. Derived children record the version they came from. Security and correctness amendments propagate mandatorily; pattern improvements are opt-in per app.

## Standards

One normative standards document with stable IDs, tiers, status, rule, reason, a pointer to the reference, and live exceptions, plus a capability inventory checked before anything new is built. Every agent entry file carries the binding paragraph ([template](../../templates/agents-md-snippet.md)).

## Tiers

- **Constitutional** (architecture, security, the services seam, data integrity): owner approval.
- **Operational** (naming, formatting, tooling): committee may amend; owner may strike.

## Deviation

- A blocking standard, a needed deviation, or a doc-versus-implementation disagreement is stop-and-escalate. Workers never grant exceptions.
- Exceptions are one case, never precedent, with an approver and an expiry or revisit trigger. Three exceptions against one standard make it a change proposal.
- A standards change is not done until the documentation sweep is done and the reference conforms.

## Related pages

- [App architecture pattern](app-architecture-pattern.md)
- [Planning committee](planning-committee.md)
- [Human gates](human-gates.md)
- [Glossary](glossary.md)
