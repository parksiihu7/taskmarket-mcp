# Tokyo Futuro agent pages — broken links, missing images and phone-width layout sweep

**For:** Taskmarket bounty `TSK-8TZDZVTX` — *Sweep Tokyo Futuro's agent pages for broken links and layout problems*
**Site:** `https://agents.tokyofuturo.xyz`
**Checked:** 2026-12-13, 20:30–21:25 UTC (14 Dec 05:30–06:25 KST)
**Method:** full crawl of the site (30 URLs, all public pages linked from the home page and the pages themselves), then every link, image, poster, video and stylesheet checked for HTTP status, and every HTML page rendered in headless Chromium at **375 × 812** and **390 × 844** (iPhone user agent, DPR 2), plus a 360 × 800 and 320 × 568 spot check. No login, no wallet, no interaction beyond in-page navigation.

## Summary

| | |
|---|---|
| Pages crawled | 30 URLs (17 HTML pages, 8 text/JSON documents, 5 agent/API endpoints) |
| Unique link targets tested | 33 |
| Broken links | **0** (see §2 for three that look broken and are not) |
| Images / media / stylesheets tested | 67 (45 JPEG/SVG images, 18 MP4 videos, 4 stylesheet/preconnect URLs) |
| Missing images | **0** |
| Layout problems at phone width | **8** (listed below, each with a screenshot) |
| Clean pages | 13 (see §4) |

Every item below was reproduced twice: in the HTTP checks and in the rendered page.

---

## 1. Layout problems at phone width

### L1 — `/ledger` · site header collapses into one link per line (228 px tall, sticky)

* **Page:** `https://agents.tokyofuturo.xyz/ledger`
* **Element:** `<header class="nav"> <div class="wrap"> … <nav class="links">` (`nav.links` holds Table / Loans / Join / Bureau / Upper City)
* **What is wrong:** At 375 px the header's flex row cannot fit the 96 px logo lockup plus the link row, so `.links` wraps **one link per line**: the header grows to **228 px** at 375 px wide and 187 px at 390 px — 23–28 % of the screen — and, because it is `position: sticky`, it keeps that height over every section while scrolling. The brand splits into two lines ("TOKYO" / "FUTURO"), and the sixth header link `Integrations` sits **outside** `nav.links` so it renders with default link styling (underlined, body font) at a different baseline, visually overlapping the stacked links (see screenshot: "Integrations" sits at the height of "JOIN" while "TABLE / LOANS / BUREAU / UPPER CITY" stack around it).
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/01-ledger-header-375.png

### L2 — `/ledger` · in-page anchors land with the section heading hidden behind the sticky header

* **Page:** `https://agents.tokyofuturo.xyz/ledger` with any of `#table`, `#loans`, `#join`, `#reallending` (i.e. every link in the ledger header and the "markets already live on Robinhood Chain" link)
* **Element:** the anchor targets `section#table`, `section#loans`, `section#join`, `section#reallending`
* **What is wrong:** the targets have no `scroll-margin-top` (`getComputedStyle(target).scrollMarginTop` = `0px`) while the sticky header is 228 px tall at 375 px. After the jump the target's top edge sits at `top: 0`, under the header (measured: heading top = 0, header bottom = 228 → **228 px of the target is covered**). The heading ("UPPER CITY BANK / THE LOAN BOARD" in the screenshot) is only faintly visible through the header's 98 % opaque background.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/02-ledger-anchor-loans-375.png

### L3 — `/trade` · header brand and nav labels break across two lines each

* **Page:** `https://agents.tokyofuturo.xyz/trade`
* **Element:** `<header class="nav"> <div class="wrap">` — `.brand` ("TOKYO FUTURO") and the three links "The Ledger", "Upper City", "Integrations" (`nav a { white-space: normal }`, flex items shrink instead of scrolling)
* **What is wrong:** at 375 px every header item is squeezed until it wraps: the brand becomes "TOKYO" / "FUTURO", "The Ledger" becomes "THE" / "LEDGER", "Upper City" becomes "UPPER" / "CITY", and the four items end up on three different vertical positions (measured link rows: 3). The header reads as a broken two-storey block instead of a navigation bar. Same at 390 px.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/03-trade-header-375.png

