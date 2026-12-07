# Think Like an Expert Hardware Designer — full pass — 2026-12-06

Source: `HW_Design_project/book_v2.tex`. Ebook and print PDFs were written under `_book_agent/output/hwdesign/2026-12-06/`. The copies in the book folder were not overwritten.

## Critique summary

Read as a junior engineer who has to build the hub, not as a style pass.

| Chapter | Severity | What a student would get wrong |
| --- | --- | --- |
| 1 Preface | low | Voice is already direct. No figure work. |
| 2 Project overview | medium | Display diagram drew the LED net through the button box. Relay diagram stacked two arrows on the flyback and parked a label on the optocoupler. |
| 3 Power | high | Budget table says 530 mA peak. Later math used 420 mA, then 850 mA. Input current was computed with a buck efficiency formula, so USB current came out about 0.92 A instead of about 1.13 A. Thermal example used 62 °C/W (from the AP7361 discussion) on an AP2112K SOT25 whose datasheet θJA is 184 °C/W. The checklist then called 128 °C “acceptable.” |
| 4 MCU core | medium | Several datasheet figures are still TODO comments. Not filled with invented screenshots. |
| 5 I²C | high | Rise time used 2.2·R·C (10–90%) and then selected 2.2 kΩ, which failed that same formula. I²C rise time is 30% to 70%, about 0.847·R·C. SGP30 was listed as 1.8–3.6 V and 65 mA in a DFN-8. Datasheet: 1.62–1.98 V, 48.8 mA typical, 6-pin DFN 2.45 mm. Absolute max on VDD is 2.16 V. The sensor chapter fed the 1.8 V LDO from 3.3 V; the power schematic feeds it from VBUS. |
| 6 Display | low | No high-confidence numerical error changed. Layout of the early block diagram was the real defect. |
| 7 Relay | high | Text quoted both a 178 Ω / 28 mA coil and the standard G5V-2 row (50 Ω / 100 mA). The 2 A contact figure was easy to read as a mains rating. Datasheet resistive ratings are 2 A at 30 VDC and 0.5 A at 125 VAC. 2N7002 “turns on at 3.3 V” was argued from Vgs(th); Rds(on) in the same paragraph is at 4.5 V. |
| 8 Storage | low | No calculation rewritten this pass. |
| 9 Connectivity | medium | Still said the shared AP2112 rail was adequate at 530 mA. That matches the current rating and fails the thermal result in Chapter 3. |
| 10 Integration | high | BOM called 1812L050 a 5 A polyfuse. That ordering code is 0.50 A hold. Pull-ups were 4.7 kΩ while Chapter 5 specified 2.2 kΩ. System block diagram labels sat on the MCU text. |
| 11 Production | low | Checklist chapter. No new process numbers invented. |
| 12–14 Close, glossary, datasheet list | low | Front-to-back voice left alone. Glossary pull-up sentence was already the right idea. |

## Top fixes

1. One power budget. Peak 3.3 V load is 530 mA from the table. USB peak is 0.53 A + 0.60 A = 1.13 A, because an LDO does not reduce input current.
2. AP2112K thermal math uses SOT25, θJA = 184 °C/W, 1.03 W at 5.25 V and 530 mA. Junction is past shutdown. Typical 230 mA (about 0.39 W, about 72 °C rise) is the case that package can live with. WiFi transmit wants a buck.
3. AP2112-3.3 electrical table aligned to the datasheet: ±1.5% at 1–30 mA, dropout 125/250 mV typical at 300/600 mA, IQ 55 µA typical, stable with 1.0 µF. 22 µF is optional bulk, not a datasheet minimum.
4. SGP30 voltage, current, package, and the VBUS-fed 1.8 V rail.
5. I²C pull-up: 2.2 kΩ is inside the corrected window and matches the BOM. 4.7 kΩ is legal on a short 70 pF bus if the scope edge is under 300 ns.
6. Polyfuse 1812L150 (1.5 A hold), with the 1812L050 misread called out.
7. G5V-2 coil and contact ratings, plus the MOSFET gate-voltage warning.
8. Figures: display GPIO path, relay flyback/isolation mark, power-diagram current label, system-diagram routing so the storage SPI no longer crosses the display box.

## Figures

Rendered at about 110 dpi into `_book_agent/output/hwdesign/2026-12-06/figures/`.

Looked at the architecture set (Ch. 2), the power overview (Fig. 3.1), the SGP30 render (Fig. 5.7), the relay datasheet crop, the system diagram (Fig. 10.1), and the BOM pages.

- Fig. 2.6: GPIO label no longer sits on the button box. LED arrow starts at the button block.
- Fig. 2.7: flyback is one line. Isolation mark is a dashed line in the gap. The diagram is small because it is scaled to the text width; the words are still readable.
- Fig. 3.1: fits the page. Peak label now says 530 mA.
- Fig. 5.7: the JPEG is a board render with an SRD-05VDC body, not an SGP30 package photo. Caption says so.
- Fig. 10.1: 5 V is routed over the top. Storage SPI goes down the left side. The 3.3 V tag was moved off the MCU type. I²C still crosses the vertical 3.3 V trunk. That crossing is a remaining layout nit, not a wrong connection.
- BOM (printed around p. 350): table fits. The earlier 361 pt overfull on the longtable caption is gone from the log.

Datasheet screenshots that are already in the book were not replaced.

## PDFs

- Ebook: `_book_agent/output/hwdesign/2026-12-06/book_v2.pdf` (410 pages, pdflatex).
- KDP print PDF/X (same Ghostscript path as `make_kdp_print_pdf.py`, written only under the output folder): `_book_agent/output/hwdesign/2026-12-06/book_v2_kdp_print_pdfx.pdf`.
- Build copy: `_book_agent/build/hwdesign/book_v2.pdf`.

`HW_Design_project/book_v2.pdf` and `book_v2_kdp_print_pdfx.pdf` were not overwritten.

## What you still do by hand

1. The Altium project still has to match the new conclusion: SOT25 AP2112K cannot carry WiFi transmit plus the rest of the 3.3 V load. Put the radio on a buck, or split the rail, then update the schematic figure.
2. Pick one relay. The render is marked SRD-05VDC. The BOM and the coil table are G5V-2. Do not switch a mains lamp with the G5V-2.
3. Confirm the USB-C source advertises at least 1.5 A. The summed budget is about 1.13 A before margin.
4. Cover spine was generated for about 405 pages (`COVER_KDP_README.md`). This PDF is 410 pages. Recalculate the wrap before a KDP upload.
5. MCU chapter TODOs (pinout, alternate functions, HSE/LSE, SWD connector) still need your screenshots.
6. AP7361 θJA of 62 °C/W is left as a “confirm in that datasheet” note. It is not used for the AP2112 anymore.

No KDP upload. No git push.
