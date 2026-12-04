# End-to-End Additive Fair Division, Ordered-Instance MMS Reduction, Constructive 1/2-MMS Bag-Filling, Discrete Abel/Slot/Markov Potential Laws, and General Non-Tight Exact-MMS Certification in Lean 4

Machine-checked Lean 4.36.0 formalization and AST-audited zero-float verification / branch-and-bound exact-MMS certification suite accompanying **ARR-2026-41TR9NBJVV9QKVP1 (v2)** by Lluis Eriksson (`editor@airr.science`).

## Highlights
- **24 zero-dependency Lean 4.36.0 theorems** (`lean/FairDivisionMMSV2.lean`, 1,349 lines, `-DwarningAsError=true`, `0 sorry`, `0 native_decide`, audited via `lean/AuditAxioms.lean`: 16 `{propext, Quot.sound}`, 8 `{propext, Classical.choice, Quot.sound}`):
  1. **Exact Partition & MMS Theory:** Universal goods upper bound & chores average/max-item lower bounds, tight-witness optimality, and explicit formally proved non-tight instance (`n=2`, `[2,2,2]`, `MMS <= 2 < 3 = floor(V/2)`).
  2. **End-to-End Algorithmic Fair Division:** Universal single-item valid reduction (`goods_valid_reduction_single_item`), Barman–Krishnamurthy / Bouveret–Lemaître ordered-instance reduction lift (`ordered_reduction_lift`), and total well-founded executable `1/2`-MMS greedy bag-filling allocator (`bagFillGoods_half_mms_sound`).
  3. **Arbitrary-Length Discrete Potential Laws:** General and zero-offset Abel summation on `List Int`, deadline-slot strict monotonicity & cleared-integer prefix reserve with explicit positivity preconditions, dual-price double-summation on `List Nat`, and list-level Markov tail bound.
  4. **General Non-Tight Exact-MMS Branch-and-Bound Pruning Soundness:** Average-bound & single-bin deficit pruning for goods (`bnb_goods_avg_prune_sound`, `bnb_goods_single_bin_prune_sound`) and overflow/average pruning for chores (`bnb_chores_bin_overflow_prune_sound`, `bnb_chores_avg_prune_sound`).
- **Zero-float AST-audited Python verifier (`scripts/verify_mms_v2.py`):** 4,749 AST nodes, 0 float/division/external-library violations; certifies 6 goods instances (5 strictly non-tight, up to 46,790 verified BnB nodes), 4 chores instances (3 strictly non-tight), and scale benchmarks up to `n = 100` agents, `m = 1,000` items.
- **Adversarial red-team suite (`tests/test_redteam.py`):** 8 test suites rejecting AST float tampers, forged BnB proof trees (incomplete branch coverage, fake prunes), and live Lean 4.36.0 + 24-theorem axiom audit.

## Reproduce Everything
```bash
cd lean
lean -DwarningAsError=true -o FairDivisionMMSV2.olean FairDivisionMMSV2.lean
LEAN_PATH=. lean AuditAxioms.lean
cd ..
python3 scripts/verify_mms_v2.py
python3 tests/test_redteam.py
```

## License
- Code & Lean proofs: MIT (`LICENSE`)
- Manuscript (`paper/ARR-2026-41TR9NBJVV9QKVP1-v2.pdf`): CC-BY-4.0
