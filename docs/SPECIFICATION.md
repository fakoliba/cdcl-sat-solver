# CDCL Boolean SAT Solver — Specification

## Purpose

A small offline SAT solver for CNF formulas, using two-watched-literal propagation, first-UIP conflict analysis, non-chronological backtracking, and activity-based branching.

## Functional scope

- Represent literals as signed integers and formulas as clauses.
- Implement two-watched-literal unit propagation.
- Track assignments, decision levels, and implication reasons.
- Learn a clause with first-UIP analysis and backjump to the relevant decision level.
- Use deterministic activity-based variable selection.
- Verify every SAT assignment with an independent clause checker.

## Design constraints

- Keep parsing/input concerns separate from the solver core.
- Make tie-breaking deterministic so failures are reproducible.
- Return explicit SAT, UNSAT, and supported error outcomes.
- Use exhaustive search only as a small-formula test oracle, not as the main solver.

## Test plan

- Unit propagation handles unit, satisfied, and conflicting clauses.
- Learned clauses and backjumps preserve correctness on crafted conflict cases.
- Generated small formulas agree with exhaustive enumeration.
- Every SAT assignment passes the independent verifier.
- The six-pigeon/five-hole formula is proven UNSAT.

## Offline requirements

All core behavior and tests must run locally with Python's standard library. Test data is generated or embedded in the test suite. No network access is required.
