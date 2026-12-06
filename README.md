# Offline CDCL SAT Solver

Build a complete small-scale SAT solving tool in Python, from DIMACS CNF input through CDCL search, incremental assumptions, proof checking, and readable diagnostics. The project runs offline using only the standard library.

## Project goals

- Parse and validate DIMACS CNF, including comments, clause counts, empty clauses, and malformed input.
- Implement two-watched-literal propagation, implication reasons, first-UIP conflict analysis, and non-chronological backtracking.
- Add VSIDS-style activity, deterministic tie breaking, restart scheduling, and learned-clause database reduction.
- Support repeated solves under assumptions and return a verified failed-assumption core for UNSAT queries.
- Emit a compact DRUP proof for standalone UNSAT results and validate it with a separate checker.
- Report decisions, propagations, conflicts, learned clauses, restarts, and memory-oriented counters.

## Hard engineering challenge

Keep the implication graph, first-UIP analysis, learned clauses, backjump level, and watched-literal state consistent through backtracking and repeated assumption queries. Independently check UNSAT proofs so the result does not rely only on the solver's own search implementation.

## Verification

Use an exhaustive truth-table solver as an oracle for generated small formulas. Independently verify every SAT assignment and every emitted proof. Exercise crafted implication graphs, contradictory assumptions, restarts, clause deletion, malformed DIMACS, and known hard UNSAT formulas.

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

See [the specification](docs/SPECIFICATION.md) for milestones, acceptance criteria, and exclusions. Licensed under the [MIT License](LICENSE).
