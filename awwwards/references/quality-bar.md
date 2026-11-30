<!-- Generated from jury/references/quality-bar.md by tests/_gen/build.py; edit there, not here. -->
# The quality bar: the floor, the ceiling marks, and the critic brief

The frame is the Awwwards evaluation: four criteria and six developer areas, public at
awwwards.com/about-evaluation (verified Oct 2026). These skills use it as headings for observations,
not as a score. They give no numbers, no weighted overall and no award estimate, and they are not
affiliated with Awwwards.

A review has two parts:

- **The floor:** pass or fail lines that even a careless build should clear. Each line names the
  file or report field that decides it. A miss is fixed before anything else.
- **The ceiling marks:** what the best sites do, in order, per criterion. They are a reference for
  saying how far a site got, never a bar it must clear.

## The system (awwwards.com/about-evaluation, verified Oct 2026)

| Criterion | What reviewers actually judge |
|---|---|
| Design | Craft and control: the typographic system, layout and negative space, color and contrast, consistency, detail. Sites that feel "inevitable" read highest. Piling on effects reads as a lack of control. |
| Usability | Orientation in under 3 s, clear navigation, load time, responsiveness on real phones, accessibility (keyboard, focus, reduced motion), feedback on interaction. |
| Creativity | Originality with intent: an idea that could not be moved to another brand. Generic tropes are discounted. |
| Content | Real, specific copy and imagery integrated into the design. Placeholder content is noticed. |

The developer review looks at six areas: **Semantics/SEO, Animations/Transitions, Accessibility,
WPO (web performance), Responsive Design, and Markup/Meta-data.**

## What gets punished

- A polished template with no point of view. Effects bolted on rather than choreographed.
- Hard cuts or plain fades between states ("craft lives between states").
- A WebGL hero at 18 to 20 fps on a mid-range phone, a 9 MB page, a 6-second progress bar.
- Desktop-only thinking: a broken or squished mobile layout.
- A custom cursor that hides the native one, missing focus states, low contrast.
- A dead site: primary hovers that only swap a color, a concept that freezes the moment the
  visitor stops. Reviewers call it
  "static" or "a template" even when the frames are well composed.
- Lorem ipsum, stock imagery, machine-translated copy.
- Borrowed concepts: this season's horizontal gallery, the same distortion everyone ships.

## Generic tells (count them on screen)

The AI defaults from the /awwwards skill's `references/art-direction.md` ("Defaults to avoid")
that a screenshot can show. Each one seen goes on the card with its file. They are not floor lines: they
pull a site toward the lowest Design and Creativity marks, and one that the concept clearly calls
for is noted, not held against it.

- Three or more boxes of the same shape side by side (a border all round, or a filled rounded box).
- A SaaS card kit: identical rounded cards with the same soft shadow, often on a gradient wash.
- A small tracked uppercase label (eyebrow) above every heading.
- 01 / 02 / 03 numbers on things that are not a sequence.
- "A · B · C" meta strings, or a "→" appended to every link.
- A purple-blue gradient glow, or frosted glass panels on most surfaces.
- A centered hero over a blurred blob or circle.
- One word of the headline picked out in italic serif or color as the only typographic idea.

## Critic's self-test (do this on your screenshots)

1. Screenshot the hero. Is the static frame strong on its own?
2. Throttle (4x CPU, slow 4G). Does it still paint quickly and hold its frame rate? `shoot.mjs`
   runs its mobile pass this way: read `mobile.vitals` and `mobile.scrollFps`.
3. Watch the transitions between states, not just between pages.
4. Toggle reduced motion. Is the site complete and calm?
5. Open it at phone width. Is it designed, or squished?
6. Point at things. Do the links, buttons and images answer in one voice? Leave the mouse
   still for five seconds. Does the concept still breathe?

## The floor (pass, fail, or can't tell)

Judge each line from the evidence named in it. **Can't tell** is a verdict: use it when the
evidence doesn't show the thing (a menu that hides the contact link, a page the crawl didn't
reach), and say what is missing. Rows 1, 2, 9 and 10 are for personal portfolios; on any other
kind of site mark them "not applicable".

`shoot.mjs` measures a phone at 390 px and a desktop at 1440 px. A floor written for 375 and 1280
is checked here at 390 and 1440; the narrower 375 is not measured.

