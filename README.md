# CAIN-42 service — mcts-engine

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Monte-Carlo tree search planner with a bounded, inspectable policy.

**Status:** prototype service · **tests:** 2 test files, `============================== 18 passed in 2.70s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| POST | `/search` |
| POST | `/bandit` |
| POST | `/minimax` |
| POST | `/policy-gradient` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 18 passed in 2.70s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
