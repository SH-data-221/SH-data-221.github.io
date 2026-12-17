# Three Roads: how I chose my stack (FlyRank AI Fluency, week 4)

My constraints: free only; I must be able to maintain and explain it; the work is code, so the site has to link
cleanly to GitHub repos and read well as long-form case studies; nothing has to be dynamic at launch (a contact form comes next).

The three options the AI laid out:

| Road | How | Free host | Backend? | Trade-off |
|---|---|---|---|---|
| No-code | Carrd or Framer | Their free tier | No | Fastest, but the site lives in someone else's builder and proves nothing about me as a developer |
| Plain HTML + CSS with AI | 2 files in a GitHub repo | GitHub Pages (Netlify also works) | Not yet | I own it, it's free forever and simple to maintain, and the repo itself shows I can ship |
| Framework | Next.js or Astro | Vercel or Netlify | Optional | Powerful, but overkill for one page, with more to maintain and break |

## My decision (my own words)
- I chose plain static HTML and CSS hosted on GitHub Pages because my portfolio only needs to load fast, stay easy to read, and link directly to my GitHub repos without extra moving parts.
- I didn't pick no-code because I want full control over the HTML and CSS in Git, zero vendor lock-in or monthly fees, and a workflow that matches how I already ship code.
- I didn't pick a framework because React or Next.js would add build steps, dependencies, and maintenance overhead for a single static page that does not even need JavaScript.
- **Can I maintain this?** Yes. It is just one HTML file and one stylesheet in a GitHub repo, so updating a case study or adding a project takes two minutes and a git push.
- **Do I need a backend yet?** Not yet. Right now the site only shows my work and links to email and GitHub, and when I add a contact form next, I can plug in a lightweight form endpoint or my own FastAPI service.

Live: https://sh-data-221.github.io. Screenshots: [desktop](desktop.jpg) · [mobile, 375 px](mobile.png)
