# EU Machinery Regulation (EU) 2023/1230 — 30-Second Free Scope Checker

Free single-file static web page for GitHub Pages: **EU 기계규정 (EU) 2023/1230 적용 대상 30초 무료 체크기**.

- **Planned live URL:** https://suapapa79.github.io/EU-Machinery-Check/
- **Status:** built locally · git initialised with first commit · **not pushed yet** (the public GitHub repository does not exist yet)
- **Cost:** $0 (GitHub Pages free plan)
- **Scope:** this page belongs to the mvp-04 EU Machinery product only. No links or references to other products or lines.
- **Brand:** `RYUCO` (no personal name, email, phone or company name anywhere)

## Files

```
deploy/
├── index.html      the whole checker (inline CSS + vanilla JS, zero external requests, KR/EN toggle)
├── robots.txt      allow all + sitemap URL
├── sitemap.xml     single-URL sitemap
├── .nojekyll       serve files as-is on GitHub Pages
└── README.md       this file
```

`verify_web.py` (automated logic/content verification) lives **outside** this folder at `../verify_web.py` so the test tokens (PII scan list) are not published.

## What the page does

- **Hero + D-Day:** date of application **2027-01-20** (Directive 2006/42/EC repealed the same day, Art 51(2), no grandfathering), Art 50(1) penalties **2026-10-20** (already in force), Corrigendum C1 note. The D-Day badges are computed live from the visitor's clock (`D-N` / `D-DAY` / `시행 중 (D+N)`).
- **Step 0 scope checker (15 questions):** direct port of the v0.4 workbook sheet `02_적용판정_Scope`.
  - Answers: `예 / 아니오 / 불명` (Yes / No / Unknown); unanswered is the default. Clicking a selected answer again clears it.
  - Group A — Q01–Q04 (required): machinery / related product / partly completed / Art 2(2) exclusion.
  - Group B — Q05–Q07 (Q06·Q07 required when Q01 or Q02 = Yes and Q03 ≠ Yes): ML self-evolving safety function, Annex I Part A (1–6), Annex I Part B (1–19).
  - Group C — Q08–Q15 (optional, collapsible): transitional provisions, existing EC type-examination certificate, sensor-fed/remote/autonomous, wireless control, Annex III chapters 2–6, non-professional use, digital instructions/DoC.
  - **HOLD rule kept exactly:** any required question left blank or answered `불명` holds both the applicability verdict and the conformity route (never falls through to "Module A" / "Notified Body"). An Art 2(2) exclusion answered `예` or `불명` overrides the route and never displays a notified body.
  - Result panel: status badge, verdict, conformity route, additional notes (Q05 · Q08 · Q10 · Q14/Q15) and triggered flags (Q09 · Q11 · Q12 · Q13), plus a pending counter (blank + unknown out of 15).
- **What changes on 2027-01-20:** 7 cards (Annex I Part A/B, Annex III 1.1.9 cybersecurity, Annex III 1.2.1 AI/autonomous + 1.2.6, Art 10(7)–(8) digital instructions/DoC, Annex IV Part A(m)–(n) + 10-year retention, economic operators + (EU) 2019/1020 + Annex III 1.5.1–1.5.16, Art 52(1)–(2) transitional provisions).
- **Annex I reference:** Part A (1–6) — notified body required; Part B (1–19) — Module A only with harmonised standards or common specifications fully applied; full legal lists in collapsible `<details>` (Korean wording from the v0.4 workbook, English wording from EUR-Lex consolidated text 27.07.2026).
- **Korean / English toggle:** every page string, question and result message is bilingual (`data-i18n` + `EUMC.I18N`); language is stored in `localStorage` (`eumc-lang`).
- **Theme toggle:** light / dark (`localStorage` `eumc-theme`, respects `prefers-color-scheme` on first visit).
- **CTA:** Gumroad product — *EU Machinery Regulation (EU) 2023/1230 — KR/EN Export Compliance Checklist Lite v0.4* — **$29** → https://suapapa.gumroad.com/l/eu-machinery-2023-1230-kr-en-checklist-lite (new tab, `rel="noopener noreferrer"`).
- **Disclaimers:** standard Korean disclaimer + English disclaimer in the footer, honest limits list, AI-assisted disclosure, and the official EUR-Lex link.

