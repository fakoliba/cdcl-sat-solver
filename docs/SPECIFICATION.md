# Offline CDCL SAT Solver — Specification

## Goal

Implement a deterministic, inspectable SAT solver that demonstrates modern conflict-driven search and produces independently checkable results. It targets educational and bounded offline workloads, not competition-scale performance.

## Functional scope

1. **DIMACS input:** parse `p cnf` headers, comments, signed integer literals, zero-terminated clauses, empty clauses, and exact declared counts. Report malformed variables, missing terminators, and count mismatches with useful locations.
2. **Watched propagation:** implement two watched literals, a trail, decision-level boundaries, propagation queue, and reason clause for each implied assignment.
3. **Conflict analysis:** analyze implication graphs using first-UIP resolution, learn an asserting clause, calculate its backjump level, and assert the learned clause after backtracking.
4. **Branching and restarts:** use deterministic VSIDS-style activity with heap or lazy-heap updates, configurable decay, a seeded tie policy, and a documented restart schedule.
5. **Clause database:** track learned clause activity/use, perform bounded reduction while preserving locked reason clauses, and maintain watch invariants after deletion.
6. **Incremental assumptions:** permit multiple solve calls over one base formula with assumptions. Return SAT models or a failed-assumption core for UNSAT queries. Repeated calls must not leak temporary assignments or corrupt the base formula.
7. **Proof output and checker:** for standalone UNSAT solves, optionally emit a DRUP sequence. Implement a separate checker that validates each added clause by reverse unit propagation and confirms the final empty clause.
8. **Results and diagnostics:** return explicit SAT, UNSAT, or input/resource-limit outcomes. For SAT, verify the assignment against original clauses. Report deterministic counters for decisions, propagations, conflicts, restarts, learned clauses, and reductions.

## Hard engineering challenge

Maintain consistency among the implication trail, reason graph, first-UIP learned clause, watch lists, backjump operation, and assumption boundaries. Then independently validate the UNSAT proof with a checker that does not call the CDCL search code. This tests both solver correctness and result auditability.

## Milestones

1. Implement DIMACS parsing, clause representation, brute-force oracle for small formulas, and SAT assignment verification.
2. Add watched-literal propagation, decisions, trail, and backtracking.
3. Implement first-UIP analysis, learned clauses, activity branching, and restart logic.
4. Add safe database reduction, repeated assumption solves, and failed-assumption cores.
5. Add DRUP output/checking, CLI, statistics, and generated differential tests.

## Acceptance criteria

- DIMACS parser accepts valid inputs and rejects malformed headers, variables, counts, and unterminated clauses deterministically.
- Two-watch propagation handles unit, satisfied, conflicting, and backtracked clauses without missing a unit or conflict.
- Every conflict produces a valid asserting learned clause and backjump level; crafted cases exercise multiple decision levels.
- Clause reduction never removes a clause currently serving as an assignment reason and preserves correctness after watch-list updates.
- Repeated assumption queries return correct SAT/UNSAT results and a core that is itself sufficient to make the base formula UNSAT.
- Every SAT result satisfies all original clauses.
- The independent DRUP checker accepts valid solver proofs and rejects altered or truncated proofs.
- Generated small formulas agree with exhaustive enumeration; a six-pigeon/five-hole instance returns UNSAT within a documented resource budget.
- Seeded runs return reproducible outcomes and search counters.

## Constraints and exclusions

Use Python's standard library only; no network access or external SAT libraries. Bound formula sizes and expose a resource limit. Proof output is for standalone UNSAT queries without assumptions unless an assumption encoding is explicitly implemented. Weighted MaxSAT, pseudo-Boolean constraints, parallel search, preprocessing beyond documented unit simplification, and competition performance are out of scope.

## Test approach

Use `unittest`, deterministic generated formulas, a small independent exhaustive oracle, and hand-crafted implication graphs. Test parser boundaries, watch movement, conflict analysis, backjumping, restarts, safe clause deletion, assumption isolation, core sufficiency, assignment verification, and proof checker mutation cases.
