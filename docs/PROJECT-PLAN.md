# Neighborhood Delivery Run Planner

Phase 1 of [the program](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Fit delivery promises | Evaluate windows, service, depot return and load | The worked case serves three |
| See a shared route plan | Use each stop at most once across driver routes | The checked distance is ten |
| Share dispatch offline | Export checked times and input revision | The saved view reproduces the download |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable inputs and exact results. Exports retain the source revision.

Phase 1 uses up to 12 stops and three drivers. Travel time and distance are integer matrices entered locally. All goods start at the depot. A capped run reports an unfinished result.

### Core method

1. Each stop has load, an allowed service interval and a service length. A driver starts and ends at the depot with a fixed shift and load limit. Depart from a stop after its service ends, and wait when arrival comes before a window opens. Require service completion and return to fit the relevant windows.
2. Build routes per driver using a subset state with last stop and a Pareto set of finish time and distance. Earlier finish and no higher distance dominate strictly worse labels for the same subset and final stop. Preserve deterministic edge keys on exact duplicate labels. Close every valid route back to the depot.
3. Choose one route or idle option per driver by subset DP. Maximize distinct served stops, then minimize travel distance. Verify the whole schedule independently for stop reuse, time, shifts, load and reported distance. A stopped search cannot publish a proof.
4. Compare with permutation and partition enumeration on 260 tiny cases and verify one pinned twelve-stop case with a hand-derived distance bound.

### Data contracts

- Schedule has stop IDs, integer load and time fields, drivers and full directed travel matrices.
- A result has ordered routes, arrival and completion times, served count, distance, exact or unfinished status and revision.

### Local workflow and failure boundaries

Open the three-stop dispatch, see the two driver routes and export the checked result. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A, B and C are at positions 1, 3 and 4 on a line. Each stop has load and service length one. The service windows are A from 0 to 3, B from 0 to 5 and C from 4 to 12, with completion allowed at the end. Both drivers start at zero, return by twelve and carry two units. Sending one driver to B then C and one to A serves all three for distance ten.
2. With one driver and capacity two, A then B serves two and costs six. A close time of two still accepts a completion exactly at two.
3. DR-Large uses positions one to twelve, three capacity-four drivers, unit service and [0,60] windows. Absolute position difference is time and distance. The exact distance is 48 by grouping four consecutive stops per route.

Match exact served count and distance on 260 exhaustive tiny plans. The worked three-stop case serves all at distance ten.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/1) lists the finish line. Estimated effort is 90 engineer hours.

1. Match exact served count and distance on 260 exhaustive tiny plans. The worked three-stop case serves all at distance ten.
2. Verify each route and reject a repeated stop or a late return independently.
3. Solve the pinned 12-stop case at distance 48 within 90 seconds on recorded CPU hardware. In offline Chrome, save, reopen and export the same checked plan.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 DR-01 Define stop windows and travel matrices | The current scaffold | 13 |
| 2 | #3 DR-02 Build exact time and distance labels | #2 DR-01 | 17 |
| 3 | #4 DR-03 Choose disjoint driver routes exactly | #3 DR-02 | 18 |
| 4 | #5 DR-04 Compare an exhaustive schedule reference | #2 DR-01 | 16 |
| 5 | #6 DR-05 Build order and route inspection | #4 DR-03 | 13 |
| 6 | #7 DR-06 Connect offline plan replay and export | #5 DR-04, #6 DR-05 | 13 |

Freeze inputs in DR-01. The engine follows DR-02 and DR-03. Reference work in DR-04 can start after input format is fixed. The browser and verification tickets bring the results together.
