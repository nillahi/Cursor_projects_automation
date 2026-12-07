# TinyML — full quality pass — 2026-12-06

**Agent model:** composer-2.5  
**START commit:** `1fc3979` (owner baseline before this pass)  
**Build:** 245 pages, 7×10, `latexmk` → `_book_agent/build/tinyml/tinyml_book.pdf`

## PDF outputs (for review — not uploaded)

| Artifact | Path |
|----------|------|
| Ebook PDF | `_book_agent/output/tinyml/2026-12-06/tinyml_book_ebook.pdf` |
| KDP print PDF (GS 1.4, embed fonts) | `_book_agent/output/tinyml/2026-12-06/tinyml_book_kdp_print.pdf` |
| Figure page PNGs (before/after) | `_book_agent/output/tinyml/2026-12-06/figures/` |
| Figure backups | `_book_agent/backups/2026-12-06/` |

Book-folder `tinyml_book.pdf` / `tinyml_book_kdp.pdf` were **not** overwritten.

## Changes made this run

1. **Figures regenerated** via `TinML/generate_quality_figures.py`:
   - `figure13_4.png` — six-class KWS confusion matrix (percent labels, print-sized type).
   - `figure15_2.png` — aligned with chapter gesture labels (`wave`, `circle`, `triangle`, `letter_S`, `punch`, `idle`); highlights circle↔letter_S confusion.
   - `figure18.png` — corrected title banner on environmental time-series plot.
   - `figure18_1_pipeline.png` — cropped excess whitespace on CI/CD pipeline graphic.
2. **Prose (human voice):** “comprehensive model evaluation” → “built-in model evaluation”; “utilizes” → “uses” (quantization).
3. **Layout:** Ch. 1 framework comparison table → `\footnotesize` + tighter column widths to reduce overfull boxes.
4. **Caption:** Fig. 15.2 notes percent-per-true-class scaling.

## Reader critique by chapter (severity)

| Ch | Title | High | Medium | Low |
|----|-------|------|--------|-----|
| 1 | Constraints & use cases | — | Table 1.3 framework row still tight on some engines | Sensor/CIM forward-looking claims — verify against your target silicon |
| 2 | Neural networks | — | Backprop still equation-heavy for weakest beginners (scorecard known) | TikZ MLP layer labels small at print — readable |
| 3 | CNNs | — | Depth vs MCU memory trade-off could use one worked SRAM number | — |
| 4 | RNN / attention | — | UAT/attention depth for hobbyists | Figures 4.1–4.2 readable |
| 5 | TFLM | **KWS firmware MFCC placeholder** (documented) | Arena sizing still reader-dependent | — |
| 6 | Edge Impulse | — | Commercial workflow ages quickly | Fig. 6.1 photo OK |
| 7 | Hardware platforms | — | Board matrix changes yearly | — |
| 8 | Quantization | — | PTQ/QAT math dense but actionable | — |
| 9 | Pruning / distillation | — | Lottery-ticket box is research context | — |
| 10 | CMSIS-NN | — | Toolchain/DSP flags trip beginners | — |
| 11 | Power | — | Duty-cycle examples are planning numbers | — |
| 12 | Security | — | Adversarial section high-level | — |
| 13 | KWS project | **Placeholder MFCC on device** | Full MFCC parity checklist present | Hardware photo: serial text small on print |
| 14 | PdM | **ADXL355 driver abstract** | SPI/HAL mapping on reader | Fig. 14.2 BPFI label small |
| 15 | Gesture | **Companion 5-label demo vs 6-label chapter** (documented §15.1) | — | Confusion matrix now matches chapter labels |
| 16 | Environmental | — | Book uses BME688; scorecard noted BME680 on Adafruit path — confirm board | Fig. 16.1 time series |
| 17 | Testing | — | pytest harness is pattern, not drop-in | — |
| 18 | CI/CD | — | Git LFS / OTA assumes mature team | Pipeline figure cropped |
| 19 | Lifecycle | — | Drift statistics need field data | — |
| 20–24 | Appendices | — | Reference tables static | Glossary adequate |

## Figure review (17 captioned figures in PDF)

| Figure | Page | Status |
|--------|------|--------|
| 1.1 | 31 | OK — board photo readable |
| 2.1–2.3 | 39–43 | OK — TikZ vector |
| 3.1 | 50 | OK |
| 4.1–4.2 | 60–63 | OK |
| 6.1 | 80 | OK — Edge Impulse UI photo |
| 13.1–13.3 | 145–152 | OK; 13.1 laptop serial small |
| 13.4 | (inline ch.13) | **Updated** — regenerated matrix |
| 14.1–14.2 | 159–160 | OK; fault annotation font small |
| 15.1–15.2 | 170–177 | **15.2 updated** |
| 16.1 | 189 | OK |
| 18.1 | 214 | **Updated** — crop |

No TikZ sources were garbled; main fixes were raster project figures.

## What Nader should do by hand

1. **Hardware:** Flash and measure all four `TinMLBook` projects on target boards; update any planning numbers in chapter sidebars with real latency/RAM.
2. **KWS:** Wire MFCC frontend in firmware (or Edge Impulse export) and byte-compare one window against Python — until then, treat on-device KWS as pipeline demo only.
3. **Gesture companion:** Retrain or relabel companion firmware if you want 1:1 match with the six gestures in Ch. 15.
4. **Environmental:** Confirm BME688 vs BME680 on the board you recommend in listings.
5. **KDP:** Review `_book_agent/output/tinyml/2026-12-06/tinyml_book_kdp_print.pdf` and copy to upload filename locally when satisfied (not committed).

## Build notes

- `matplotlib` was required to run `generate_quality_figures.py` (installed via pip for this run).
- Residual LaTeX warnings: minor overfull hboxes in wide tables (Ch. 1 framework table improved; others unchanged).