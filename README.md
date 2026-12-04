# Bolão

**A football pool platform for friends and offices, with scoring rules you can write yourself, and exact answers to the question everyone asks in the last rounds: "can I still win?". It proves who is mathematically out, shows the scenario that still lets each person win, and gives everyone's exact chance.**

Every World Cup and every league season, groups of friends run a bolão in a spreadsheet. The scoring rules vary (exact score, right winner, goal difference, bonus questions, double points in the final), and by the last rounds nobody knows who can still win. That question is hard in a precise sense: deciding whether a team can still win a league under the three-points-for-a-win rule is NP-complete, and a pool with exact-score rules is harder still. Bolão answers it exactly, with proof.

## The hard problem

1. **A rules language.** Scoring rules as data: exact score, winner, goal difference, goals of one team, bonus questions, multipliers per stage, and tie-break chains. Every rule set is validated before a pool starts.
2. **Locked predictions.** Predictions close at kickoff and are kept in a hash-chained log, so no one, not even the admin, can change a prediction afterwards without it showing.
3. **Can I still win?** For each participant, a search over the outcomes of the remaining matches that either finds a scenario where they finish first (shown as proof) or proves none exists. Written from scratch as branch-and-bound with flow-based bounds, since the general problem is NP-complete.
4. **Exact chances.** The probability of each participant winning, summed exactly over the remaining outcomes when they are few, and by sampling with error bars when they are many, from match probabilities the group sets.
5. **Live rounds.** Results arrive through an adapter (a fake feed in tests), and every table, elimination and chance updates within a second.
6. **The site.** Groups, invitations, predictions, tables, "what do I need?" scenarios, and the audit log.

## How it is checked

- Elimination answers equal brute force on small pools; every "can still win" comes with a scenario that the scorer confirms.
- Exact chances equal enumeration; sampled chances fall inside their intervals.
- Tampering tests edit the log and must always be caught.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Rules this project follows

- No machine learning: match probabilities are set by the group or derived from simple stated ratings.
- No real money: points only.
- Original name and look; no club or tournament logos.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

TypeScript on Node 22 for the server, the rules engine and the solver, and a TypeScript web front end.

## Setup

```bash
npm test
```

## License

MIT. See [LICENSE](LICENSE).
