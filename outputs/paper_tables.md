# Reproduced numbers next to the paper

Every NDCG@10 in Tables II to V and VII to IX is reproduced to four decimals except three values that
differ by 0.0001. Those come from ties between books with equal scores (different editions of one
book), whose order can depend on the NumPy version. iALS and BPR-MF are trained with several threads,
so their numbers can move slightly between runs. Together these two effects move a few P@10, R@10 and
F1@10 values by up to 0.0003 (recall of BPR-MF) and BPR-MF without leakage by 0.0001.

## Table II (NDCG@10, held-out)

| | paper | reproduced | difference |
|---|---|---|---|
| BPR-MF | 0.0116 | 0.0116 | +0.0000 |
| iALS | 0.0330 | 0.0330 | +0.0000 |
| CF w/o Ebbinghaus | 0.0394 | 0.0394 | +0.0000 |
| ItemKNN | 0.0446 | 0.0446 | +0.0000 |
| Hybrid (FastText) | 0.0629 | 0.0629 | +0.0000 |
| Hybrid (SBERT) | 0.0637 | 0.0637 | +0.0000 |

## Table II (P@10 / R@10 / F1@10, held-out)

| | paper | reproduced | difference |
|---|---|---|---|
| BPR-MF P@10 | 0.0058 | 0.0058 | +0.0000 |
| BPR-MF R@10 | 0.0165 | 0.0162 | -0.0003 |
| BPR-MF F1@10 | 0.0078 | 0.0077 | -0.0001 |
| iALS P@10 | 0.0148 | 0.0149 | +0.0001 |
| iALS R@10 | 0.0487 | 0.0487 | +0.0000 |
| iALS F1@10 | 0.0211 | 0.0211 | +0.0000 |
| CF w/o Ebbinghaus P@10 | 0.0179 | 0.0179 | +0.0000 |
| CF w/o Ebbinghaus R@10 | 0.0548 | 0.0547 | -0.0001 |
| CF w/o Ebbinghaus F1@10 | 0.0246 | 0.0246 | +0.0000 |
| ItemKNN P@10 | 0.0200 | 0.0200 | +0.0000 |
| ItemKNN R@10 | 0.0608 | 0.0608 | +0.0000 |
| ItemKNN F1@10 | 0.0275 | 0.0275 | +0.0000 |
| Hybrid (FastText) P@10 | 0.0280 | 0.0280 | +0.0000 |
| Hybrid (FastText) R@10 | 0.0791 | 0.0792 | +0.0001 |
| Hybrid (FastText) F1@10 | 0.0373 | 0.0373 | +0.0000 |
| Hybrid (SBERT) P@10 | 0.0285 | 0.0285 | +0.0000 |
| Hybrid (SBERT) R@10 | 0.0803 | 0.0803 | +0.0000 |
| Hybrid (SBERT) F1@10 | 0.0379 | 0.0379 | +0.0000 |

## Table III (ablation, NDCG@10)

| | paper | reproduced | difference |
|---|---|---|---|
| CF w/o Ebbinghaus | 0.0394 | 0.0394 | +0.0000 |
| CF + Ebbinghaus | 0.0557 | 0.0557 | +0.0000 |
| CF + AR | 0.0619 | 0.0619 | +0.0000 |
| Hybrid (SBERT) | 0.0637 | 0.0637 | +0.0000 |

## Table IV (decay placement, NDCG@10)

| | paper | reproduced | difference |
|---|---|---|---|
| CF, AR, SBERT (proposed) | 0.0637 | 0.0637 | +0.0000 |
| CF, AR (as in Yang) | 0.0627 | 0.0627 | +0.0000 |
| AR only | 0.0549 | 0.0549 | +0.0000 |
| CF only (as in Mahesh) | 0.0547 | 0.0547 | +0.0000 |
| SBERT only (as in Yan) | 0.0475 | 0.0475 | +0.0000 |
| None | 0.0454 | 0.0454 | +0.0000 |

## Table V (SBERT vs FastText, NDCG@10)

| | paper | reproduced | difference |
|---|---|---|---|
| SBERT only | 0.0168 | 0.0167 | -0.0001 |
| FastText only | 0.0093 | 0.0094 | +0.0001 |
| CF + text (SBERT) | 0.0581 | 0.0581 | +0.0000 |
| CF + text (FastText) | 0.0569 | 0.0569 | +0.0000 |
| Hybrid (SBERT) | 0.0637 | 0.0637 | +0.0000 |
| Hybrid (FastText) | 0.0629 | 0.0629 | +0.0000 |

## Table VI (leakage-free NDCG@10)

| | paper | reproduced | difference |
|---|---|---|---|
| Hybrid (SBERT) | 0.0343 | 0.0343 | +0.0000 |
| CF + Ebbinghaus | 0.0315 | 0.0315 | +0.0000 |
| ItemKNN + Ebbinghaus | 0.0284 | 0.0284 | +0.0000 |
| ItemKNN | 0.0230 | 0.0230 | +0.0000 |
| CF w/o Ebbinghaus | 0.0212 | 0.0212 | +0.0000 |
| BPR-MF | 0.0077 | 0.0076 | -0.0001 |
| SBERT only | 0.0168 | 0.0167 | -0.0001 |

## Table VII (validation NDCG@10, hybrid with one beta)

| | paper | reproduced | difference |
|---|---|---|---|
| 90 | 0.0617 | 0.0617 | +0.0000 |
| 180 | 0.0633 | 0.0633 | +0.0000 |
| 365 | 0.0609 | 0.0609 | +0.0000 |
| 730 | 0.0564 | 0.0564 | +0.0000 |
| 1460 | 0.0522 | 0.0522 | +0.0000 |
| 2920 | 0.0489 | 0.0489 | +0.0000 |
| no decay | 0.0438 | 0.0438 | +0.0000 |

## Table VIII (proposed hybrid, ratings kept)

| | paper | reproduced | difference |
|---|---|---|---|
| 1 | 0.0459 | 0.0458 | -0.0001 |
| 3 | 0.0559 | 0.0559 | +0.0000 |
| 5 | 0.0590 | 0.0590 | +0.0000 |
| all | 0.0637 | 0.0637 | +0.0000 |

## Table IX (proposed hybrid, NDCG@10)

| | paper | reproduced | difference |
|---|---|---|---|
| Books | 0.0637 | 0.0637 | +0.0000 |
| kindle_store | 0.0697 | 0.0697 | +0.0000 |
| cds_and_vinyl | 0.0485 | 0.0485 | +0.0000 |
