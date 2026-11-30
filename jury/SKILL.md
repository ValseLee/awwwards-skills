---
name: jury
description: Review any website the way an Awwwards juror would, from evidence alone, with observations instead of scores. Screenshots every page type on desktop, a throttled phone and reduced motion, measures LCP, CLS, FPS, axe, keyboard focus and hover feedback, audits SEO and metadata, then a critic in a separate session that never sees the code checks a pass/fail floor and writes cited observations on Design, Usability, Creativity, Content and the six developer areas, with a fix list, floor misses first. Use when someone asks to review, critique, rate, score or roast a website, portfolio or landing page, asks whether a site is good enough for Awwwards, or wants design QA of a live URL or a local build. Not for building or redesigning a site; use /awwwards for that.
---

# /jury

Review a website the way an Awwwards juror would: from what a visitor sees and what the browser
measures, never from the code, the design notes or what the owner meant. Hand back a card with a
pass/fail floor, cited observations under the Awwwards criteria, and a list of fixes. The card
has no scores.

**Not affiliated with Awwwards.** The criteria are theirs and public
(awwwards.com/about-evaluation). Say so on every card.

**Skill root:** the directory containing this file (`$SKILL`; substitute the absolute path in
commands). The scripts need Node 20+ and Playwright, plus axe-core for the accessibility pass.
`references/quality-bar.md` has the system, the floor, the ceiling marks and the critic brief.

## Why blind

Anyone who knows what a site is meant to do judges the intent instead of the screen. A juror
gets a URL and a few minutes. So the critic gets only screenshots and measurements: no source,
no `DESIGN.md`, no README, no pitch from the owner. If the user explains the idea, hold it until
the card is in, then compare (step 5).

## Workflow

### 1. Target

- **A URL:** review what is deployed.
- **A local project, no URL:** build it and serve the production output. Never review a dev
  server: unminified JS and dev overlays wreck WPO and add console noise.
  - Next.js: `npm run build`, then `npx next start -p 4400` in the background.
  - Static output (Astro, Vite, Next `output: 'export'`):
    `node $SKILL/scripts/serve.mjs <dist|out> --port 4400` in the background.
  - Anything else: its own production build and start commands.
- **A dev URL only** (localhost with hot reload): build production instead if the project is
  here. If it isn't, review it and say the WPO numbers are pessimistic.
- **Several URLs** ("mine vs theirs"): run steps 3 to 5 for each, each with its own new
  critic session, then put the cards side by side.
- **Behind a login or password:** it can't be reviewed. Ask for a public URL or a local build.

Evidence goes in `.jury/<host>/` in the current directory (`<host>` such as `example.com` or
`127.0.0.1-4400`). Use absolute paths for it below.

### 2. Tools

The scripts resolve Playwright and axe-core from their working directory.

- If the current project already has Playwright (`node -e "require.resolve('playwright')"`
  succeeds), run the scripts from there.
- Otherwise don't add dependencies to someone's project for a review. Install once into a cache
  folder outside it and run the scripts from that folder:
  ```bash
  mkdir -p ~/.cache/jury && cd ~/.cache/jury && npm init -y > /dev/null && npm i -D playwright axe-core
  ```
- If `shoot.mjs` reports no Chromium, run `npx playwright install chromium` once in that folder.

### 3. Evidence

```bash
node $SKILL/scripts/shoot.mjs <url> --crawl --nav --out <abs>/.jury/<host>/shots
node $SKILL/scripts/audit.mjs <url> > <abs>/.jury/<host>/audit.txt
```

- `shoot.mjs --crawl` takes one page of every type (home, each top-level page, one item per
  collection) plus the 404. For each: desktop at 1440, a phone at 390 throttled to a mid-range
  device (4x CPU, slow 4G), reduced motion, keyboard focus, rest/hover pairs for pointer
  targets, idle motion, and page-transition frames. Allow a minute or two per page.
- `audit.mjs` exits with code 1 when it finds a FAIL. That is a finding, not a broken run.
- For a quick look at one page, or a site that is one page, drop `--crawl` and pass `--max 10`
  to the audit. The card says it covers one page.
- **Check the evidence is real before reviewing.** Open `shots/home/d-01-hero.png` and
  `shots/summary.json`. A bot challenge, a login wall, an error page, or a blank frame with
  errors in `report.json` means there is nothing to review: stop and tell the user. A cookie
  banner is not a reason to stop. Visitors see it too, so it counts.
- Crawling is light: at most 40 HTML pages for the audit and 8 page types for screenshots.
  Don't raise those limits on a site the user doesn't own.

### 4. Critic

- **A separate session:** open a new session, apart from the one that built or edited the site,
  as a conversation the user can see. Give it the critic brief from `references/quality-bar.md`
  ("Critic brief"), with its three paths filled in (the rubric, `.jury/<host>/shots/`,
  `.jury/<host>/audit.txt`), and nothing else. It may be read-only: it replies with the card
  and writes no files.
- **No separate session possible:** review it yourself under the same brief, from the evidence
  alone, and mark the card as a self-review.
- **If you built or edited this site in this conversation**, a self-review isn't blind. Use a
  separate session, or say on the card that the review is not independent.

### 5. Card

Save the critic's reply, as it is, to `.jury/<host>/card.md`, and give the same card in chat.
The card format is in the critic brief. Then check the critic's "Claims to check" list against
what the owner told you or wrote down, and add a line under it for each claim: confirmed, not
found in the owner's material, or not checked.

Then, in chat only:
- If the user told you what the site is meant to say, one line: does the critic's reading
  match? If not, the site isn't saying it, and that is the first Creativity fix.
- The floor fails, if any, and the two fixes that would lift the site furthest.
- An offer: fix the list in this project if it's here, or run `/awwwards` in it for a redesign.

### Reviewing again after fixes

Run steps 3 to 5 again with a **new** critic session, never the earlier one, and never show it
the earlier card: it would anchor on the old verdicts. Before saving the new card, rename the old
one to `card-<n>.md`, then show the change per floor line and per heading.

## Rules

- No evidence, no verdict. Every floor verdict and every observation cites a screenshot file or a
  report field.
- Don't argue a verdict up. Dispute one only by pointing at a screenshot the critic misread.
- Judge the site on screen. Don't propose a new concept; fix what's there.
- Specific, not cruel: "m-03: the title wraps to five lines at 390 px; drop it to 14vw", never
  "the typography needs work". Someone made this.
