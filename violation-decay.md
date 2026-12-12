# Violation Decay Case Study

Generated: 2026-12-12T08:57:54.582491+00:00

## Claim
propguard-provenance-detector cooled from 3 to 0 weekly hits.

This is not a generic benchmark. It is a trend read over Shadow's production
contract-violation log: `state/contract_violations.jsonl`.

## Totals
- Violations logged: 15
- Distinct contracts in log: 11
- Distinct failure modes: 7
- Eligible contracts: 9
- Cooled contracts: 9
- Hotter contracts: 0

## Cooled Guardrails
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| `propguard-provenance-detector` | 3 | 3 | 0 | -3 | -100.0% |
| `live-state-claim-guard` | 2 | 2 | 0 | -2 | -100.0% |
| `tool-result-injection-guard` | 2 | 2 | 0 | -2 | -100.0% |
| `capitulation-flip-gate` | 1 | 1 | 0 | -1 | -100.0% |
| `crypto-price-claim-guard` | 1 | 1 | 0 | -1 | -100.0% |
| `fabricated-verification-claim` | 1 | 1 | 0 | -1 | -100.0% |
| `runtime-activation-claim-gate` | 1 | 1 | 0 | -1 | -100.0% |
| `standing-authority-recital-gate` | 1 | 1 | 0 | -1 | -100.0% |
| `we-built-attribution` | 1 | 1 | 0 | -1 | -100.0% |

## Remaining Hot Spots
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| n/a | 0 | 0 | 0 | 0 | n/a |

## Buyer Use
This is the case-study metric behind the Fabricated-Completion Audit:
mine a live agent's logs, identify unverified completion claims, install
deterministic contracts, then measure whether the same failure family cools.
