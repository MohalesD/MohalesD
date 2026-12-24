# (Mo)hales Eddie Deis

**I build AI products for people who work alone or in very small teams, and I prove they work with evals before I claim anything.**

I'm a Miami-based product manager moving into AI product work after years running people operations for small firms. I ship small, measure what changed, and write down what broke. Most of what I build lives in private repos because it runs inside real businesses, so this page shows five products in detail, two you can download, and counts the rest.

> **Work in progress.** Public links to my evals, product design work, and agentic engineering playbooks are coming soon.

---

## The last nine months, counted

| | |
|---|---|
| **10** | full-stack apps with a database and sign-in, from early prototypes to products with daily users |
| **11** | single-file tools and small utilities, most shipped in under a week |
| **3** | live dashboards and interactive artifacts, including a commercial command center and a strategy game board |
| **12+** | agent loops on a schedule, covering daily briefs, commercial reviews, weekly strategy builds and follow-up tracking |
| **5** | design systems |
| **63** | Claude skills I wrote or substantially rebuilt, plus 2 plugins (one bundles 13 of the skills) and 3 Claude Code mods |
| **6** | written playbooks that govern how the builds run |
| **19** | numbered lessons in a ledger, each one a mistake I only want to make once |
| **35** | project repos started since March 2026, 27 of them private |

**Where the 11,000 contributions went.** GitHub counts about 11,000 contributions from me in the last year, and 98% of them sit in private repos. Three long-running products account for most of it, at roughly 5,400, 2,700 and 2,600 commits each. A large share of those commits were written by coding agents working to my specs, tests and review gates. Commit count measures activity, not value, so the proof lines below use other numbers.

---

## Five products up close

