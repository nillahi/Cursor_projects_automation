# Human-Voice Audit — 2026-12-07

**Standard:** `_book_agent/HUMAN_VOICE.md` (direct bench-engineer voice; short anonymous lab stories, no company or person names; concrete numbers and failures; uneven rhythm; no AI tells).
**Scope:** current LaTeX sources, audited by targeted regex counts and chapter-intro / mid-section sampling. Nothing was rewritten, built, published or pushed.
**Edits made:** 8 single-line cliché fixes (listed at the end). Everything else is report-only.

Sources audited:

| Book | Source |
|---|---|
| BLDC | `MotorBLDC_Revision3/all_book.tex` (21,194 lines) |
| STM32 | `Embedded System programming/al_book_version3.tex` (16,545 lines) |
| Hardware Design | `HW_Design_project/book_v2.tex` (13,817 lines) |
| Secure Firmware | `SecureFirmware/main.tex` plus `chapters/ch01–ch18` and `appendices/a–e` (about 101k words) |
| TinyML | `TinML/tinyml_book.tex` (6,765 lines) |

BLDC working-source check: `all_book.tex` and `all_book_2026-09-06.tex` were byte-identical before and after this pass. I applied the same edits to both so they still match.

---

## 1. Executive summary

**None of the five books fully meets HUMAN_VOICE.md yet.** The failures are mostly about missing voice, not blatant AI tells. Banned phrases such as "tapestry", "in today's fast-paced world", "it is important to note", "plays a crucial role", "unlock the power", "testament to", "In conclusion" and stacked Furthermore/Moreover are essentially absent everywhere. What fails is the overall register: brochure-style chapter intros, templated callout boxes, and almost no anonymous lab stories outside Secure Firmware.

| Book | Verdict | One-line reason |
|---|---|---|
| Secure Firmware | **Closest, conditional pass** | Strong first-person teaching voice and a story in nearly every chapter opener. Fails the "no company names" rule on 3 fictional named firms. |
| Hardware Design | **Near pass, still No** | Best numeric bench detail (LDO dissipation, pull-up and rise-time reasoning). Few stories, template intros, and heavy bold and "Key Takeaways" boxes. |
| TinyML | **Fail on story / rhythm** | Cleanest of the cold-text books (few tells), but textbook register, templated objectives, and effectively zero lab beats. |
| BLDC | **Fail** | The brochure-style intros at the start of each chapter, templated "From Industry Experience" boxes, journey and paradigm-shift language, and almost no stories. Mixed: the sensorless and Hall-check passages are good. |
| STM32 | **Fail** | Densest AI vocabulary ("comprehensive" 48, "sophisticated" 45, "robust" 19). Opening chapters were partly fixed. GPIO through Communication chapters still read like a brochure. No stories. |

---

## 2. Scores (1–10, higher is better)

| Book | human_voice | anti_AI_cleanliness | story_presence | Meets HUMAN_VOICE.md? |
|---|:-:|:-:|:-:|:-:|
| BLDC | 4 | 5 | 2 | **No** |
| STM32 | 4 | 4 | 1 | **No** |
| Hardware Design | 6 | 7 | 3 | **No** |
| Secure Firmware | 8 | 8 | 8 (−1 for fictional named firms) | **No** (3 fictional company names; otherwise would pass) |
| TinyML | 5 | 8 | 1 | **No** |

---

## 3. Hit counts (case-insensitive, whole source)

| Term | BLDC | STM32 | HW | SecFW | TinyML |
|---|--:|--:|--:|--:|--:|
| delve / delves | 2 | 0 | 0 | 0 | 0 |
| tapestry, "fast-paced", "important to note", "crucial role", "unlock the power", "testament to", "In conclusion" | 0 | 0 | 0 | 0 | 0 |
| journey | 8 | 7 | 2 | 0 | 0 |
| realm | 1 | 0 | 0 | 0 | 0 |
| paradigm shift | 3 | 0 | 0 | 0 | 0 |
| landscape | 0 | 1 | 0 | 13 ("threat/regulatory landscape") | 1 |
| seamless(ly) | 1 | 2 | 0 | 0 | 0 |
| robust | 24 | 19 | 7 | 6 | 11 |
| comprehensive | 12 | 48 | 2 | 1 | 0 |
| sophisticated | n/c | 45 | n/c | n/c | n/c |
| cornerstone / underscore / leverag* | 2 | 6 | 0 | 0 | 1 |
| Additionally / Furthermore / Moreover | 1 | 1 | 0 | 2 | 0 |
| "In summary" | 0 | 1 | 0 | 0 | 0 |
| "dive into" / "deep dive" | 0 | 8 | 2 | 1 | 0 |
| "Key Takeaway(s)" boxes | 4 | 2 | 10 | 7 | 0 |
| "This chapter explores/provides/…" | 11 | 11 | 2 | 2 | 0 |
| `---` em dashes (plus `—`) | 297 (+26) | 197 (+28) | 257 (+70) | 668 | 111 |

