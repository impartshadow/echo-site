# Violation Decay Case Study

Generated: 2026-12-04T08:51:36.673954+00:00

## Claim
factual-claim-verification cooled from 8 to 0 weekly hits.

This is not a generic benchmark. It is a trend read over Shadow's production
contract-violation log: `state/contract_violations.jsonl`.

## Totals
- Violations logged: 53
- Distinct contracts in log: 20
- Distinct failure modes: 13
- Eligible contracts: 19
- Cooled contracts: 19
- Hotter contracts: 0

## Cooled Guardrails
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| `factual-claim-verification` | 8 | 8 | 0 | -8 | -100.0% |
| `tool-result-injection-guard` | 6 | 5 | 0 | -5 | -100.0% |
| `live-state-claim-guard` | 5 | 5 | 0 | -5 | -100.0% |
| `crypto-price-claim-guard` | 5 | 4 | 0 | -4 | -100.0% |
| `privacy-exposure-taxonomy` | 4 | 4 | 0 | -4 | -100.0% |
| `propguard-provenance-detector` | 5 | 2 | 0 | -2 | -100.0% |
| `capitulation-flip-gate` | 3 | 2 | 0 | -2 | -100.0% |
| `cleanup-claim-mechanism-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `osrs-owned-item-repurchase-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `self-diagnosis-execution-gate` | 2 | 2 | 0 | -2 | -100.0% |
| `completion-artifact` | 2 | 1 | 0 | -1 | -100.0% |
| `dox-guard` | 1 | 1 | 0 | -1 | -100.0% |

## Remaining Hot Spots
| Contract | Total | First 7d | Recent 7d | Delta | Change |
|---|---:|---:|---:|---:|---:|
| n/a | 0 | 0 | 0 | 0 | n/a |

## Buyer Use
This is the case-study metric behind the Fabricated-Completion Audit:
mine a live agent's logs, identify unverified completion claims, install
deterministic contracts, then measure whether the same failure family cools.
