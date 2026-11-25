# CDCL Boolean SAT Solver

A small offline SAT solver for CNF formulas, using two-watched-literal propagation, first-UIP conflict analysis, non-chronological backtracking, and activity-based branching.

This repository is a standalone Python project. It uses the Python standard library and is designed to work offline.

## Project goals

- Represent literals as signed integers and formulas as clauses.
- Implement two-watched-literal unit propagation.
- Track assignments, decision levels, and implication reasons.
- Learn a clause with first-UIP analysis and backjump to the relevant decision level.
- Use deterministic activity-based variable selection.
- Verify every SAT assignment with an independent clause checker.

## Design boundaries

- Keep parsing/input concerns separate from the solver core.
- Make tie-breaking deterministic so failures are reproducible.
- Return explicit SAT, UNSAT, and supported error outcomes.
- Use exhaustive search only as a small-formula test oracle, not as the main solver.

## Verification plan

The test suite will use deterministic inputs and local temporary files only. It will not require internet access, external services, or third-party packages. Key checks include:

- Unit propagation handles unit, satisfied, and conflicting clauses.
- Learned clauses and backjumps preserve correctness on crafted conflict cases.
- Generated small formulas agree with exhaustive enumeration.
- Every SAT assignment passes the independent verifier.
- The six-pigeon/five-hole formula is proven UNSAT.

## Run tests

From the repository root:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Project structure

```text
src/cdcl_sat/    Python package
tests/               Automated tests
docs/                Detailed specification and design notes
```

The project is licensed under the [MIT License](LICENSE).