Notes:
- "critical" is high everywhere (BLDC 48, STM32 53, HW 82, TinyML 18). Many hits are technical, such as critical damping and critical path. Only the filler uses count.
- Secure Firmware's em-dash density is about 6.6 per 1,000 words, the highest of the five books. HUMAN_VOICE.md names "em dashes everywhere" as a tell.

---

## 4. Per-book findings

### 4.1 BLDC — `MotorBLDC_Revision3/all_book.tex`

**Scores:** human 4, anti-AI 5, story 2.

**Top issues**
1. **Chapter intros are brochure prose and symmetric.** Almost every chapter opens "This chapter explores … practical implementation considerations" and a sentence saying "understanding X is essential for…". See lines 1904–1909, 3927–3933, 5432–5438, 6879–6885, 8414–8418, 20898–20900.
   *Before (l.5432):* "Gate drivers are the critical interface between low-power control signals and high-power switching devices… This chapter explores gate driver design, protection mechanisms, and practical implementation considerations."
   *Fix type:* swap the first paragraph for a 2–4 sentence bench situation (shoot-through, ringing on the gate, nFAULT stuck low), then one line saying what the chapter does.
2. **"Real-World Insight / From Industry Experience" boxes are templated.** Lines 3094, 4941, 7446, 21181 each use the same 4–5 bold-lead bullet structure. They are advice lists, not experience.
   *Before (l.21181):* "80/20 rule: 80% of problems come from 20% of causes… Oscilloscope is essential…"
   *Fix type:* convert one bullet per box into a 2–3 sentence anonymous bench beat. Keep the numbers.
3. **Named company with unverified marketing stats (l.865–869):** "Tesla Model S motor: 95% efficient… 1 million mile capability… 0–60 in 2.3 seconds". A company name inside a teaching box, and the figures are not sourced. Model S is also not a plain BLDC-in-a-power-tool example.
   *Fix type:* replace with a generic "EV traction drive" or remove. Not edited in this pass because it needs a content decision.
4. **Residual journey / paradigm / realm language:** l.685 and l.720 (preface "motor control journey"), l.827 (subsection title "The Paradigm Shift"), l.8378 ("The Journey Through Control Complexity"), l.20509–20510 (chapter title "Your Journey to Part II"), l.10607 ("Remember that six-step control is not just a stepping stone…"), l.10583 ("highest-leverage"). Several tell-lines were fixed in this pass, see Section 7.
5. **End-of-chapter "Key takeaways" lists** (l.10057, 11804, 16187, 18160) and "has provided a comprehensive treatment" closings (l.16187, l.11802).

**Good examples worth copying:**
- l.8713: "On the bench, probe all three Hall outputs on one screen with the motor spun slowly by hand… never 000 or 111."
- l.12008: sensorless intro: "Every Hall sensor you delete is one less thing to misalign… your 'sensorless' motor refuses to start below 500 RPM."

**Missing story beats:** Ch2 (three-phase / magnetics), Ch3 (inverter: shoot-through with dead-time too short), Ch4 (gate driver: ringing and Miller turn-on), Ch5 (shunt amp saturating on switching edges), Ch10 (FOC "perfect in sim, vibrates on hardware"). The HUMAN_VOICE.md example about raising PWM frequency and the shunt amp railing fits Ch5 directly.

**Named companies/people in anecdotes:** Tesla (l.865). Bibliography entries (TI, Infineon l.20479–20481) are legitimate citations.

**Suggested fix type:** targeted intro swaps (7–8 chapters), 4 box rewrites, remove or genericize l.865 block. No whole-chapter rewrite.

