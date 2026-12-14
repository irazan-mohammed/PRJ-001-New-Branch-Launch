# PRJ-001 | Completion and quality assurance report

**Release:** v1.1 | Integrated Project Management simulation  
**Status:** All requested preparation deliverables created; publication and owner review remain outstanding.  
**Method:** Source file inspection, formula-driven workbook development, independent arithmetic and dependency checks, scenario checks, document/slide rendering and archive verification.

## 1. Input review and corrections

| Uploaded input | Finding | Resolution |
|---|---|---|
| Business Case Backup | Substantive sections 1–4 were present; right-to-left ordering and heading numbering were malformed; growth-focus Option A score was 2.0 instead of the Excel result 2.40. | Preserved the substantive text and option analysis, rebuilt the cover and LTR page layout in Executive Navy/Arial, corrected 2.40, added completed financial feasibility and conditional approval gate. |
| Options Analysis | Weighted base scores 3.00, 3.55, 3.80; cost focus A/B tie (3.70), C 3.20; growth focus 2.40, 3.40, 4.25. | Retained the uploaded workbook byte-for-byte; used its values in the Business Case and presentation. |
| Financial Analysis 14.4 | Four sheets existed. CAPEX actual formula total was SAR 572,500, not the earlier conversational SAR 582,500. B7 had an invalid legacy 1–5 whole-number validation despite the 120-day input. | Preserved input tables and existing formula model; removed the overlapping legacy validation, applied appropriate positive/range validations, linked workstation/computer quantities to workforce input, completed Financial Feasibility, and added liquidity caution. |
| Portfolio Progress Tracker | 53 original PRJ-001 tasks and earlier resume point were outdated. | Consolidated to 30 items, 29 complete, one external publication gate pending; retained PRJ-002–006 roadmap and updated dashboard formula ranges. |

The upload's financial model is the authority for financial input values. The Options Analysis workbook was not regenerated. The revised Business Case is a layout-normalised successor, not a byte-identical preservation of the original cover objects. The uploaded source files remain unchanged in the conversation.

## 2. Decisions and modelling assumptions

- Use relative Day 1–120 rather than inventing a start date. Create 14 leaf work packages and checkpoints at Days 40, 80, 120. Exact dates, predecessors, progress fractions and simulated actual spending are authored scenario inputs, not historical data.
- Keep launch cost BAC at SAR 757,000; SAR 93,000 held funding sits outside EVM. Map all 23 CAPEX/pre-opening line items once. Annual OPEX is not a launch expenditure.
- A simulated approval (CR01) authorises up to SAR 15,000 of held funding; no baseline reset. Final net overrun is SAR 5,500 against BAC, with SAR 87,500 of funding remaining. This is not a real signature, approval or expenditure.
- PV uses linear phasing over each work package; EV uses evidence-based simulated completion fractions. Interim EAC = BAC/CPI; final EAC = actual cost. The zero-budget readiness and closure gates are tracked separately from monetary EV.
- Maintain internal workbook links and avoid fragile external file links for repository portability. The cost baseline snapshot is traceable to source cells, but must be reconciled manually if assumptions change. CSVs are static release extracts.
- Shared project-team labour is assumed absorbed by existing HQ overhead. Branch workforce is separate. Role allocation, risk ratings, meeting content, acceptance evidence, procurement timing and benefits measurement ownership are scenario choices.
- Finance: five-year annual cash-flow horizon, discounting at year end, initial spend at Year 0, cash-on-cash ROI (cumulative net cash divided by initial spend), simple interpolated payback. No tax/Zakat, financing, terminal value, replacement CAPEX or working capital release. Demand, commercial margins and monthly liquidity are unvalidated. No market quotations or real supplier records are asserted.

## 3. Test evidence

| Test | Expected / observed | Result |
|---|---|---|
| Source capital and setup cost | 572,500 + 184,500 = 757,000 | Pass |
| Funding reconciliation | 757,000 + 93,000 = 850,000 | Pass |
| Options growth-focus score A | 2.40 in workbook and revised Business Case | Pass |
| Duration validation | B7:B8 positive whole-number rule; old B7 1–5 rule removed in exported XML | Pass (rule configuration) |
| Financial base case | NPV 3,890,219.69; ROI 750.988%; payback 1.24863 years; net cumulative cash 5,684,981.82 | Pass (formula results independently recalculated) |
| One-year horizon | Net cash −283,000; NPV −326,090.91; no payback | Pass; restored to five years |
| Low-revenue case (SAR 1m year 1) | Negative NPV, no payback, Reassess | Pass; restored to SAR 10m |
| Cost mapping | All 23 cost inputs allocated once to 14 work packages; total 757,000 | Pass |
| Planned / actual dependencies | All explicit FS links finish strictly before successor starts | Pass (independent check) |
| Cumulative snapshot integrity | Completion fractions and actual cost non-decreasing by package; 42 rows | Pass |
| Day 40 PV/EV/AC | 151,295.82 / 130,800 / 150,000; SPI 0.86453; CPI 0.87200 | Pass |
| Day 80 PV/EV/AC | 616,897.73 / 594,000 / 609,000; SPI 0.96288; CPI 0.97537 | Pass |
| Day 120 PV/EV/AC | 757,000 / 757,000 / 762,500; SPI 1.00; CPI 0.99279 | Pass |
| Final funding / cost variance | 87,500 remaining; CV −5,500 | Pass |
| Readiness and workforce | 10/10 mandatory checks; 25 staff | Pass (simulated evidence) |
| Project Control Quality Checks | 10 worksheet checks display PASS | Pass |
| Tracker | 29/30 PRJ-001 tasks, 96.7%; portfolio equal-weight average 16.1%; PRJ-002–006 not started | Pass |
| Spreadsheet formula error scan | No cached error-type cells detected in final workbook XML | Pass (static scan, not full desktop Excel compatibility test) |
| Visual review | Word pages, presentation, PDF and selected Excel ranges rendered for review | Pass (selected workbook range preview; not every sheet exhaustively inspected in desktop Office) |

## 4. Deliverable inventory

- `01_Initiation/`: completed Business Case; untouched source Options Analysis; completed Financial Analysis with feasibility sheet.
- `02_Planning_and_Control/`: integrated control workbook (16 worksheets) and charter/management plan.
- `03_Closure/`: final report, handover, lessons learned and closure record.
- `04_Portfolio/`: four-page case study PDF; seven-slide editable PowerPoint; LinkedIn draft.
- `05_Data/`: ten reusable CSV tables plus dictionary.
- `06_Review/`: this report.
- Root: repository README and updated six-project progress tracker.

## 5. Remaining limitations and release gate

All preparation deliverables are complete to the scope of the simplified portfolio simulation. No actual operational launch, supplier acceptance, workforce record or real business outcome has been established. No external publication, account action, purchase, API call or paid service was performed. No desktop Microsoft Office interactive validation test or actual GitHub link test was performed; open the Excel, Word and PowerPoint files locally and review display and formula recalculation before publication. Actual performance benefits are not measured. Finance assumptions require evidence for any real-world decision. The cross-workbook cost mapping and CSV release are snapshots; reconcile and regenerate if inputs change.

**Next step:** Portfolio owner reviews and understands the work, verifies local rendering, and decides whether to publish on GitHub and LinkedIn. Record publication/link verification as complete in Portfolio Progress Tracker only after this happens. Do not begin PRJ-002–006 automatically. No upload or publication is represented as done.
