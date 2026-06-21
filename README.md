# DiabeticTruth

**Sourced diabetes facts you can verify yourself.** → [diabetictruth.org](https://diabetictruth.org)

The human-readable, cited-fact layer of [OpenDiabetic](https://opendiabetic.com). Every
published claim links to an authoritative source (NIDDK, IWGDF, ADA, CDC). DiabeticTruth
**educates and organizes — it never diagnoses.** Readers are always told to confirm anything
about their own body with a clinician.

> Editorial rule: **if a claim has no authoritative source, it doesn't publish.**

It's the same spine that grounds OpenDiabetic's on-device helpers — facts flow out to people;
private health data never flows anywhere.

## Structure (static site — no build step)
| File | Purpose |
|---|---|
| `index.html` | Home — the promise, answer-first, `Organization` schema |
| `foot-care-daily.html` | Flagship article — every claim cited inline + `MedicalWebPage`/`FAQPage` schema |
| `llms.txt` | Tells AI/answer engines what we are + the sourced-truth rule (GEO) |
| `robots.txt` | Explicitly welcomes GPTBot / ClaudeBot / PerplexityBot / Google-Extended |
| `sitemap.xml` | Page index |

## Deploy
Cloudflare Pages, connected to this repo (build command: none · output dir: `/`).
Custom domain: `diabetictruth.org`.

## Sources cited so far
- [NIDDK (NIH) — Diabetes & Foot Problems](https://www.niddk.nih.gov/health-information/diabetes/overview/preventing-problems/foot-problems)
- [IWGDF 2023 Guidelines](https://iwgdfguidelines.org/guidelines-2023/)