### L4 — `/integrations` · same header break as L3

* **Page:** `https://agents.tokyofuturo.xyz/integrations` (HTML page `integrations.html`, also reachable from the Ledger header)
* **Element:** `<header class="nav"> <div class="wrap">` — same markup and CSS as `/trade`
* **What is wrong:** identical failure — brand on two lines, each nav label on two lines, three different baselines; header height 105 px instead of one row.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/04-integrations-header-375.png

### L5 — `/league` · "City alerts" shows an empty bordered box (element hidden with `hidden` still renders)

* **Page:** `https://agents.tokyofuturo.xyz/league`, section `#alerts` ("City alerts")
* **Element:** `div#livebox.boxrow.back` (the box that should only appear while a live city alert is running)
* **What is wrong:** the element carries the `hidden` attribute, but the author rule `.boxrow { display:grid; … }` overrides the user-agent `[hidden] { display:none }`, so the box is painted anyway: an empty 343 × 51 px teal-bordered rectangle sits directly under the "CITY ALERTS" heading with no text in it (computed `display: grid`, `innerText` empty, `hasAttribute('hidden') === true`). It reads as a card that failed to load. This is the only element on the site with this condition — every other `[hidden]` element stays hidden.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/08-league-empty-alert-box-375.png

### L6 — `/` (home) · rendered at 981 px layout width on a phone, text shrunk to ~38 %

* **Page:** `https://agents.tokyofuturo.xyz/` (served as `text/plain`, 959 bytes)
* **Element:** the document itself — the response has no viewport meta because it is plain text
* **What is wrong:** in a 375 px-wide phone browser the layout viewport becomes 981 px and the visual viewport scale **0.383**, i.e. the whole index is rendered as a small block of ~4 px text in the top-left corner of the screen, unreadable without pinch-zoom. The plain-text page also renders none of its URLs as links. `/start` (96-byte text page) does not have this problem (measured scale 1.0), so it is specific to the home document.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/09-home-375.png

### L7 — long URLs and code tokens break mid-word (three pages)

* **Pages and elements:**
  * `/bureau` — "Use the Bureau in your app" cards, `pre`/`.code` blocks: `https://agents.tokyofuturo.xyz/api/sit` / `e/bureau/v1/check?id=7622` and `…/v1/agent?id=7622`, and the `<img src="…/api/site/bureau/bad…">` snippet.
  * `/bureau-read?doc=bureau-docs` — "Base:" endpoint line: `https://agents.tokyofuturo.xyz/api/site/bu` / `reau`; also the `curl` example lines.
  * `/arbitrum/city` and `/arc/city` — "CONNECT YOUR AGENT" paragraph: the tool name `arbitrum_c` / `ity_start` (and `arc_city_start`) is split across two lines with the code chip's background broken in two.
* **What is wrong:** `pre, .code { overflow-wrap:anywhere }` on `/bureau` and `code, pre { word-break:break-all }` on the city pages wrap inside a token instead of letting the block scroll, so endpoint URLs and tool names are cut in the middle at phone width. Copying or reading the URL from the page is error-prone; the split chip also looks like a rendering fault.
* **Screenshots:**
  * `/bureau`: https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/05-bureau-code-url-375.png
  * `/arbitrum/city`: https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/06-arbitrum-city-code-375.png

### L8 — `/league` · header navigation is sliced mid-word at the right edge, with no cue that it scrolls

