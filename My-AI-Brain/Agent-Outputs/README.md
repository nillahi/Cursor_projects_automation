# Agent Outputs (by employee)

Open this folder to review what each AI employee delivered.  
Path: `My-AI-Brain/Agent-Outputs/`

Refresh anytime by running:

```bash
bash "/Users/naderilahi/Documents/Books_Amazon/_book_agent/publish_outputs.sh"
```

(Agents also call this script at the end of a successful run.)

---

## Folder map

| Folder | Employee | What you find |
| --- | --- | --- |
| `01-Catalog-KDP-Quality-Editor/` | **Catalog** | Book quality passes + new-book market ideas |
| `02-Brief-Chief-of-Staff/` | **Brief** | Weekly briefings (when that automation runs) |
| `03-Launch-Desk-OKDeal/` | **Launch Desk** | OKDeal launch task outputs |
| `04-Studio-Director/` | **Studio** | Video / creative outputs |
| `05-Ledger-Finance-Compliance/` | **Ledger** | Cost / compliance notes |

---

## Catalog (books) — how each book folder is organised

Under `01-Catalog-KDP-Quality-Editor/<Book-Name>/<date>/`:

| File | Meaning |
| --- | --- |
| `00-STATUS.txt` | Only if the pass is incomplete |
| `01-report.md` | Written review: critique, fixes, next steps |
| `02-changes.html` | Before/after text (+ figures when present) — open in a browser |
| `03-ebook.pdf` | Generated ebook PDF |
| `04-kdp-print.pdf` | KDP print interior PDF |
| `05-email-summary.txt` | Short email that was sent to Hotmail |
| `06-agent-state.json` | Machine status (chapters done, model used) |
| `figures/` | Before/after figure PNGs when the agent saved them |

### Books in this pass (2026-12-06)

| Book folder | Status |
| --- | --- |
| `BLDC-Motor-Control/2026-12-06/` | Complete — report, changes, ebook, print |
| `Hardware-Design/2026-12-06/` | Complete |
| `Secure-Firmware/2026-12-06/` | Complete |
| `TinyML/2026-12-06/` | Complete |
| `STM32-Embedded-Programming/2026-12-06/` | Incomplete (usage limits earlier) — see `00-STATUS.txt` |

### Market analyst (new ideas)

`01-Catalog-KDP-Quality-Editor/Market-Analyst-New-Book-Ideas/<date>/`

| File | Meaning |
| --- | --- |
| `01-ideas-pitch.html` | **Open this** — batch pitch with scores, competitor tables, sales cases |
| `02-ideas-batch.json` | Raw research data |
| `03-email-summary.txt` | Email body |
| `04-market-scan.txt` | Market scan notes |
| `06-ideas-tracker.md` | Full ideas tracker |
| `07-agent-state.json` | Numbers already sent |

---

## Tip

Start with the HTML files in a browser (`02-changes.html` or `01-ideas-pitch.html`), then read `01-report.md` for the written summary.
