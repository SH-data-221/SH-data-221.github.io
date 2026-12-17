# Framed cases (FlyRank AI Fluency, week 2: Frame It as Cases)

**Voice card:** Direct, concrete, honest, calm, practical, no buzzwords.
**Audience:** the CTO or lead backend engineer at a small SaaS or AI-product startup. **Action:** open a repo, then email me for a technical call.

**How these were made:** an AI interviewed me project by project, and I answered in my own words. The AI drafted each case
from my answers and checked every claim against the code. It corrected three places where my answers claimed more than the
repos do (no robots.txt check in the scraper, no separate validation step in the PDF generator, and the real cause of the
capstone's 500s). I approved the result.

## Before / after
- **Generic AI line:** "Every project below is public, tested, and comes with the evidence: test runs, failure probes, and an honest log of what broke."
- **My version (now on the site):** "Every project here is public on GitHub with real test runs, failure checks, and notes on what actually broke while I built it."

## 1. Lead-capture widget platform (capstone): [repo](https://github.com/SH-data-221/flyrank-capstone-widget-platform)
**The problem.** Small businesses and content sites want a signup form on any webpage without building a backend for it. The form lives on someone else's site, so it gets bots, floods, and broken input from strangers.
**What I did.** A one-line embed that collects leads safely: per-IP and per-widget rate limits, a honeypot for bots, strict validation that always answers with clean JSON errors, and duplicate-safe resubmits. The confirmation email and webhook run as background jobs with retries and an alert, and the geo lookup falls back from one provider to another and then to none. A slow or dead third party never makes a real visitor wait on a spinner or see an error.
**What came of it.** 18 passing tests and all six acceptance probes proven against the live server. The bug that taught me most: every submit returned 500 the first time the real server ran, because of a database connection shared across threads. The tests had passed, but the full request path hadn't.

## 2. LLM enrichment endpoint: [repo](https://github.com/SH-data-221/flyrank-be07-llm-enrich)
**The problem.** Turn messy book details into clean, structured classifications with an LLM, without letting a malformed AI answer break the rest of the application.
**What I did.** I treated the model like an unreliable external dependency. Every answer is validated, borderline answers get one cheap repair attempt, and bad ones are quarantined. A kill switch cuts all LLM calls at once if the provider fails or costs spike. A bad key fails fast with a clear error instead of hanging.
**What came of it.** An eval set scored 7/8, then 8/8 after one prompt change (versioned, so the two can be compared). Most of the time went into provider hiccups (404s, 503s, key problems) and the last edge case, not into writing the prompt.

## 3. PDF report generator: [repo](https://github.com/SH-data-221/flyrank-be08-pdf-report-generator)
**The problem.** Teams need clean, shareable PDF reports built automatically from backend data, not by hand.
**What I did.** One SQL aggregation feeds an HTML template that headless Chromium prints to A4. Print CSS repeats the table header on every page and never slices a row across a page break. Asking twice on the same day returns the same report instead of building a duplicate.
**What came of it.** A 4-page report that someone can actually send. The lesson: layout edge cases (long strings, big tables) can silently ruin pagination unless you test with real, messy data.

## 4. Polite web scraper: [repo](https://github.com/SH-data-221/flyrank-be05-polite-scraper)
**The problem.** Collect structured data from a public site without hammering it or breaking on bad pages.
**What I did.** An honest user-agent, at least 0.6 s between requests, timeouts, one retry only for timeouts and 5xx, never for 404 or 403, and a local cache so a re-run doesn't touch the network. Every record is schema-validated, and each run writes a report.
**What came of it.** Most of scraping turned out to be defensive engineering, not parsing HTML.

## 5. Foundations: Task API, memory then SQLite: [v1](https://github.com/SH-data-221/flyrank-be01-task-api) · [v2](https://github.com/SH-data-221/flyrank-be02-task-api-sqlite)
In memory, everything vanishes on restart and the data is forgiving. Moving to SQLite forced real persistence, explicit schemas, and proper ID and state handling across requests and restarts.

## Bio and CTA
See the About and Contact sections of https://sh-data-221.github.io