| # | Line | Passes when | Evidence |
|---|---|---|---|
| 1 | Four-part order | Scrolling the home page meets, in this order: a first screen (name or slogan, a line about the person), the work (with a who-am-I part), an optional career part, and a contact footer. | `d-01-hero`, `d-*-scroll`, `m-*-scroll` |
| 2 | Contact on the first screen | The first screen shows a way to reach the person: an email, a contact button, or a link to the contact part. | `d-01-hero`; `m-01-hero` (behind a menu button: write it down, not a fail) |
| 3 | No sideways overflow | No horizontal overflow on the phone or the desktop. | `report.json` `mobile.overflowX`, `desktop.overflowX` (`offenders` names the cause); `summary.json` `overflow` |
| 4 | Tap targets | No link or button under 24 by 24 px on the phone, inline text links in a sentence aside. | `report.json` `mobile.smallTargets` (lists up to 8); `summary.json` `smallTargets` |
| 5 | Image text | Every image has an `alt` (empty is fine for decoration). | audit: no `img without alt` FAIL; `report.json` `a11y.violations` has no `image-alt` |
| 6 | Visible focus | Tabbing lands on visible things and each stop looks focused. | `report.json` `keyboard.noVisibleFocus` and `keyboard.invisibleFocus` empty; `k-01`..`k-04` frames. Both lists are heuristics: open the frame of a listed stop before failing it |
| 7 | Reduced motion | With reduced motion on, nothing keeps moving and no text stays hidden. | `report.json` `reduced.moving` false, `reduced.hiddenText` 0; `r-01-hero`, `r-02-mid` |
| 8 | No placeholder | No lorem ipsum, "coming soon" blocks, sample names, empty links or template text. | audit: no `placeholder content` FAIL; every screenshot |
| 9 | Facts | Every number, award, client, employer and self-praising line on screen is something the person said. The critic can't check this blind: it lists them, and whoever launched it checks the list against the person's own notes. | the card's "Claims to check" list |
| 10 | One featured work | One work is shown in its own way (its own layout, size or motion pattern), not as one more tile in a row of equal tiles. | `d-*-scroll`, `m-*-scroll` |

## Ceiling marks (no numbers)

For each heading, say which mark the site reaches and quote the evidence. The marks go up in
order; a site can reach a mark in one part of the page and not another, so say where.

**Design**
- *template:* clean and consistent, but could be any template; safe type; uniform spacing.
- *system:* a clear typographic system, an intentional palette, good hierarchy; one or two memorable compositions.
- *composed:* every frame composed; type used as image; rhythm varied on purpose; every detail designed (hover, focus, captions, footer, 404).
- *inevitable:* nothing to add or remove, and a visual language you could recognize from a crop.

**Usability**
- *works:* it works, but the loader is long, nav is unclear on some page, mobile is squished, or the frame rate drops.
- *clear:* fast, clear nav, mobile works, reduced motion is acceptable.
- *for the hand:* instant orientation, mobile composed for the hand, transitions never block, accessibility basics complete, 60 fps, every primary hover target answers in the site's own motion, not a color swap alone (`h-*` pairs; `hover.noHoverChange` empty).
- *frictionless:* all of the above, plus delightful feedback everywhere and zero friction on every device.

**Creativity**
- *assembled:* known patterns, competently assembled.
- *specific:* one idea specific to the subject, partially carried through.
- *driven:* the concept drives layout, motion and the signature moment; something reviewers haven't seen this month.
- *reference:* a new interaction idea that becomes a reference for others.

**Content**
- *generic:* placeholder-feeling or generic copy.
- *specific:* specific copy, honest imagery, a clear story.
- *voiced:* copy with voice and real substance; case studies explain the problem, the idea and the outcome.

**Developer areas.** Use the `audit.mjs` and `shoot.mjs` reports as evidence. The audit reads
the HTML the server sends, while `report.json` reads the page after JavaScript ran. When they
disagree (the audit finds no `<h1>`, `desktop.h1` lists one), the element only exists after
JavaScript: that is a Semantics/SEO risk, not a missing element. The right-hand column is the top
mark of each area; say which of its items the site has and which it misses.

| Area | Evidence | Top mark |
|---|---|---|
| Semantics/SEO | audit: lang, one `<h1>`, heading order, `<main>`, titles, descriptions, canonical, robots, sitemap, JSON-LD, 404 status | 0 audit FAILs in the area, a unique title and description per page, a real 404 |
| Animations/Transitions | `d-90`..`d-92` frames, `h-*` pairs, `hover`, `desktop.idleMotion`, `scrollFps` | a continuous transition between pages, no primary target in `noHoverChange` or a text-color-only `colorOnly`, smooth scroll, a concept that still moves at rest when it is big enough to need it |
| Accessibility | `a11y` (axe), `keyboard`, `k-*` and `r-*` frames, `reduced.hiddenText`, `reduced.moving` | 0 serious or critical axe violations (contrast included), a skip link first (`keyboard.skipLinkFirst`), every focus stop visible, the floor's reduced-motion line |
| WPO | `mobile.vitals`, `mobile.loaderMs` (null: no loader), `desktop.settledMs` and `mobile.settledMs`, `mobile.loadMs`, `mobile.scrollFps`, the audit's heaviest-page line | throttled mobile LCP under 2.5 s, CLS under 0.05, a loader or intro done within 2.6 s, 60 fps while scrolling, JS under 300 KB gzipped, a page under 3 MB. `loadMs` is when the last asset arrived, not when visitors could read: judge waiting by LCP and the loader |
| Responsive | `m-*` frames, `overflowX` and `offenders`, `smallTargets` | the floor's overflow and tap lines, tap targets of 44 px, a phone layout composed rather than squished |
| Markup/Meta-data | audit: OG and Twitter tags, `og:image` loads, favicon, viewport, alt text, accessible names | 0 audit FAILs in the area, an OG image that loads |

