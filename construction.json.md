# construction.json

Classification: known reference reproduced (checker calibration, no novelty claim).

Graph: W(5) from Charles, Farber, Johnson, Kennedy-Shaffer, "Nonpositive eigenvalues of the
adjacency matrix and lower bounds for Laplacian eigenvalues", Discrete Math. 313 (2013)
1441-1451, Section 5 (Theorem 5.1: for k >= 5, W(k) has inertia (C(k,2)+1, 0, k-1)).

Construction: vertices 0..4 form K5. Vertices 5..14 are the 2-subsets of {0,..,4} in
lexicographic order ({0,1}, {0,2}, {0,3}, {0,4}, {1,2}, {1,3}, {1,4}, {2,3}, {2,4}, {3,4});
two of them are adjacent when disjoint; vertex i is adjacent to a pair-vertex when i is in
that pair. Order 15, 45 edges.

Claim: value 1 on the false statement `aekpt` (2 n+ <= n-(n-+1)): inertia (11, 0, 4),
2 n+ = 22 > 4*5 = 20. The same artifact also verifies value 1 on `aekpt-order`
(30 > (15-11)(15-11+3) = 28).

Recorded check with the external graph verifier on these bytes: exit 0, stdout 1,
record {"n": 15, "m": 45, "inertia": [11, 0, 4], "reduced": true, "compared": [22, 20], "decided": 1}.

```json
{"program": "reduced-inertia-strict", "field": "simple-graphs", "instance": "aekpt", "value": 1, "claims": "known", "artifact": {"n": 15, "edges": [[0, 1], [0, 2], [0, 3], [0, 4], [1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4], [5, 12], [5, 13], [5, 14], [6, 10], [6, 11], [6, 14], [7, 9], [7, 11], [7, 13], [8, 9], [8, 10], [8, 12], [9, 14], [10, 13], [11, 12], [0, 5], [0, 6], [0, 7], [0, 8], [1, 5], [1, 9], [1, 10], [1, 11], [2, 6], [2, 9], [2, 12], [2, 13], [3, 7], [3, 10], [3, 12], [3, 14], [4, 8], [4, 11], [4, 13], [4, 14]]}}
```