### AI Builder Journal · live
Solo builders lose ideas between sessions. A journal that captures notes by typing, voice, or live transcription, turns raw ideas into structured prompts, tracks builds, and hands ideas to Ada Coach for discovery.
**Proof:** I use it near-daily; at my Aug 27 count it held 137+ ideas, 58+ prompts, and 15+ tracked builds, all my own usage since March 2026. Its evals caught a real failure, a fix that was merged but never deployed.
[Live app](https://aibuilderjournal.com)

### Ada Coach · in development
Early-stage founders and product people skip customer discovery or run it badly. An AI coach that walks them through a discovery sprint using frameworks like Jobs to Be Done, assumption mapping, and The Mom Test, grounded by retrieval.
**Proof:** a retrieval similarity threshold set at 0.45 and verified two independent ways, plus a silent failure I found and removed where retrieval was quietly switching itself off. Next measured: latency and model-routing cost per session. Demoed to a 12-week AI PM cohort of about 23 peers.
[Live app](https://ada-coach.vercel.app)

### Welcome Portal · in production, public demo in progress
A luxury real estate firm's onboarding was paperwork and email chains. A branded portal that turns a new hire's first weeks into a guided experience, then grows into a directory, org chart, and employee lifecycle hub through offboarding.
**Proof:** the same product was cloned and rebranded for a prospect in under one hour, against a 30 to 45 minute target for future deployments. A sanitized demo with synthetic people is coming.

### Talent Brand Studio · open beta
Consultants and small recruiting teams are asked for employer branding with no designer and no copywriter. It reads a company's website and brand guideline PDF, translates the consumer brand into an employer brand kit, then drafts a four-week recruiting campaign, designed post cards, and a careers page, all in that company's own colors and fonts.
**Proof:** spec to live beta in 6 days, against a 7-day target. Tests written first caught 11 real bugs, and independent reviews with no build context found at least 78 more issues. The same build showed me where tests stop: every AI call was broken for days while all of them passed.
[Live app](https://talent-brand-studio.vercel.app) · open to try for a limited time

### HR Initiative Desk · hackathon winner
HR work agreed in meetings gets lost between the notes and the task list. A desk that reads meeting notes and proposes HR tasks for a person to approve, with sensitive items sealed to the people allowed to see them.
**Proof:** I conceived the product, set its direction, wrote the specs and led a five-person team to build it in a 48-hour hackathon, with evals, an MCP server and a voice agent. My Claude Code harness and I wrote about 95% of the lines in the repo; the team contributed docs, test fixtures, scripts and review.
[Live demo](https://hr-initiative-mvp.vercel.app/)

---

## Free to download

### PopFocus · open source, MIT license
People who work for several clients forget to press start, then guess at the end of the week. A popcorn tub that sits on the Windows desktop: one tap switches client, it pauses when you walk away, and it speaks up when you've drifted. A built-in MCP (Model Context Protocol) server lets Claude answer questions about your hours without being able to change them.
**Proof:** the manual runs the app's real code in your browser. A test in Claude Code caught invoice notes that didn't add up, and the fix is in the release.
[Install or read the code](https://github.com/MohalesD/popfocus-app) · [Try it in the browser](https://mohales-deis.vercel.app/playthings/popfocus/)

### MoSnip · open source, MIT license
The built-in Windows snipping tool kept opening late, and it was worst in webinars. MoSnip is there the moment you press the key: drag, let go, paste. It can also watch a webinar, save each new slide by itself, then set aside the near-duplicates.
**Proof:** the whole program is one C# file you can read, built on your own PC with the compiler Windows already has. GitHub installs it, scans it and starts it on real Windows after every change.
[Install or read the code](https://github.com/MohalesD/mosnip-app) · [Try it in the browser](https://mohales-deis.vercel.app/playthings/mosnip/)

---

## How I build

I treat the AI coding setup as a product of its own. The model is one part. The harness around it (the instructions, skills, hooks, review gates and memory it works inside) decides whether a long agent run ends in working software or in confident nonsense. Most of my learning this year has been harness engineering: finding where an agent needs a wall, where it needs a checklist, and where it needs to be left alone.

That work is written down as playbooks, and every build runs under them:

- **Rigor follows blast radius.** Sign-in, permissions, data isolation and AI output handling get the strictest tier. A settings screen does not.
- **Whoever writes the tests doesn't write the code.** A separate agent writes failing tests from the spec, blind to the implementation.
- **Fresh eyes before merge.** A reviewer with no build context reads every risky change. Those reviews have found more than my tests have.
- **"Not run" is a result.** A check that didn't run is reported as NOT RUN, never implied as a pass.
- **Route the model to the step.** The strongest model for architecture and review, a faster one for mechanical work.
- **Versions sit side by side.** Specs, decisions and changelogs are append-only, so I can always see what changed and why.

Each playbook started as a retrospective on a build that went wrong somewhere. They get revised when a build proves them wrong again.

## Playthings

Small things I build because I wanted one. No client, no roadmap.

[![MoSnip: a selection frame around a Miami sunset with a lifeguard tower and palm trees](https://mohales-deis.vercel.app/playthings/mosnip.png)](https://mohales-deis.vercel.app/playthings/)

**MoSnip** is a snipping tool that's there the moment I press the key. The built-in Windows one kept opening late, and it was worst in webinars, so I made my own. The whole program is 62 KB. It can also watch a webinar and save each new slide by itself.
[See the Playthings](https://mohales-deis.vercel.app/playthings/) · [Read the manual](https://mohales-deis.vercel.app/playthings/mosnip/)

[![PC Vitals, tells you when your computer is about to run out of room: a cut-paper Miami skyline with palm trees and a cream paper heartbeat running above the water](https://mohales-deis.vercel.app/playthings/pc-vitals-card.jpg)](https://mohales-deis.vercel.app/playthings/pc-vitals/)

**PC Vitals** warns me before my computer runs out of memory. I run heavy: coding agents, a second set doing adversarial testing, Docker, and round after round of tests across three screens. When all of that is going, I want to know memory is running out while I can still close something on my terms, instead of losing the session. It's a small number in the corner that turns amber, then red.
[Try the interactive manual](https://mohales-deis.vercel.app/playthings/pc-vitals/) · [Read it as a PDF](https://mohales-deis.vercel.app/playthings/pc-vitals/PC-Vitals-manual.pdf)

---

## Still working on

- A sanitized public demo of the Welcome Portal with synthetic people
- Publishing my evals, playbooks and build retrospectives
- Bring-your-own-key access for Talent Brand Studio, so the beta can stay open
- Latency and cost-per-session instrumentation for Ada Coach
- Setting the rigor tier per build, after one small build got production-platform treatment it didn't need

[LinkedIn](https://www.linkedin.com/in/mohalesdeis)

*Last updated: 2026-12-23*
