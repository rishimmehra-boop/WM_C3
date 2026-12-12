# Scientific Wealth Management: Learning Companion

AI-enabled learning companion for **Chapter 3: Scientific Approach of Wealth Management** of *Wealth Management and Financial Planning Analytics*.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Source of the Claude artifact. It has no `<html>`/`<head>` wrapper because the artifact host adds one when publishing. |
| `site/index.html` | Standalone copy for any web host, such as GitHub Pages. |

## What's inside

- Full chapter in the reviewer's corrected wording: the scientific framework, the seven steps, KYCR and its eight dimensions, KYIA across all twelve asset families (§2.1–2.12), financial planning, asset selection and allocation, performance measurement, rebalancing and client reporting
- Overview: an interactive seven-step wheel, the TP7 goal-vs-benchmark snapshot, and every review comment in one place
- KYCR Profiler: capacity vs willingness scoring with the lower one governing, an indicative equity range, and flags for stated-vs-revealed tolerance (TP8) and post-loss caution (TP4)
- Asset Explorer: 32 instruments on a risk–return grid, filtered by horizon, risk, liquidity and purpose, each with its reviewer comments
- Allocation Lab: correlation and diversification (TP3), SAA with a TAA tilt, insured (floor-protected) allocation through a crash, and core–satellite costs
- Measure & Rebalance: absolute, relative and risk-adjusted returns (Sharpe, Treynor, alpha, Sortino), TWROR vs MWROR, drift and rebalancing bands, and a goal-based report (TP5, TP7)
- The chapter's 15 MCQs, AI-generated extra questions, the 8 thought-provoking questions, and an AI tutor grounded in the chapter

## Review comments on the printed chapter

The 75 highlighted corrections in the second-review PDF appear as blue comments (printed text struck through → replacement) beside the relevant section, asset class, lab or question. Additional clarifications:

- §2.4: the RBI minimum for Certificates of Deposit is ₹5 lakh, not ₹1,00,000; fresh Sovereign Gold Bond issues have been discontinued.
- Asset allocation: Brinson, Hood and Beebower explains the *variability* of returns, not their level.
- Step 5: simple excess return over a benchmark is not "alpha"; Jensen's alpha adjusts for beta.
- Step 7: the "Benefits of Scientific Client Reporting" wheel is garbled in the text layer; its five segments are listed.
- MCQ 10 still describes rebalancing as "buy low, sell high"; MCQs 3, 8 and 13 and TPQs 2, 7 and 8 use the reworded versions.

## AI features

The AI tutor runs only when the page is opened as a Claude artifact. On any other host, such as GitHub Pages, everything else works, and the tutor answers by searching the chapter text instead of calling the AI.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under *Source*, choose **Deploy from a branch**. Select the `main` branch and the `/ (root)` folder.
3. The companion is then live at `https://<user>.github.io/<repo>/site/`.
