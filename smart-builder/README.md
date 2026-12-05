# Smart Builder benchmarks (QStream)

Smart Builder learns the repeated structure in your files once, stores it as a small shared **profile**, and then every new file
can be stored without repeating that structure. It works with QSwift and with all six standard compressors in Qompress.

## Headline results

Test: 100 generated cloud-event JSON files (~4.7 KB each); 80 disjoint training files. Training and test files never overlap. Every file was restored and checked.

| Compressor | Without profile | With Smart Builder | Smaller per file | Whole batch, profile counted once |
|---|---:|---:|---:|---:|
| QSwift Maximus | 71.15% | **89.65%** | **64.12%** | 86.91% |
| Zstandard 19 | 71.05% | **87.94%** | **58.35%** | 86.53% |
| QSwift Turbo | 69.50% | **86.88%** | **56.97%** | 84.14% |
| Zstandard 3 | 69.50% | **85.20%** | **51.47%** | 83.79% |
| zlib 6 | 70.81% | **85.11%** | **49.01%** | 83.70% |
| Brotli 5 | 73.04% | **80.91%** | **29.18%** | 79.50% |
| gzip 6 | 70.55% | **79.74%** | **31.21%** | 78.33% |
| QSwift Flash | 56.31% | **72.68%** | **37.47%** | 69.94% |
| LZ4 | 55.41% | **71.53%** | **36.16%** | 70.12% |
| Snappy | 56.65% | **71.65%** | **34.61%** | 70.24% |

The last column is the honest storage total: all files **plus** the shared profile (≈6.5 KB, plus a 6.1 KB
QSwift companion where used). The more files share one profile, the closer the batch saving gets to the per-file figure.

Earlier QStream study (`results/cloud-events-totals.csv`): 100 generated cloud-event files; 80 separate training files, 9 compressors, all 900 outputs verified.

## What is in this folder

| Path | Contents |
|---|---|
| `results/profile-results-by-compressor.csv` | Latest per-compressor totals with profile cost |
| `results/cloud-events-totals.csv` | Earlier 9-compressor study totals |
| `results/cloud-events-per-file.csv` | All 900 per-file results with SHA-256 |
| `templates/my-results-template.csv` | Blank sheet for your own run |

## Add your own benchmark

1. Split your sample files into two separate groups: **training** (to build the profile) and **test** (never seen in training).
2. Build a profile from the training group (owner area **Smart bench**, or the evaluation toolkit you were given).
3. Compress the test group with and without the profile, using the same compressor and level.
4. Fill in `templates/my-results-template.csv` and save it here as `YYYY-MM-DD-<dataset>-<compressor>.csv`.
5. Add a `.md` note: data type, training and test counts, profile size, compressor and level, machine.
6. When quoting a whole-batch saving, add the profile size once. Keep the profile itself and your sample files private.

© 2026 Qytte · All Rights Reserved · https://qytte.com