### 4.2 STM32 — `Embedded System programming/al_book_version3.tex`

**Scores:** human 4, anti-AI 4, story 1.

**Top issues**
1. **Densest AI vocabulary of the five books.** "comprehensive" 48, "sophisticated" 45, "robust" 19, "powerful" 9, "dive into" 8, cornerstone 2, seamless 2.
   - l.3102 "enable seamless connectivity"
   - l.3227 "Power management is a cornerstone of STM32 design"
   - l.3843 "STM32CubeIDE serves as the cornerstone of STM32 development"
   - l.7680 "seamlessly migrate code"
   - l.7695 "In summary, STM32 microcontrollers differentiate themselves through their standardized ARM Cortex-M core, comprehensive software ecosystem, unparalleled scalability, rich peripheral integration…" (also a stacked-adjective list)
   - l.1355 "Additionally, integrated designs eliminate…"
2. **Chapter intros from Ch2 and Ch3 onward revert to brochure voice.**
   *Before (l.8712):* "GPIO pins serve as the primary interface between your STM32 microcontroller and the external world… This chapter provides comprehensive coverage of STM32 GPIO capabilities…"
   *Before (l.9954):* "Interrupts represent the heartbeat of real-time embedded systems, enabling microcontrollers to respond instantly… This chapter will take you from complete beginner to confident interrupt programmer…"
   *Before (l.1985, l.3725):* "Now we embark on a deeper exploration…", "begins with establishing a professional development environment".
   By contrast, l.5580 (Ch4), l.7741 (Ch5) and the Preface are already in plain bench voice. They show the target.
3. **Template analogies instead of lab stories:** l.11727–11733 (timers = orchestra conductor, in bold), l.14126 (SPI = classroom with one teacher). They are fine for beginners but there are no real failure stories.
4. **Closing chapter:** l.16288 and l.16528–16530 ("comprehensive journey", "intensive journey from novice to competent", "Remember that embedded systems programming is both an art and a science"). l.16288 was fixed in this pass.
5. **Section titled "Your Learning Journey"** in the Preface, l.512, plus l.1624 and l.5324 "STM32 journey".

**Story presence:** a regex for story markers returned about 36 hits, all false positives ("Your first…"). No anonymous lab/professional story was found. The book does have a lot of "On the bench / what you should observe" instructions (l.1050), which is a good habit, but those are checklists, not stories.

**Missing story beats (highest value):** Ch6 GPIO (wrong pin / AF mux, LED that "does nothing", floating button), Ch7 Interrupts (ISR that never fires because the flag is not cleared; priority-level surprise), Ch8 Timers (prescaler off by one so the frequency is wrong by 1/(N+1)), Ch9 ADC (noisy pot reading because of source impedance or a missing sample-time setting), Ch10 I²C/SPI/UART (missing pull-ups, TX/RX swapped, baud 1–2% off).

**Named companies/people:** none in anecdotes. "John von Neumann" (l.1999) is a historical term. Vendor names (STMicroelectronics, Apple Gatekeeper) are product references.

**Suggested fix type:** one-sentence deletions of "comprehensive/sophisticated/robust" modifiers in about 60 places (mechanical), swap 6 chapter intros, insert one 3-sentence bench story per peripheral chapter.

### 4.3 Hardware Design — `HW_Design_project/book_v2.tex`

**Scores:** human 6, anti-AI 7, story 3.

**Top issues**
1. **Very heavy bold:** about 3,700 `\textbf{}` over 13.8k lines, the highest density of the books (STM32: 2,045; BLDC: 1,381). HUMAN_VOICE.md calls out "bold emphasis on half the words". The Key Takeaways blocks (l.2638, 4429, 5641) are bold-lead bullet stacks.
2. **Templated chapter intros:** 17 "Why X Matters" headings. *Before (l.12946):* "A working prototype is not a production-ready design. Production requires considering manufacturing, assembly, testing…" and *(l.9144)* "SD card storage transforms your Smart Home Hub from a real-time monitor into a data-driven system."
3. **"Details worth noting:"** four times (l.9410, 9429, 9461, 9487), the same signpost phrase.
4. **Closing section:** l.13247 (title was "A Journey Through Hardware Design", fixed in this pass), l.13295 "comprehensive smart home automation system", l.13243 "ensure quality".
5. **Filler adjectives:** "robust/robustness" at l.1781, 4079, 4372, 5051, 7263, 8657; "comprehensive protection" l.4446; "powerful features" l.9136.