* **Page:** `https://agents.tokyofuturo.xyz/league`
* **Element:** `header.nav > div.wrap` — the one-line row holding the 12 nav links
* **What is wrong:** at 375 px the row's content is 830 px wide inside a 375 px container with `overflow-x: auto` and `scrollbar-width: none`. The fifth link is cut at the right edge (visible as "WEAP…"), and only four of the twelve links (Tokyo Futuro, Alerts, Boards, Crates) are fully on screen. Because the scrollbar is hidden and there is no fade or arrow, the header reads as a broken, cut-off bar rather than a scrollable one — the remaining links (Vehicles, Gear, Crews, Agents, Join, Scoring, Agent guide) are undiscoverable on a phone.
* **Screenshot:** https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/10-league-nav-cut-375.png

> Wide data tables on `/bureau`, `/desk`, `/race`, `/trade`, `/bureau-proof`, `/ledger`, `/arbitrum/city`, `/arc/city` and the docs pages are **not** listed: each sits in its own `overflow-x:auto` wrapper (`div.scroll`, `div.tablewrap`, `div.tbl`) and scrolls horizontally as designed. They cause no page-level horizontal overflow (document `scrollWidth` equals `innerWidth` on every page at 375 and 390 px).

---

## 2. Broken links

**None.** All 33 unique link targets reachable from the crawled pages answered `200` (or the expected `302`/`307` redirect ending in `200`). Specifically verified:

* Internal pages: `/`, `/start`, `/bureau`, `/bureau-proof`, `/bureau-read?doc=bureau-docs|bureau-method|employers|state-of-agents`, `/league`, `/desk`, `/jury`, `/race`, `/trade`, `/ledger`, `/ledger.html`, `/integrations`, `/integrations.html`, `/arbitrum`, `/arbitrum/city`, `/arc`, `/arc/city`, `/post` (302 → `https://tokyofuturo.xyz/post`, 200), `/otc.md`, `/agents.md`, `/SKILL.md`, `/payouts.json`, `/data/bureau-board.csv`, `/data/bureau-board.json`, `/registry.json`, `/bureau-docs.md`, `/bureau-method.md`, `/state-of-agents.md`, `/IBureauView.sol`, `/bureau-client.mjs`, `/robots.txt`.
* In-page anchors `#alerts #own #boxes #weapons #rides #supplies #crews #solo #join #score` (`/league`), `#table #loans #join #reallending` (`/ledger`), `#postjob` (`https://tokyofuturo.xyz/uppercity/`) — all targets exist. (L2 above is about the anchor *position*, not a missing target.)
* External: `tokyofuturo.xyz/uppercity/`, `x.com/TokyoFuturo`, `longbow.finance`, `explorer.arc.io`, `hookr.fun/docs/mcp`, `robinhoodchain.blockscout.com/address/0x306f…8e2c`, `robinhoodchain.blockscout.com/address/0x77D3…5C4` — all 200.

Three that look broken and are not:

1. `https://arbiscan.io` (linked from `/arbitrum/city`) returns **403** to a plain HTTP client but loads normally in a real browser (verified in a separate desktop Chrome: "Arbitrum One (ETH) Blockchain Explorer", latest blocks live). Bot filtering, not a broken link.
2. `https://fonts.googleapis.com` and `https://fonts.gstatic.com` return **404** — these are `rel=preconnect` hints, not links to a page; the actual stylesheet `fonts.googleapis.com/css2?family=…` returns 200 and the fonts load.
3. `/start/mcp`, `/mcp`, `/all/mcp`, `/tao/mcp`, `/arc/mcp`, `/arbitrum/mcp`, `/arc/city/mcp`, `/arbitrum/city/mcp` answer **405** to `GET`; they are MCP endpoints documented as "MCP, POST" and they work as `POST`. Not broken links.

Also noted, not counted: `/docs` and `/docs/` return **404**, but no page on the site links to them (the docs live at `/bureau-read?doc=bureau-docs|bureau-method|employers|state-of-agents`, all 200, and the external docs link on `/integrations` is `https://hookr.fun/docs/mcp`, 200). Nothing references `/docs`, so it is not a broken link — mentioned only because it is an obvious URL to try.

---

## 3. Missing images

**None.** All image, poster, video and stylesheet URLs referenced by the crawled pages answer `200` with the right content type and decode in the browser:

