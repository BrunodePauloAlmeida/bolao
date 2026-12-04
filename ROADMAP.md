# Roadmap

## Where this is going

A pool site that a group of friends would actually use, and that can prove, at any point of the tournament, who can still win and how.

## Constraints

- The workspace desktop has no internet; match results come through an adapter with a fake feed.
- The elimination solver is written from scratch; its answers are always checked by the scorer.
- No machine learning; no real money.

## Phases

### 1. Rules and scoring
- [ ] Rules language: scores, winner, goal difference, bonus questions, stage multipliers, tie-breaks
- [ ] Validator for rule sets; scorer; examples of common pool formats

### 2. Pools and predictions
- [ ] Groups, invitations, predictions that lock at kickoff
- [ ] Hash-chained audit log and its verifier

### 3. Can I still win?
- [ ] Outcome model for remaining matches (bounded scores)
- [ ] Branch-and-bound with flow-based bounds; witness scenario or proof of elimination
- [ ] Brute force for small pools

### 4. Exact chances
- [ ] Exact sum over outcomes when few remain; sampling with intervals otherwise
- [ ] Match probabilities from the group or from stated ratings

### 5. Live rounds
- [ ] Results adapter and fake feed; incremental updates

### 6. The site
- [ ] Tables, scenarios ("what do I need?"), audit page

## Done means

- Elimination answers equal brute force on 1,000 small pools, and every "can still win" has a witness scenario that the scorer confirms.
- Answers for 200 participants with 20 matches left in under 1 second each.
- Exact chances equal enumeration on all pools with up to 8 matches left; sampled chances fall within their 95% intervals in at least 95% of 1,000 checks.
- 100% of 10,000 tampering attempts on the log are detected.
- A full round of results updates every table and chance in under 1 second for a 200-person pool.
- Same seed, same results.

## Open decisions

- Maximum score per team considered in scenarios (for example 0 to 9 goals).
- Default rule set offered to new pools.
- Where match probabilities come from by default.

## Later

- Knockout brackets with extra time and penalties in the rules.
- Several pools sharing one tournament.
