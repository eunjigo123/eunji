# ML Project v4.2 — STEP128 FINAL

Date: 2026-12-18 (Asia/Seoul)  
Final decision: preserve and submit the original R5 `RS482` package; reject STEP128 V3Blend10 promotion

## Final result

| Evaluation | R5 Clean | R5 Noise | Decision meaning |
|---|---:|---:|---|
| Branch-safe development OOF, 29,698 rows | 95.59593742% | 95.55509037% | conservative reproducible development estimate |
| Historical holdout, 7,417 rows | **95.99715431%** | **95.97302516%** | highest final validation result; previously used source, not a fresh blind test |
| Official ranking | unknown | unknown | only the professor's hidden evaluation can determine it |

The historical research peak of 95.75843448% belongs to STEP104.1 intermediate evidence. Its complete standalone FFT64 inference graph is unavailable, so it is not the final submission model and is not substituted for the verified R5 package.

The 99.5% target was not reached in an admissible validation. No leaked four-branch development average is reported as performance.

## Source review

All 20 attached project sources were inventoried and hashed. The four ZIP files passed archive integrity testing. The three notebooks passed JSON parsing and their source cells were inspected. Text was extracted from all 13 PDFs and indexed in `document_content_audit.csv`.

The release archive was given priority:

- 8 sessions and 37,115 rows were read directly from the CSV files.
- Every row has exactly 64 FFT features; `segment` was excluded from prediction input.
- Class totals match the problem statement: Asphalt 5,063, Gravel 19,812, Snow 12,240.
- The evaluator accepts only `predict(X)` with nonnegative finite `(N,64)` input and three string labels.
- Hidden frames come from held-out portions of the same sessions, are shuffled, and therefore cannot use time order or session ID at inference.

Exact source identities and per-session hashes are in `source_inventory.csv` and `release_inventory.csv`.

## Final experiment

The original archive already contained a dormant, fully executable V3Blend10 route. STEP128 activated it only in a separate candidate copy; the original R5 archive and submitted configuration were not modified.

### Fold-safe development comparison

| Model | Clean macro-F1 | Clean errors | Noise macro-F1 | Noise errors |
|---|---:|---:|---:|---:|
| R5 RS482 | 95.59593742% | 1,594 | 95.55509037% | 1,608 |
| STEP128 V3Blend10 | 95.60074939% | 1,592 | 95.56773743% | 1,603 |

The candidate improved pooled development macro-F1 by only +0.004812 and +0.012647 percentage points. It reduced Gravel errors but increased Snow errors, so the improvement was not balanced.

### Frozen historical holdout comparison

The candidate was frozen before this comparison. Noise uses the same fixed seed 120 condition as the prior R5 holdout audit.

| Model | Clean macro-F1 | Clean errors | Noise macro-F1 | Noise errors |
|---|---:|---:|---:|---:|
| **R5 RS482** | **95.99715431%** | **361** | **95.97302516%** | **363** |
| STEP128 V3Blend10 | 95.9857% | 362 | 95.9508% | 365 |

V3Blend10 lost one Clean frame and two Noise frames versus R5. Because it failed both holdout conditions, it was rejected. No further threshold or ratio adjustment was made after observing the holdout.

## Independent FFT64 execution and checker

The STEP128 candidate was still executed end-to-end to verify that the rejection was based on performance rather than a broken package:

- 37,115 Clean plus 37,115 Noise inputs: 74,230 predictions.
- Runtime: 114.42 seconds in the audit environment.
- Reverse-order probability difference: 0.
- Chunk-7 maximum probability difference: 5.883e-11; label changes 0.
- Singleton maximum probability difference: 2.358e-10; label changes 0.
- Professor checker passed for both the preserved R5 and candidate package.
- R5 checker sample: accuracy 97.50%, macro-F1 97.78%; sample value is format-only and not ranking evidence.

## LOSO and Guard-gap interpretation

Previously completed stress tests remain the applicable evidence because STEP128 did not refit Base5 and pair teachers:

- Full-session LOSO remains materially weaker, with the historical Snow 144553 session the principal bottleneck.
- Guard-gap results are much closer to development OOF but still below the 99.5% target.
- An exact V3Blend10 LOSO/Guard-gap claim would require retraining all Base5, Meta35, RS482 and pair-teacher ancestors within every stress scope. Reusing the frozen broad-scope teachers would not be a valid stress test, so no fabricated STEP128 LOSO/Guard number is reported.

## Leakage controls

- Prediction input is FFT64 only.
- Session and segment are used only to audit splits.
- The official checker sample is excluded from training and model selection.
- Four-branch predictions on rows seen by three branches can exceed 99%, but that is a leakage diagnostic, not OOF performance.
- No hidden ranking labels, query identifiers, internet inference, or prediction-time fitting are used.
- The historical holdout has been used in earlier work and is therefore identified honestly as non-blind.

## Final submission decision

Use the byte-preserved original R5 ZIP with SHA-256:

`ff6a86fb894c2444bfe3c9d6f2aaa4f5ab5c4491dcbe06fb36f8fd10b21d05b7`

Its internal 59-file manifest was verified in STEP127, its fold-safe OOF was reproduced exactly, and its checker passed again in STEP128. This is the strongest defensible final choice: the only executable alternative that improved development OOF failed the frozen holdout, while higher historical numbers lack a complete standalone inference graph.

## Files

- `2457023_KoEunji_STEP128_FINAL.zip`: byte-preserved R5 submission ZIP.
- `V42_STEP128_FINAL.zip`: final submission package plus STEP128 evidence.
- `V42_STEP128_RECORDS.zip`: lightweight audit scripts and results.
- `results/source_inventory.csv`: all attached source hashes and integrity state.
- `results/document_content_audit.csv`: PDF/notebook content extraction audit.
- `results/release_inventory.csv`: eight release-session row, segment and hash audit.
- `results/fold_safe_metrics.csv`: R5 versus candidate OOF.
- `results/historical_holdout_metrics.csv`: frozen holdout decision.
- `results/full_inference_audit.json`: independent inference and batch invariance.

