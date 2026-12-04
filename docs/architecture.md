# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `neighborhood_delivery_run_planner/server.py` | DR-01 | Loopback entry point and static resource allowlist. |
| `neighborhood_delivery_run_planner/contracts.py` | DR-01 | Define stop windows and travel matrices. |
| `neighborhood_delivery_run_planner/routes.py` | DR-02 | Build exact time and distance labels. |
| `neighborhood_delivery_run_planner/allocation.py` | DR-03 | Choose disjoint driver routes exactly. |
| `neighborhood_delivery_run_planner/oracle.py` | DR-04 | Compare an exhaustive schedule reference. |
| `neighborhood_delivery_run_planner/browser.py` | DR-05 | Build order and route inspection. |
| `neighborhood_delivery_run_planner/verification.py` | DR-06 | Connect offline plan replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
