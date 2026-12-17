# How to add the next case study (keep-building plan)

This portfolio is meant to grow: every finished project becomes the next case. Adding one is a 30-minute job.

## Where it goes
- **On the site:** `index.html`, inside `<section id="work">`.
  - A big project goes as a new `<article class="case featured">` (the three-beat layout), directly under the capstone.
  - A smaller one goes as a new `<article class="case">` inside `<div class="grid">`.
- **In the case log:** a new `## N. Name` section in [`docs/CASES.md`](CASES.md), same three beats.

## Steps
1. **Interview first, write second.** Give the AI my voice card ("Direct, concrete, honest, calm, practical, no buzzwords")
   and the context files in this repo (`README.md` = proof statement, `docs/CASES.md` = existing cases and voice,
   `docs/STACK.md` = how the site is built). Ask it to interview me one question at a time:
   problem → what I decided and why → what broke → what came of it.
2. **Draft the three beats** from my answers: *the problem*, *what I did*, *what came of it*. Use my words.
3. **Check every claim against the repo**, the same rule that caught three overclaims in the first round. If the code
   doesn't do it, the case doesn't say it.
4. **Copy an existing `<article>` block** in `index.html`, then replace the tag line, title, three beats and the proof links
   (code / evidence / demo).
5. **Check it locally:** `python -m http.server` in this folder → open http://localhost:8000 at desktop and phone width.
6. **Publish:** `git add -A && git commit -m "Add case: <name>" && git push`. GitHub Pages is live in about 1 minute.
7. **Tell one person:** send the link to one person who fits the target reader (a CTO or backend lead).

## The next piece: AI tutor for Tunisian 9th graders (`ai-tutor-9eme`)
Next.js + Supabase pgvector + a Python RAG pipeline with Tunisian Derja support, to help students prepare for the national
exam. It's already listed on the site as "in progress". It becomes a full case once there is a public repo or demo, and one
measurable result (for example: retrieval accuracy on a set of real exam questions, or feedback from one real student).

It fits the proof statement directly: guardrails around unpredictable LLM output, for real users.

## The reminder
A recurring Google Calendar event, **"Portfolio: add the next case study"**, on the first Saturday of every month at 10:00,
starting **6 February 2027** (after the January exams). It sends a popup and an email reminder. Evidence: [screenshot](reminder.jpg). Each time: either add a
case, or write one line in this file about why not yet.

## The build context, preserved
Everything an AI needs to continue in my voice lives in this repo, not in one chat: the proof statement (`README.md`),
the voice card and cases (`docs/CASES.md`), and the stack decision (`docs/STACK.md`). Paste those three files into a new
Claude Project, or a new chat, and the next case is a short conversation, not a rebuild.