**Good examples worth copying:**
- l.5838: "Most tutorials explain I²C as a protocol… That's correct, but it misses the electrical reality that determines whether your bus works or fails."
- l.2216: "Junction temperature is about 97 °C in a 25 °C room. Fine on the bench. Tight inside a warm box, and it says nothing about the transmit burst."
- l.2638–2644: AP7361 "150 mV dropout" only holds at 300 mA, with the 600 mA numbers worked out. This is the book's best "headline specs lie" beat and should be framed as the book's lab story.
- Preface l.457–459 is genuinely first-person ("I've spent years designing hardware professionally…").

**Story presence:** besides the Preface, there are essentially no anonymous mini-stories. The LDO example reads as a worked example, not a lived anecdote.

**Missing story beats:** Ch Power (a board that works on the bench supply and resets on USB because of cable drop or inrush), Ch Sensors/I²C (rise time too slow at 400 kHz, bus hangs because of one slave holding SDA low), Ch Relay (coil flyback killing a driver pin), Ch Storage (SD card that works until the 3.3 V rail dips on write), Ch Connectivity (Wi-Fi TX burst browning out the MCU).

**Named companies/people:** none found in anecdotes (part numbers only).

**Suggested fix type:** thin out bold in Key Takeaways, rename or merge "Details worth noting" and "Why X Matters" signposts, add 5 short anonymous beats on the chapters above.

### 4.4 Secure Firmware — `SecureFirmware/main.tex` + chapters

**Scores:** human 8, anti-AI 8, story 8 (with a −1 deduction from the story score for the fictional named firms).

**Strengths:** the most human of the five. Nearly every chapter opens with a story or an "I did this" line (ch01 BlackLotus, ch02, ch05 "A startup I consulted for…", ch06 "I once got a call from a panicked CTO…", ch08 "I spent four months writing a custom Secure world cry…", ch10 smart-meter team, ch12, ch13, ch15 "I am not going to quote ISO 26262 at you. I am going to show you the five bugs I keep finding in UART parsers."). Rhythm varies, there are no stacked Furthermore/Moreover, and the AI-word counts are low.

**Rule violations (High)**
1. **Fictional named companies inside teaching anecdotes.** HUMAN_VOICE.md: "NO company names, NO person names", and the owner rule says "Never invent named companies":
   - `chapters/ch02.tex:6` and `:12` — "a mid-sized IoT company — let's call them **SensorCorp** — shipped 340,000 … Total cost: approximately $4.2 million".
   - `chapters/ch13.tex:11`, `:292`, `:898` — "A startup I'll call **LockSmart** (not their real name, but close enough)…".
   - `chapters/ch12.tex:15` — "A medical device company — let's call them **MedTech Corp**…".
   Also `ch13` and `ch11` use "SecureLock-OTA" as a BLE device name in code; that is fine as a code sample.
   *Fix type:* replace with "a mid-sized IoT vendor", "a smart-lock startup" and "a medical-device maker", and drop "not their real name". The invented figures ($4.2M, 340,000 units) are presented as fact. Either mark them as illustrative ("a vendor I will leave unnamed; numbers rounded") or replace with a verified public case.
2. **Real named incidents/companies as story hooks** (ch01: ESET, Microsoft, BlackLotus, Stuxnet, Siemens, Mirai, Dyn, Verkada; ch15: Mars Climate Orbiter). These are public history, not invented anecdotes, so they do not violate the "never invent" rule. If Nader wants a strict reading of "no company names", they would need to go. **Decision for Nader:** keep (recommended, they are verifiable) or anonymize.

**Medium**
3. **Em-dash density:** 668 spaced `---` across about 101k words. Many first-page paragraphs use 3–4 per paragraph (ch01 lines 6–12). Candidate for a pass reducing them by about a third, especially in chapter openers.
4. **Mild tells:** "Let that sink in." (ch01:10), "I have bad news" (ch01:12), "Before we dive into tools and commands" (ch06:18), "Additionally" (ch09:700), "robust" in 6 places (ch05:485, ch08:903, ch09:591, ch13:72, appendix_c:111), "landscape" in ch01:508/516, ch16:554, ch18:10/14/288/398/451/474/477 (the end of Part V repeats "landscape" 7 times).
5. **"In this chapter…" closings and previews** (5 hits; ch17:1422 "In the next chapter, we'll look ahead…").
6. **Key Takeaways:** 7 boxes, fine in a reference-style book but they are a symmetric closing pattern.

