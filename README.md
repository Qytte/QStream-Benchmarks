# QStream Benchmarks - Trained Profiles for Every Compressor

Measured, reproducible benchmarks for **QStream**, Qytte's licensed profile technology, and its **Smart Builder** trainer.
Website: [qytte.com/qstream](https://qytte.com/qstream) · Licensing: [qytte.com/licensing](https://qytte.com/licensing)

QStream learns the repeated structure of one type of data — orders, logs, events, sensor readings - once, and stores it in a small fixed **profile**.
Every later file or message of that type is stored without repeating that structure. It works with **all nine compressors**: QSwift Flash, Turbo and Maximus, and the six standard compressors in Qompress. Every file still restores on its own, and anything unusual is kept in its normal form, so output never grows.

| Study | Scale | Headline |
|---|---|---|
| **1. Live stream feeds** | 6 feeds, 12,000 test messages, 3,000 training | **79.44%** total reduction, **0 fallbacks** |
| **2. Profiles across compressors** | 10 compressor settings × 100 files | QSwift Maximus **71.15% → 89.65%**, **64.12% smaller** per file |
| **3. Nine-compressor container study** | 9 compressors × 100 files (900 outputs) | Every compressor smaller with its profile, every output verified |
| **4. Smart Builder business batches** | 6 data types, 1,200 training / 300 test files | Up to **87.7%** reduction (XML invoices) |

In total about **14,800 verified test encodings** across four studies.

---

## Advantages at a glance

- **Works with the compressor you already use**: Zstandard, Brotli, LZ4, zlib, gzip, Snappy or QSwift — choose per file, or let `auto` keep the smallest verified result.
- **Big gains on small files**: chat messages go from 28.1% to **71%** reduction; webhook events from 38.4% to **82.1%**.
- **Zstandard 19 + QStream: 87.94%** reduction on cloud events, 58.35% smaller than Zstandard 19 alone.
- **Every message independently restorable** — no shared stream state, no waiting for a block to fill.
- **Profiles are fixed one-time files** with content-derived IDs: they never grow, and you can have as many as you need.
- **Zstandard and zlib dictionary export** — use a profile inside your existing code with no new file format.
- **Native C, Node and Python SDKs** read and write the same files.

---

## Study 1 - Live stream feeds

Profile trained on 500 messages per feed, tested on 2,000 different messages. Feeds are generated to match common formats.

| Feed | Test messages | JSON bytes | QStream bytes | Reduction |
|---|---:|---:|---:|---:|
| IoT sensor telemetry | 2,000 | 211,984 | 30,737 | **85.50%** |
| Payment webhooks | 2,000 | 343,475 | 125,671 | **63.41%** |
| Structured application logs | 2,000 | 369,508 | 71,496 | **80.65%** |
| Product analytics events | 2,000 | 309,864 | 55,974 | **81.94%** |
| E-commerce orders | 2,000 | 415,629 | 66,709 | **83.95%** |
| Fleet GPS tracking | 2,000 | 253,593 | 40,805 | **83.91%** |
| **Total** | **12,000** | **1,904,053** | **391,392** | **79.44%** |

## Study 2 - Profiles across every compressor

100 generated cloud-event JSON files (~4.7 KB each); 80 disjoint training files. Measured 2026-11-25.

| Compressor | Without profile | With QStream | Smaller per file | Average stored file |
|---|---:|---:|---:|---:|
| **QSwift Maximus** | 71.15% | **89.65%** | **64.12%** | 486 B |
| Zstandard 19 | 71.05% | **87.94%** | **58.35%** | 566 B |
| **QSwift Turbo** | 69.50% | **86.88%** | **56.97%** | 616 B |
| Zstandard 3 | 69.50% | **85.20%** | **51.47%** | 694 B |
| zlib 6 | 70.81% | **85.11%** | **49.01%** | 698 B |
| Brotli 5 | 73.04% | **80.91%** | **29.18%** | 896 B |
| gzip 6 | 70.55% | **79.74%** | **31.21%** | 950 B |
| **QSwift Flash** | 56.31% | **72.68%** | **37.47%** | 1,282 B |
| LZ4 | 55.41% | **71.53%** | **36.16%** | 1,335 B |
| Snappy | 56.65% | **71.65%** | **34.61%** | 1,330 B |

QSwift rows also use the QSwift ID pack, which stores long identifiers as compact binary. Shared profile: 6,620 bytes (plus 6,220 bytes for the QSwift companion), stored once for the whole batch.

## Study 3 - Nine-compressor container study

100 generated cloud-event files; 80 separate training files. Every one of the 900 outputs restored and matched its SHA-256.

| Compressor | Without profile | With profile (per file) | Smaller per file | Whole batch incl. profile |
|---|---:|---:|---:|---:|
| Zstandard 3 | 69.57% | **75.52%** | **24.01%** | 73.05% |
| Brotli 5 | 73.04% | **75.83%** | **15.93%** | 73.37% |
| LZ4 | 55.39% | **64.20%** | **22.85%** | 61.74% |
| zlib 6 | 70.81% | **77.35%** | **26.90%** | 74.89% |
| gzip 6 | 70.56% | **74.53%** | **18.45%** | 72.06% |
| Snappy | 56.64% | **64.72%** | **21.86%** | 62.25% |
| QSwift Flash | 56.29% | **64.80%** | **22.64%** | 62.34% |
| QSwift Turbo | 69.57% | **73.79%** | **18.65%** | 71.32% |
| QSwift Maximus | 71.19% | **74.41%** | **16.38%** | 71.94% |

## Study 4 - Smart Builder business batches

Each profile trained on 200 files and tested on 50 different files of the same type.

| Data type | Train / test | Average file | Profile | QSwift Turbo alone | Turbo + profile | Maximus + profile |
|---|---:|---:|---:|---:|---:|---:|
| Webhook events (JSON) | 200 / 50 | 346 B | 8,766 B | 38.4% | **79.4%** | **82.1%** |
| Server log chunks | 200 / 50 | 2,167 B | 65,562 B | 76.6% | **77.9%** | **81.3%** |
| IoT sensor readings (CSV) | 200 / 50 | 2,217 B | 33,447 B | 70.8% | **73.7%** | **79%** |
| Chat messages (JSON) | 200 / 50 | 257 B | 6,262 B | 28.1% | **71%** | **71.8%** |
| Invoices (XML) | 200 / 50 | 809 B | 29,702 B | 54.1% | **84.5%** | **87.7%** |
| Order records (CSV row batches) | 200 / 50 | 654 B | 7,110 B | 67% | **68.4%** | **72.9%** |

---

## How totals are counted

- **Per file**: the size of each stored file - what every new file costs once the profile exists.
- **Whole batch**: all files **plus** the shared profile counted once. The more files share one profile, the closer the batch figure gets to the per-file figure.
- Training and test files never overlap. Totals come from summed bytes, never averaged percentages.

## What is in this folder

| Path | Contents |
|---|---|
| `results/live-stream-feeds.csv` | Study 1 - six live feeds |
| `smart-builder/results/profile-results-by-compressor.csv` | Study 2 - ten compressor settings with profile cost |
| `smart-builder/results/cloud-events-totals.csv` | Study 3 - nine-compressor totals |
| `smart-builder/results/cloud-events-per-file.csv` | Study 3 - all 900 per-file results with SHA-256 |
| `results/smart-builder-business-batches.csv` | Study 4 - six business data types |
| `json/` | Original frozen measurement files for all four studies |
| `smart-builder/README.md` | Smart Builder guide and results |
| `templates/` | Blank sheets for your own results |

## Add your own benchmark

1. Split your sample files into **training** (to build the profile) and **test** (never seen in training).
2. Build a profile with your QStream evaluation toolkit and compress the test group with and without it, same compressor and level.
3. Fill in `templates/my-results-template.csv` and save it as `YYYY-MM-DD-<dataset>-<compressor>.csv` with a short `.md` note.
4. When quoting a whole-batch total, add the profile size once. Keep profiles and sample files private.

---

© 2026 Qytte · All Rights Reserved · https://qytte.com
