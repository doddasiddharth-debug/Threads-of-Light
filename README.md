# Strands of Life

Website for **Strands of Life**, a youth-led nonprofit that raises awareness of a
different medical issue every month through the stories of the people living it.

Plain static HTML, CSS, and JavaScript. No build step, no dependencies, and it
deploys to GitHub Pages as-is.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home: mission, the current month's spotlight, "Recently at Strands of Life" |
| `about.html` | Who we are, our values, and how stories are handled |
| `team.html` | The team: co-founders, leadership, editorial |
| `timeline.html` | Everything the club has done, oldest first; the newest entry is flagged Latest |
| `stories.html` | Story archive with category filters |
| `blog.html` | Blog: posts grouped by awareness month (newest month first). Within a month, cards are ordered so they read best (an overview before the posts that build on it), not simply newest first. No "Part 1/Part 2" labels |
| `blog-hiv-aids-basics.html` | Blog post: HIV and AIDS, the basics (Lucy Yao, December 2026). Copy it for new posts; numbered sources go in the `article-sources` list at the end |
| `blog-hiv-to-aids-progression.html` | Blog post: From HIV to AIDS, how the infection progresses (Siddharth Dodda, December 2026), with a progression chart and a test window-period table |
| `blog-how-hiv-spreads.html` | Blog post: What causes HIV, and how it spreads (Tvisha Rajesh, December 2026): the six fluids, the three main routes, CDC per-exposure risk table, kissing and oral sex, and what can't spread HIV. Reads second in the December series, between the basics and the progression post |
| `blog-hiv-treatment-prevention.html` | Blog post: HIV treatment and prevention (Franchesca Radway-Kumley, December 2026): how each class of HIV medicine works, PrEP vs. PEP, and U=U. Built from `build_posts.py` like the October and November posts |
| `blog-diabetes-basics.html`, `blog-type-1-vs-type-2-diabetes.html`, `blog-prediabetes-prevention.html`, `blog-living-with-diabetes.html` | Diabetes Awareness Month series (November 2026), in reading order: the basics; type 1 vs. type 2; prediabetes and prevention; living with diabetes and emergencies |
| `blog-breast-cancer-basics.html`, `blog-breast-cancer-early-detection.html`, `blog-breast-cancer-risk-factors.html`, `blog-breast-cancer-treatment-support.html` | Breast Cancer Awareness Month series (October 2026), in reading order: the basics; finding it early; risk factors; treatment and how to support someone. Each post opens with a photo from that month's club events |
| `calendar.html` | The twelve-month awareness calendar |
| `share-your-story.html` | Submission process, form, and FAQ |
| `get-involved.html` | Volunteer roles, chapters, other ways to help |
| `contact.html` | Contact details and message form |

Shared styles live in `assets/css/style.css` and shared behavior in
`assets/js/main.js`.

## Brand and design system

| File | Use |
| --- | --- |
| `assets/images/logo.png` | Transparent PNG, cropped to the mark. Used in the header, footer, favicon, and as the faint watermark behind the dark bands |
| `assets/images/logo-white-bg.png` | Same mark on solid white, for slides and print |

The visual language takes its cues from cancerkidsfirst.org: bold colour
blocking, big airy type, pill buttons, and one serif italic used as a
counterpoint. The colours are the organisation's own.

