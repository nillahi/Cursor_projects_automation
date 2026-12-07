# Secure Firmware — full quality pass — 2026-12-06

**Book:** Secure Firmware for Embedded Systems (`SecureFirmware/main.tex`)  
**Agent:** securefw (cursor-grok-4.6-high)  
**START:** `71ee7b6967a834ee78ca007a61f3893fced04a33` (owner snapshot committed first)  
**Pages:** 554 (7.0 × 10.0 in)

## Critique summary (junior-engineer read of all 18 numbered chapters)

Highest-severity issues that would lose a paying student:

| Sev | Where | Finding | This run |
| --- | --- | --- | --- |
| high | Ch15 opener | Mars Climate Orbiter was **not** a buffer overflow (units: lbf·s vs N·s). Ariane 5 is the overflow story. | Fixed |
| high | Ch16 `lst:sbom-vuln-scan` | Placeholder `CVE-2024-XXXX` | Replaced with real **CVE-2024-30166** (mbedTLS 3.5.2) |
| high | Preface / Ch1 / Ch16 | CRA dates drifted (“2027”, “Q3 2026”) | Standardized: **11 Sep 2026** reporting, **11 Dec 2027** full application |
| high | Ch13 RDP1 | Claimed debugger attach **mass-erases** flash | Corrected: SWD reads blocked; mass erase is **1→0 regression** |
| high | Ch13 WRP | “Pages 0–3 = 128 KB on U5” | U5 pages are 8 KB → **32 KB**; comment added |
| high | Ch04 | **CVE-2018-0225** is Cisco, not nRF52 APPROTECT | Replaced with LimitedResults / Nordic **IN-133** |
| high | Ch05 linker | RAM and DTCM both at `0x20000000` | AXI SRAM `0x24000000`; DTCM stays at `0x20000000` |
| high | Ch05 / Ch6 / appendix | Invented `imgtool info` / `dump` / `verify --verbose` | **`imgtool dumpinfo`** + `verify --key` |
| high | Ch05 config | Fake `MCUBOOT_VALIDATE_SLOT0_ON_EVERY_BOOT` | Removed; kept `MCUBOOT_VALIDATE_PRIMARY_SLOT` |
| high | Ch10 | `0xC0NFIRMED` is not valid C hex | `0xC0F15A3D` |
| high | Ch10 RAM test | `0x20070000` is not H743 application RAM | `0x24070000` (AXI SRAM) |
| high | Ch11 | Network core described as 128 MHz | **64 MHz** (figure + prose) |
| high | Ch14 | Google Cloud IoT Core as a live backend | Noted **shut down Aug 2023** |
| high | Ch14 `fig:cert-chain` | Device cert signed the next device | Intermediate signs **both** devices |
| high | Ch17 flash map | 768+256+768 NS overshoots 2 MB | Recalc: **696 + 128 + 696 = 1520 KB** remaining |
| high | Ch17 / Ch7 SAU | ALLNS comment inverted | ALLNS=0: uncovered stays Secure |
| high | Ch18 | “NIST will likely finalize PQC”; ML-DSA verify **1.5 ms** | FIPS 203/204/205 (Aug 2024); **~20–30 ms** on M4 |
| high | Ch1 lab | One board promised; later chapters use H743 / U5 / nRF | **Path A / Path C / BLE** board list |
| medium | Ch3 MPU listing | v7-M Size/TEX fields captioned as M33 | Caption warns: v8-M uses limit addresses |
| medium | Ch3 SFSR | `SAU->SFSR` / `APTS` | `SCB->SFSR` / `AUVIOL` |
| medium | Ch4 OTP counter | Counted `!= 0x00` so virgin OTP = 64 | Count programmed `0x00`; address marked F4-style |
| medium | Ch2 vs Ch4 | ECDSA verify 250 ms vs 50 ms | Table now **SW ~250 ms / HW ~50 ms** |
| medium | Ch13 / Ch17 factory scripts | CSR never created before `x509 -req` | Added `openssl req -new` / `make_csr_from_pubkey.py` |
| medium | Ch15 CI | `pip install arm-none-eabi-gcc` | `apt-get install gcc-arm-none-eabi` |
| low | Voice | “In this chapter we will…” / brochure closes | Local Nader-voice edits only |

## Figures and pages

- 50 figures rendered at ~110 dpi into `_book_agent/output/securefw/2026-12-06/figures/after_fig*.png`.
- Raster openers (attack_vectors, trustzone_concept, capstone, etc.) are still AI-looking infographics. **Not deleted.** Ch17 caption now says the PCB render is **not** pin-accurate and not an L4.
- TikZ figures that were wider than the 5 in text block were wrapped with `\resizebox{\textwidth}{!}{...}` (35 wraps). Spot-check of 1.4, 2.2, 3.2, 9.4, 11.1, 11.2, 14.3, 16.1, 18.1: they **fit 7×10** and are readable. Fig 9.4 labels are small but on-page. Fig 18.1 y-axis was 50 000 (ECDSA bars invisible); now 9 000.
- Original PNGs backed up under `_book_agent/backups/2026-12-06/securefw-figures/`.
- Listing overfull `\hbox` remains in several chapters (long C/YAML lines). Flagged, not rewritten wholesale.

## PDFs (do not overwrite Nader’s book-folder upload copies)

- Ebook: `_book_agent/output/securefw/2026-12-06/SecureFirmware_ebook.pdf` (554 pages, 7.0×10.0 in, ~17.4 MB)
- KDP print (Ghostscript PDF 1.4 / prepress / embed fonts): `_book_agent/output/securefw/2026-12-06/SecureFirmware_KDP_7x10_PrintPDF.pdf` (554 pages, 7.0×10.0 in, ~6.0 MB)
- Helper added: `SecureFirmware/make_kdp_printpdf.sh` (same recipe as BLDC)

## What Nader must still do by hand

1. **Spot-check KDP print** of Figs 9.4, 11.2, 14.3, 17.1 at 100% on paper. 17.1 is still an AI PCB with L4 silk — caption warns, but a real photo or TikZ would be better.
2. **Companion repo** `github.com/naderilahi/secure-firmware-book` — listings still assume it exists. Confirm or drop the clone command.
3. **Board kit:** Path A = NUCLEO-H743ZI2; Path C = STM32L562E-DK or B-U585I-IOT02A; BLE = nRF5340 DK. Decide which kit the Amazon “you will need” blurb lists.
4. Unfixed technical flags (did not invent): Ch7 IDAU vs ST AN5347; Ch8 TF-M clone without submodules; Ch10 `--align` 8 vs 32; Ch12 GitHub Actions missing `outputs:` / artifact path; Ch14 mbedTLS 3.x TLS 1.3 macros; Ch17 MQTT-on-node vs BLE-gateway story. Next pass.
5. Upload to KDP only after you approve the print PDF in `_book_agent/output/securefw/2026-12-06/` — this agent does not upload.

## State

`status=complete`; chapters_done = 1–18; last_success = 2026-12-06.