## Logic parity with the v0.4 workbook (sheet `02_적용판정_Scope`)

| Element | Workbook (Excel) | This page (JS `EUMC.evaluate`) |
|---|---|---|
| Required blanks `H14` | Q01–Q04 blank + (if (Q01 or Q02 = 예) and Q03 ≠ 예) Q06/Q07 blank | `helpers().h14` — identical |
| `H15` / `H16` / `H17` | Q03 = 불명 / Q06 or Q07 = 불명 / Q01 or Q02 = 불명 | `h15` / `h16` / `h17` — identical |
| Verdict / route order | Q04 예 → Q04 불명 → H14 → H15 → H17 → (route) Q01–Q03 all 아니오 → Q03 예 → H16 → Q06 예 → Q07 예 → Q06·Q07 아니오 → held | `verdictOf()` / `routeOf()` — identical branch order |
| Secondary notes | Q05, Q08, Q10, Q14/Q15 formulas | same wording, code-based messages (`S05_*` … `S15_*`, `S14_*` suffix) |
| Triggered flags | Q09, Q11, Q12, Q13 formulas | same wording (`F09_*` … `F13_*`), tone: alert / pending / muted |
| Pending KPI | `COUNTIF(E15:E29,"") + COUNTIF(E15:E29,"불명")` | `evaluate().pending` |

`verify_web.py` checks this against the real `.xlsx` evaluator (openpyxl + `_build/formula_eval.py`) on representative scenarios, and runs the 432-combination sweep (`Q01/Q02/Q03 × Q06/Q07`, Q04 = 아니오) that the workbook regression suite uses.

## Privacy / zero-dependency

- Single static HTML file. Inline CSS + vanilla JS only. **No external script, stylesheet, font, image, iframe, fetch/XHR, WebSocket, analytics or cookies.**
- Answers are held in memory only; they are never sent or persisted. The only values stored are `eumc-lang` and `eumc-theme` in `localStorage`.
- The only outbound links are:
  - `https://suapapa.gumroad.com/l/eu-machinery-2023-1230-kr-en-checklist-lite` (paid checklist, $29)
  - `https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02023R1230-20260727` (official consolidated text)
- No personal information: no name, email, phone, address, handle or company name is present in any file.

## Run locally

```bash
cd studio/lab-experiments/mvp-04-eu-machinery-2023-1230/deploy
python3 -m http.server 8080
# open http://localhost:8080/
```

Or open `index.html` directly in a browser.

## Verify

```bash
cd studio/lab-experiments/mvp-04-eu-machinery-2023-1230
python3 verify_web.py
# → prints "TOTAL: N checks — N passed, 0 failed" and writes verify_web_output.txt
```

Requires Python 3.12, `quickjs` (runs the page's own JS core and UI against a minimal DOM stub), `openpyxl` + `_build/formula_eval.py` (workbook parity), and the v0.4 workbook in `product/`.

## Deploy to GitHub Pages ($0) — pending

1. Create a new **public** repository named `EU-Machinery-Check` (GitHub Pages paths are case-sensitive — keep this exact case).
2. Push this folder (its `.git` already has the first commit) to the repository's `main` branch:
   ```bash
   git remote add origin https://github.com/suapapa79/EU-Machinery-Check.git
   git push -u origin main
   ```
3. Repository → **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save**.
4. After 1–2 minutes the page is at https://suapapa79.github.io/EU-Machinery-Check/.
5. If the repository name differs, update the URL in these 5 places (exact case): `index.html` canonical link, `og:url`, JSON-LD `url`, `robots.txt` Sitemap line, `sitemap.xml` `<loc>`.

## Disclaimer

본 자료는 EU Machinery Regulation (EU) 2023/1230 대응을 위한 실무 참고 및 자가진단 도구입니다. 공식 CE 인증, 법률 자문 또는 개별 제품에 대한 최종 적합성평가를 대체하지 않습니다.

This material is a practical reference and self-assessment tool for addressing EU Machinery Regulation (EU) 2023/1230. It does not replace official CE certification, legal advice or a final conformity assessment for an individual product.

AI disclosure: planning, copy, logic implementation and translation used AI tools; legal wording, dates and the decision logic were checked against the official EUR-Lex texts (consolidated 27 July 2026, incl. Corrigendum C1) on 2026-12-26 and covered by automated tests.
