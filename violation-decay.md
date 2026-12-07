# Violation Decay Case Study

Generated: 2026-12-07T08:50:54.876281+00:00

## Claim
factual-claim-verification cooled from 7 to 0 weekly hits.

This is not a generic benchmark. It is a trend read over Shadow's production
contract-violation log: `state/contract_violations.jsonl`.

## Totals
- Violations logged: 40
- Distinct contracts in log: 17
- Distinct failure modes: 12
- Eligible contracts: 16
- Cooled contracts: 16
- Hotter contracts: 0

## Cooled Guardrails
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| `factual-claim-verification` | 7 | 7 | 0 | -7 | -100.0% |
| `tool-result-injection-guard` | 6 | 5 | 0 | -5 | -100.0% |
| `live-state-claim-guard` | 5 | 5 | 0 | -5 | -100.0% |
| `crypto-price-claim-guard` | 3 | 3 | 0 | -3 | -100.0% |
| `propguard-provenance-detector` | 3 | 3 | 0 | -3 | -100.0% |
| `capitulation-flip-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `cleanup-claim-mechanism-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `osrs-owned-item-repurchase-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `completion-artifact` | 2 | 1 | 0 | -1 | -100.0% |
| `dox-guard` | 1 | 1 | 0 | -1 | -100.0% |
| `fabricated-verification-claim` | 1 | 1 | 0 | -1 | -100.0% |
| `iterative-cleanup-stop-bar-gate` | 1 | 1 | 0 | -1 | -100.0% |

## Remaining Hot Spots
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| n/a | 0 | 0 | 0 | 0 | n/a |

## Buyer Use
This is the case-study metric behind the Fabricated-Completion Audit:
mine a live agent's logs, identify unverified completion claims, install
deterministic contracts, then measure whether the same failure family cools.