**Colour.** `--brand` (#3434AA), `--brand-deep` (#262682) and `--brand-darkest`
(#171756) are sampled from the mark — the butterfly is #3030A8, the ring runs
to violet, and `--violet` (#4A2C86) carries that into the sweeps behind the
action cards. They carry the nav, the page headers, the full-bleed bands and
the footer. `--gold` (#FFD34D) is for the big numbers, one word in a heading,
the "this month" flag and the outline on the action cards — loud and rare.
`--bg` is a warm off-white with a faint SVG grain. All of it lives in the
`:root` block at the top of `style.css`; retoning the site is an edit to the
three `--brand` lines.

The four month tones (`--rose`, `--sage`, `--sky`, `--plum`) sit deliberately
outside the brand palette: a story tag, a calendar card and an action card
need to be tellable apart at a glance. Each has a `-tint` for grounds and an
`-ink` that clears 4.5:1 on it.

Amber (`--warn`) is reserved for `.notice` — placeholder warnings and the
crisis line — so a warning never reads as brand decoration. It is darker and
oranger than the gold and always sits behind an icon in a bordered box.

**Type.** One geometric sans, **Outfit**, from the 62px hero down to the 11px
labels, plus **Libre Baskerville italic** for the pull quote and the story
quote card and nothing else. Big headings are set *light* — `h1` is weight 400
with tight tracking, `h2` is 500 — and weight comes back as size drops, so
card titles are 800 at 19–20px. Body is 17px. Don't put the serif on a second
element in the same viewport; it only works as the exception.

**Eyebrows** are 11px, 700, uppercase, 0.14em tracking, used as a *label* on a
block ("OUR MISSION", "CHAPTERS"), not as a rule-and-caps decoration above
every heading.

**Buttons** are all pills, 16px, 1px border on every variant so filled and
outlined sit at the same height, no shadow, no hover lift. On a dark ground
the outline goes white and the solid goes white-on-indigo (`.btn-light`,
`.btn-on-image`).

**Sections** are tall (`clamp(80px, 10vw, 140px)`) and alternate paper / indigo.
Every inner page opens on a `.page-hero` in `--brand`, so the nav runs straight
into it. There are no rules or borders between bands; the colour does the
separating.

**The logo is never recoloured** in the chrome. Its outer edge is its own
violet ring, so the cropped PNG is itself the nav disc: `.brand-mark` gives it
a white ground and a 2px inset. The only place it is filtered to white is as a
faint watermark (`.hero-mark`, `.tile-mark`) behind the indigo bands, where it
stands in for the photography the site doesn't have yet.

**Homepage blocks**, top to bottom: the hero band with the spotlight card and
the mark as watermark; the twelve-month strip (`.month-marquee`, rendered from
`AWARENESS_MONTHS`); the three "what we do" cards; the pull quote; the stat
mosaic (`.stat-mosaic`, three tiles); the four steps; the featured stories
(placeholders, with their notice); and the three tilted action cards
(`.action-section`).

**Photographs.** Club photos live in `assets/images/timeline/<event>/` and are
reused around the site: behind the homepage number tiles and action cards
(decorative, `alt=""`, tinted by the overlay), as the homepage photo break,
as `.split-photo` on About and Get Involved, and on the timeline. Team
headshots are in `assets/images/team/`, 480px wide.

**Cache-busting.** GitHub Pages serves CSS and JS with a ten-minute cache, so
`style.css` and `main.js` are linked with `?v=N` on every page. Bump N on every
change to either file, or visitors keep the old one.

## Running it locally

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173>. Any static file server works.

## Still to fill in

The sample stories, sample team and setup notices have been taken off the
site. What is left:

1. **Email addresses.** `hello@strandsoflife.org` and `stories@strandsoflife.org`
   appear across the site. Replace them with real inboxes.
2. **Forms.** The forms on `share-your-story.html` and `contact.html` post to
   `https://formspree.io/f/your-form-id`, which does not exist, so submissions
   are lost. Create a free endpoint (Formspree, Getform, or a Google Form) and
   paste the URL into each `action`.
3. **Instagram.** The links were removed because they went to instagram.com
   itself. Add the real handle to the footer (every page) and `contact.html`.
4. **Stories.** `stories.html` says the first stories are on their way. Add
   story cards (`.story-card` in a `.story-grid`, with a `data-tag` matching a
   filter button) once a storyteller approves one.
5. **Team headshots.** Only Siddharth has one. Add an `<img>` inside the
   member's `.avatar` in `team.html` and the initials give way to it.
6. **Awareness months.** Verify each month against a current source before
   campaigning on it.

## Adding to the timeline

`timeline.html` uses the ABLE Initiatives layout: cards alternate either side
of a spine that fills as you scroll. Copy an `<li class="timeline-entry">`,
keep entries in date order (oldest first), and set the `.entry-ghost` month and
day. The first entry of a new month gets `has-month` and an `.entry-month`
chip. The last entry is flagged "Latest" automatically. Then add it as the
first card in the homepage's "Recently at Strands of Life" strip and drop the
last card, so the strip always shows the newest three.

Photos for an entry go in `assets/images/timeline/<event>/`, 1280px on the long
side: the lead photo in `.entry-photo`, any others as `.entry-thumbs` links.

## Editing the awareness calendar

The twelve months are defined once, in the `AWARENESS_MONTHS` array at the top
of `assets/js/main.js`. Editing an entry there updates both the calendar page
and the homepage spotlight, and the card for the current month is highlighted
automatically.

## Deploying to GitHub Pages

1. Push to `main`.
2. In the repository, go to **Settings → Pages**.
3. Under **Source**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. The site publishes at `https://doddasiddharth-debug.github.io/Threads-of-Light/`.

## A note on medical content

Stories are personal experience, not medical advice, and the site says so in the
footer. Publish nothing without the storyteller's written approval, and take
anything down on request.

## Visitor analytics

Anonymous visitor counts come from [GoatCounter](https://www.goatcounter.com)
(`assets/js/analytics.js`): no cookies, no personal data, nothing that
identifies a visitor, so no cookie banner is needed. One GoatCounter site
(code `siddo`, dashboard at https://siddo.goatcounter.com)
covers every ABLE site: ableinitiatives.com, prep. and business.ableinitiatives.com,
and Strands of Life. Each path is prefixed with its host to keep them apart.
The same `analytics.js` is copied into each repo; keep the copies in step.

Besides page views it records, as events: clicks on email links
(`email/…`) and on links to other sites (`outbound/…`), and in the course apps
`window.ableTrack(...)` calls (quizzes passed or failed, calculators used,
courses completed, certificates made, downloaded or printed; SAT sessions
finished). Visits from localhost are not counted.

## Writing style for blog posts

Posts should read like a careful student wrote them, not a brochure or a chatbot:

- Open with the subject itself (a fact, a question readers ask, or something the club did), never "This post is about..." or a recap of the series.
- Headings are the questions readers actually ask ("Is a lump always cancer?"), not "The big picture" or "The takeaway".
- End sections on the last useful fact. No neat one-line morals, no "The good news is...", "Here's how...", "It's important to...".
- Vary sentence length, use contractions, and bold only a few key terms.
- Link to other posts once or twice where it helps; the "Next in this series" link at the bottom does the rest.
- Use real club details and photos. Never invent quotes or anecdotes. Every number gets a numbered source.