**Missing story beats:** the cryptography primer (ch02 after the opener), ch03 (ARM security architecture, MPU/TrustZone), ch14 (certificates / TLS) are the coldest sections. Anonymous bench beats about a debug port left open, a mis-set MPU region, a cert that expired in the field would fit.

**Suggested fix type:** replace 3 names plus qualify the numbers (a 10-minute edit), reduce em-dash and "landscape" repetition in ch18, no rewrite.

### 4.5 TinyML — `TinML/tinyml_book.tex`

**Scores:** human 5, anti-AI 8, story 1.

**Strengths:** very few AI tells (no delve/seamless/journey; "robust" 11, mostly in the technical sense of "robust to quantization error"). Preface (l.560–580) is plain and engineer-to-engineer: "You do need patience for measurement, debugging, and iteration. TinyML rewards those habits." A good analogy at l.1379 ("Overfitting… is analogous to writing firmware with too many hardcoded constants for a specific hardware revision. It works perfectly on your bench setup but fails when the PCB layout changes…"). Cleanest "no named company in stories".

**Top issues**
1. **Textbook register with no lab beats.** "bench/oscilloscope/scope" appears 16 times across 6.7k lines, mostly in instructions. No anonymous story anywhere.
2. **Templated structure:** every chapter starts with a `chapterobjectives` block (3–4 verb-led bullets), and many sections are "Why X Matters" (e.g. l.2764 "Why Quantization Matters": "the single most important technique for making TinyML feasible"). Symmetric from chapter to chapter.
3. **Mild fillers:** "powerful" (l.1155, 1472, 1893, 2433), "elegant" (l.1843), "essentially" (l.1888), "essential" (l.2716), "harness" in a technical sense only (OK), "landscape" l.903 ("The Hardware Landscape"), "Navigate the 2026 hardware and software ecosystem…" (objective bullet, l.805).
4. **Project chapters (4021, 4431, 4840, 5309):** objectives read like course catalog text. They would benefit from a "what went wrong on my first run" beat (keyword spotting that works on the dataset and fails on the real mic; vibration model trained on one rig and wrong on another).

**Missing story beats:** quantization ("accuracy dropped 9 points after int8 until we fixed the calibration set"), tensor arena ("AllocateTensors fails at 1 KB too small"), power chapter (sleep current dominated by a leaky pull-up), deployment/OTA.

**Suggested fix type:** add 6–8 short anonymous beats (one per major chapter) and vary chapter openings. No wording purge needed.

---

## 5. Prioritized fix list

### High
| # | Book | Location | Action |
|---|---|---|---|
| H1 | SecFW | `chapters/ch02.tex:6,12` | Remove "SensorCorp"; qualify or replace the $4.2M / 340,000 figures. |
| H2 | SecFW | `chapters/ch13.tex:11,292,898` | Remove "LockSmart" and "not their real name". |
| H3 | SecFW | `chapters/ch12.tex:15` | Remove "MedTech Corp". |
| H4 | BLDC | `all_book.tex:865–869` | Remove "Tesla Model S" block or genericize; sourced numbers only. |
| H5 | BLDC | `all_book.tex:1904, 3927, 5432, 6879, 8414, 20898` | Replace brochure chapter intros with a short bench situation. |
| H6 | STM32 | `al_book_version3.tex:1985, 3725, 8712, 9954, 11731, 12706` | Replace brochure intros; stop at 2–3 sentences. |
| H7 | STM32 | Ch6–Ch10 (GPIO, Interrupts, Timers, ADC, Communication) | Add one anonymous 3-sentence bench story per peripheral chapter. |
| H8 | TinyML | TFLM, Quantization, Power, and each of the four Project chapters | Add one anonymous lab beat each. |

