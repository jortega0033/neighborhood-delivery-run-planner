# Neighborhood Delivery Run Planner

Small local shop delivery planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8874/ in Chrome.

    python -m neighborhood_delivery_run_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline small-fleet solver with exact time-window routes and checked stop assignments. Extend it to more stops, pickup-and-delivery pairs, pinned stops and saved replans.

**Score.** Count wrong delivered totals, route costs and invalid plans against independent tiny schedules. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove an exact delivery plan with time and capacity checks. Match exact served count and distance on 260 exhaustive tiny plans. The worked three-stop case serves all at distance ten. | 90 | [#1](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/1) |
| 2 | Pickup and delivery pairs. Sixty paired cases preserve precedence and match independent optimums. | 90 | [#9](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/9) |
| 3 | More driver types. Seventy small eligibility and capacity cases match exhaustive schedules. | 89 | [#10](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/10) |
| 4 | Pinned and completed stops. Eighty replans preserve every pinned stop. | 88 | [#11](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/11) |
| 5 | Larger route searches. Fifty generated cases preserve checked bounds and reproducible proof status. | 92 | [#12](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/12) |
| 6 | Dispatch audit bundles. Thirty order sets replay all route and timing evidence. | 93 | [#13](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/13) |

Phase 1 is estimated at 90 engineer hours. The full program is estimated at 542 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/neighborhood-delivery-run-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