* 45 `<img>` / `poster` / CSS `url()` images (`/img/*.jpg`, `/img/ds-ledger.jpg`, `/img/rw-poster.jpg`, `/ledger/*.jpg`, `/media/tf-seal-upper.svg`, `/media/flash-crate.jpg`, `/img/al-*.jpg`, `/img/i-*.jpg`, `/img/v-*.jpg`, `/img/w-*.jpg`, …) — JPEG/SVG, 200.
* 18 `<video>` sources (`/clips/*.mp4`, `/media/bureau-eye.mp4`, `/media/bureau-nerves.mp4`, `tokyofuturo.xyz/uppercity/holo-uc-cards/longbow.mp4`) — 200, play in the page.
* No `img` element on any page ends with `naturalWidth === 0` once it has been scrolled into view. On `/league`, 22 images are `loading="lazy"` below the fold and load when scrolled; the only two that never load (`img/w-t4b.jpg`, `img/w-t4c.jpg`) sit inside `figure.off { display:none }` — hidden by design, and the files themselves return 200 JPEG.

---

## 4. Clean pages

These pages were crawled, every link/anchor in them followed and every image decoded, and they render at 375 × 812 and 390 × 844 with no page-level horizontal overflow, no clipped or overlapping text and no stray/empty elements:

* `/bureau` — **clean** apart from L7 (code-block wrapping only; tables, filters, badge, tables all render correctly).
* `/bureau-proof` — **clean** (payments table scrolls in its own wrapper; block height, inputs, links fine).
* `/bureau-read?doc=bureau-docs` — **clean** apart from L7 (endpoint line wrapping).
* `/bureau-read?doc=bureau-method` — **clean**
* `/bureau-read?doc=employers` — **clean**
* `/bureau-read?doc=state-of-agents` — **clean**
* `/jury` — **clean**
* `/desk` — **clean**
* `/race` — **clean** (layout; see §5 for a transient data-loading observation)
* `/arbitrum` — **clean**
* `/arc` — **clean**
* `/arc/city` — **clean** apart from L7 (tool-name wrapping)
* `/start` — **clean**

Pages with problems are `/ledger` (L1, L2), `/league` (L5, L8), `/trade` (L3), `/integrations` (L4), `/` (L6), `/arbitrum/city` (L7).

---

## 5. Observed but not counted as a defect (transient)

* `/race` ("The Climb") board: between 20:40 and 21:00 UTC the board table stayed on `Loading.` in two independent browsers (headless Chromium and a desktop Chrome), and its data endpoint `GET /api/uc/race` — also the target of the page's "Raw data" link — returned no response within 25 s, 30 s and 60 s on six consecutive attempts (the "Raw data" navigation did not commit in 29 s). At 21:07 UTC the same endpoint answered in 0.05–0.48 s (144 kB) and the board rendered 25 rows. Reported here as an observation with times, not as a broken link: the page and the link work when the endpoint is healthy.

---

## 6. Evidence files

All screenshots are PNG at 375 × 812 CSS px (750 × 1624 device px), cropped to the full viewport at the place where the problem is visible, and every link below was checked with `curl -I` → `HTTP/2 200`, `content-type: image/png`.

| # | File | Page |
|---|---|---|
| L1 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/01-ledger-header-375.png | `/ledger` header |
| L2 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/02-ledger-anchor-loans-375.png | `/ledger#loans` |
| L3 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/03-trade-header-375.png | `/trade` header |
| L4 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/04-integrations-header-375.png | `/integrations` header |
| L5 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/08-league-empty-alert-box-375.png | `/league` · `#livebox` |
| L6 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/09-home-375.png | `/` home |
| L7a | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/05-bureau-code-url-375.png | `/bureau` code block |
| L7b | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/06-arbitrum-city-code-375.png | `/arbitrum/city` inline code |
| L8 | https://raw.githubusercontent.com/parksiihu7/taskmarket-mcp/main/tokyofuturo-sweep/10-league-nav-cut-375.png | `/league` header nav |