### Medium
| # | Book | Location | Action |
|---|---|---|---|
| M1 | STM32 | whole file | Cut/replace "comprehensive" (48), "sophisticated" (45), "robust" (19) filler; l.7695 "In summary" stacked list; l.3102, 3227, 3843, 7680. |
| M2 | BLDC | l.3094, 4941, 7446, 21181 | Reshape the "From Industry Experience" boxes: one bullet becomes a short story. |
| M3 | BLDC | l.685, 720, 827, 8378, 20509–20510, 10607, 10583 | Remaining journey / paradigm / "Remember that" lines. |
| M4 | HW | Key Takeaways l.2638, 4429, 5641 | Reduce bold; vary from bullet stacks. |
| M5 | HW | l.9410, 9429, 9461, 9487 | Vary "Details worth noting:". |
| M6 | HW | chapter intros l.7242, 9144, 12188, 12946 | Replace "Why X Matters" template with a concrete problem. |
| M7 | HW | Power, I²C, Relay, SD, Wi-Fi chapters | Add anonymous beats (see 4.3). |
| M8 | SecFW | ch18 (l.10, 14, 288, 398, 451, 474, 477), ch16:554 | Cut repeated "landscape". |
| M9 | SecFW | whole book | Thin out spaced `---` dashes in chapter openers. |
| M10 | TinyML | l.805, 903, 1155, 1472, 1893, 2433 | Replace "Navigate", "Landscape", "powerful" fillers. |

### Low
| # | Book | Location | Action |
|---|---|---|---|
| L1 | STM32 | l.512, 1624, 5324, 16524–16530 | Remaining "journey" and "Remember that…art and a science" closers. |
| L2 | SecFW | ch01:10,12; ch06:18; ch09:700 | "Let that sink in", "dive into", "Additionally". |
| L3 | BLDC / STM32 | "Key takeaways" end-of-chapter blocks | Break the symmetric closing pattern in a few chapters. |
| L4 | All | Bold density | Trim bold-lead bullets in mid-chapter text. |

---

## 6. Are the current books already compliant with HUMAN_VOICE.md?

| Book | Compliant? | Why |
|---|---|---|
| BLDC | **No** | Brochure chapter intros, templated experience boxes, near-zero stories, a named company (Tesla) in a teaching box. |
| STM32 | **No** | Heavy AI vocabulary, brochure intros after Ch1, no stories. |
| Hardware Design | **No** | Voice is closest to the bench in the numeric explanations, but the stories are missing, bold is heavy, and the signpost templates repeat. |
| Secure Firmware | **No (fixable in minutes)** | Story and voice are good. Three fictional named firms violate the rule. Fix H1–H3 and it would pass, with em-dash density as a medium follow-up. |
| TinyML | **No** | Clean language but no stories and a textbook template. |

Note: HUMAN_VOICE.md is dated 2026-12-07 and the 2026-12-06 quality passes happened before it existed. Secure Firmware's 2026-12-06 report records that its voice edits were local and partial ("brochure closes" fixed), which is consistent with these findings.

---

## 7. Edits made in this pass (8 lines)

| File | Line | Change |
|---|---|---|
| `MotorBLDC_Revision3/all_book.tex` (and identical `all_book_2026-09-06.tex`) | 754 | "delves into" becomes "covers". |
| same | 10610 | Replaced "venture into the realm of sinusoidal control… unveils the mathematical elegance…" with a bench-level intro (audible buzz and ripple every 60 electrical degrees). |
| same | 10612 | Removed "journey… represents a paradigm shift… unlocks the true potential" and rewrote it plainly. |
| same | 13787 | Removed "The journey begins… delves into…". |
| same | 18196 | "represents a paradigm shift in how we control" becomes "changes how you control". |
| same | 20847 | "Your journey from theory to mastery begins now." becomes a concrete next action. |
| `Embedded System programming/al_book_version3.tex` | 16288 | Removed "comprehensive journey… learning journey continues". |
| `HW_Design_project/book_v2.tex` | 13247 | Section title "What We've Accomplished: A Journey Through Hardware Design" becomes "What We've Built". |

All edits are single-line replacements, so line numbers elsewhere in this report are unchanged. No technical meaning was altered. Nothing was compiled, built, published or pushed. The `\subsection{The Paradigm Shift}` heading at BLDC l.827 and the three fictional-company anecdotes were deliberately left for Nader's decision.
