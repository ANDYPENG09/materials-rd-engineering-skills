# Twelve readings, three run records

**Synthetic teaching case.** All records and the fictional rule R4 are invented.

> 十二次读数，三批平均都在范围内，能判稳定并算 Cpk 吗？ Can we use the twelve readings as evidence for release?

R4 applies to three consecutive independently mixed coating batches under the same validated dry-film method G1. Each batch requires one start and one end coupon from separate sampled portions, two reads per coupon and a passing session reference. Every coupon mean ± the approved expanded uncertainty (0.2 µm, k = 2) must lie wholly within [9.0, 11.0] µm. An interval entirely outside misses, overlap across an edge is indeterminate. Missing reference means indeterminate. All three batches must meet for the trial. R4 allows record retrieval, no replacement readings.

| Run log / independent mix | Start coupon, µm | End coupon, µm | Session QC |
| --- | --- | --- | --- |
| A | A1 9.8, 10.0 | A2 10.0, 10.2 | pass |
| B | B1 9.4, 9.6 | B2 11.3, 11.5 | pass |
| C | C1 9.7, 9.9 | C2 10.1, 10.3 | missing |

## Evidence decision

**R4 trial missed.** Three independent mixes, six portions, six coupons and twelve reads were recorded. Two mixes have valid checks. Four coupons and eight reads enter the formal comparisons. C remains in the ledger.

| Mix | Coupon means and intervals in µm | R4 assessment |
| --- | --- | --- |
| A | 9.9 [9.7, 10.1] and 10.1 [9.9, 10.3] | Meets on sampled coupons |
| B | 9.5 [9.3, 9.7] and 11.4 [11.2, 11.6] | Misses at B2 even though (9.5 + 11.4)/2 = 10.45 |
| C | 9.8 and 10.2 observed | Indeterminate pending session reference |

Each valid pair has range 0.2 µm and sample SD √(0.02/1) ≈ 0.141 µm. This describes repeat readings. End minus start is +0.2 µm in A and +1.9 µm in B. The two eligible batch means, 10.00 and 10.45 µm, differ by 0.45 µm. That contrast mixes within-run gradients with run effects. No reliable process spread, stability verdict or Cpk follows.

**Next decision.** Trace B2 to its sampling position and review the recorded end-of-run conditions before planning a fresh independent sequence under R4. Retrieve C's original reference for C's disposition. Even a passing check for C cannot erase B2. No automatic release.

**反例。** 若三组来自同一母批分装，上游独立制备数仅为 1。可描述分装差异，无法估计批间标准差。若 R4 是事后拟定的，只能做探索性比较。