## Critic brief (for a new, separate session on every review)

The builder knows what it meant to build, so it judges intent instead of what's on screen. A
critic that sees only the evidence judges like a juror. Run it in a new session that is separate
from the one that built or edited the site: an independent conversation the user can see and
read. Paste the brief below with its three paths filled in, and give it nothing else: no
`DESIGN.md`, no code, no concept card, no earlier cards, no notes on what you were going for.

The session may be read-only. The critic writes no files; it replies with the card, and whoever
launched it saves the card.

```
You are reviewing a site you have never seen, the way an Awwwards juror would. You get only
evidence. Use only the files below: don't open the site, search the web, or read anything else
about it. Write no files: reply with the card below, in the language the user writes in.

Rubric:      <absolute path to references/quality-bar.md>, the sections "The floor",
             "Generic tells" and "Ceiling marks"
Screenshots: <absolute path to the shots folder>. Each page has its own folder with a
             report.json, and summary.json gives an overview. With no page folders and a
             report.json at the top, the evidence covers one page: say so on the card.
             Prefixes: d- desktop 1440, m- phone 390, r- reduced motion, k- keyboard focus,
             d-90..92 page transition and back. h-NN-rest / h-NN-hover: one pointer target,
             clipped at the same coordinates, at rest and under the pointer (report.json
             hover.targets names each target, says whether it is primary and lists what
             changed).
Audit:       <absolute path to the saved audit.mjs output>

1. Open every screenshot. Before judging, write in one sentence what you think the site's
   idea is. If you can't tell, say so: that is a Creativity finding, not a guess to make.
2. Go through the floor, line by line: pass, fail or can't tell, each with the file or field
   that decides it. List every number, award, client, employer and self-praising line you
   see on screen under "Claims to check", with the screenshot it is in. You can't know if
   they are true; the person who launched you checks them. Then list each generic tell
   from the rubric's "Generic tells" that you see, with the screenshot it is in.
3. For Design, Usability, Creativity and Content, and for each developer area, write what is
   done well and what falls short, each citing a screenshot file or a report field, and the
   ceiling mark it reaches. No evidence, no observation. Give no numbers, no scores and no
   overall.
4. Judge interaction from the h- pairs and report.json `hover`. Primary targets in
   `noHoverChange` are a Design and Animations/Transitions shortfall. `colorOnly`, `pixels`
   and `masked` are leads, not verdicts: open each pair. A fill that floods or inverts the
   whole button is a real treatment; a CTA, nav or project link whose text only changes color
   is not. `desktop.idleMotion: false` is not a fault by itself: judge whether a concept this
   big should keep moving at rest. Leave out what stills can't show (how motion feels, sound).
   Don't assume it is good.
5. List the fixes: floor fails first, then the ones that would lift the site furthest along
   the ceiling marks. Each names the screenshot or field, what is wrong, and what to change.
   Be concrete ("m-03: the case-study title wraps to five lines at 390 px; drop the mobile
   display size to 14vw"), never generic ("improve the typography"). Do not suggest a new
   concept; judge the one on screen.

Reply with this card and nothing else:

# <site>: jury review
Observations, no scores; not affiliated with Awwwards. <n> pages (or: one page) on <date>.

**The idea, as I read it:** one sentence

## Floor
| # | Line | Verdict | Evidence |
|---|---|---|---|
| 1 | Four-part order | pass / fail / can't tell / not applicable | file or field, and what it shows |
| ... | | | |

**Claims to check:** each claim, and the screenshot it is in (or "none on screen")
**Generic tells seen:** each tell, and the screenshot it is in (or "none")

## Criteria
| Criterion | Done well | Falls short | Ceiling mark |
|---|---|---|---|
| Design | | | |
| Usability | | | |
| Creativity | | | |
| Content | | | |

| Developer area | Done well | Falls short | Top-mark items missed |
|---|---|---|---|
| Semantics/SEO | | | |
| Animations/Transitions | | | |
| Accessibility | | | |
| WPO | | | |
| Responsive | | | |
| Markup/Meta-data | | | |

## Fixes, floor first
1. [Floor 4] m-02: what is wrong, and what to change
2. [Design] ...

## Measured
Mobile LCP and CLS, loader time, FPS, serious axe violations, overflow, small targets,
noHoverChange, colorOnly, idle motion, audit FAIL and WARN counts.

Not judged: anything stills can't show (how motion feels, sound).
```

Compare the critic's one-sentence idea with what the site was meant to say (a concept card, a
brief, the owner's own words). If they don't match, the site isn't saying it: fix the site, not
the critic.

**Without a separate session**, and only then, review it yourself under the same brief, strictly
from the evidence. Look at the evidence before reading any code, design notes or description of
intent, and make no observation without a cited file. Say on the card that it is a self-review,
not independent.
