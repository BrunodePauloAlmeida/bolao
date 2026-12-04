# Research notes

Facts checked on 4 December 2026.

## How hard "can still win" is

- The classic baseball elimination problem (wins only) is solved in polynomial time by network flow.
- Under the three-points-for-a-win rule of football, deciding whether a team can still win is NP-complete. Kern and Paulusma give the complexity for every score allocation rule ("The new FIFA rules are hard: complexity aspects of sports competitions", Discrete Applied Mathematics 108(3), 2001, pages 317-323).
- It stays NP-complete even when every team has at most three matches left; with at most two left it is polynomial.
- Kern and Paulusma also treat generalized competitions ("The computational complexity of the elimination problem in generalized sports competitions", Discrete Optimization 1(2), 2004).
- Deciding whether a team can still reach a given position, with tie-breaks, is also NP-complete.

A pool scores predictions instead of matches, with exact-score rules on top, so it is at least as hard. That is why the solver uses branch-and-bound with flow-based bounds and always returns a checkable witness.
