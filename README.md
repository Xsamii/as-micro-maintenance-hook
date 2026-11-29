# Maintenance cross-system hook

Training task **AS-MICRO**: implement one handover between Maintenance and a neighbouring system so one customer action reaches both.

**Status:** planning scaffold. The hook and executable tests have not been implemented.

## Start here

1. Read [the epic](../../issues/1) for scope, work items and acceptance criteria.
2. Complete [the handover design](docs/handover.md) using the actual source systems and contracts.
3. Implement the selected handover on a task branch.
4. Add the boundary test described in [tests/README.md](tests/README.md).
5. Open a pull request linked to the epic with the implementation, test, run instructions and limitations.

## Required training submission

A public **pull request link containing the hook and its test**. The repository link alone is not the completed assignment.

The neighbouring system, customer action and stack are intentionally undecided until the existing systems are identified. Use mock data for training; keep credentials and production data out of this repository.

## Files

- `docs/handover.md`: scope, contracts, ownership, failure behaviour and verification plan.
- `tests/README.md`: test expectations and evidence checklist.
- [Epic #1](../../issues/1): delivery and review tracking.
