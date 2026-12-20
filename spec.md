# spec.md — pulkitsidhu.com

Version: v0.6 prototype → v1.0 launch
Owner: Pulkit Sidhu
Status: prototype approved, moving into GitHub and VS Code

---

## 1. Goal

A personal site that positions Pulkit Sidhu as an **executive engineering leader who is still hands-on**. It should make a recruiter or CTO think "senior leader", and make an engineer think "this person builds".

Success looks like:
- A recruiter understands role, scale and how to connect within 10 seconds.
- A hiring executive finds evidence of judgment (Decisions) and leadership style (Working with me).
- An engineer can `curl` the site and get real data back.
- Every new post appears on the site, on LinkedIn and in subscribers' inboxes from a single write.

## 2. Approved facts

These are the only facts the site may state. Adding a new fact requires Pulkit's approval.

| Fact | Value |
|---|---|
| Name | Pulkit Sidhu (never the nickname; see D4) |
| Current role | Sr. Director, Software Engineering, Capital One, Digital Payments Tech |
| Current focus | Modernizing Payments Tokenization; AI-led delivery and shaping what an AI-native engineering organization looks like |
| Previous Capital One role | Finance Tech: Finance platform modernization, Discover-to-Capital One application conversion, Brex integration, AI-led delivery with $10M+ efficiency gains |
| Payments scope | Authorization, tokenization, digital wallets, partner integrations |
| Systems | High-throughput, sub-millisecond-latency, distributed global systems (approved by Pulkit 2026-12-13) |
| Scale | Systems processing 3B+ transactions a day; built organizations of 400+ engineers, with 7 senior-director direct reports |
| Experience | 20+ years |
| Stripe | Led modernization of the payments API through 2022; led the launch of Link |
| Broadridge | Shipped the global proxy notification platform, now 300M+ active users |
| New York Life | Financial services and insurance engineering; mainframe to cloud-native, event-driven architecture |
| Early career (tech startup to Fortune 50) | As a hands-on engineer, built SaaS platforms across education, healthcare and government. Led Microsoft's $32M K-12 CRM program from zero to 8M users in 18 months, founded a medical analytics startup that hit 500K users in six months, and architected MetLife's open API platform: 2,000+ APIs, 13M+ users. Approved by Pulkit 2026-12-13 |
| Startup | Co-founded a stealth GenAI startup: enterprise data to AI via semantic search; deployed at Google, Coupang, Outer Labs |
| Education | MS Computer Science, Hofstra University |
| Location | New York |
| Outside work | Street photography, dilruba, Sikh Kirtan and Katha YouTube channel; side projects SikhTunes, GurSikh, Nihang Singh Armory, VIRSA |

## 3. Design system

### Concept
The site is an **API reference** (Stripe-docs style). Each section is an endpoint with prose on the left and a request/response code panel on the right.

### Color tokens
| Token | Hex | Use |
|---|---|---|
| `--paper` | `#F5F7FA` | Page background |
| `--panel` | `#EDF0F3` | Hover and selected fills |
| `--ink` | `#13203A` | Text, primary buttons |
| `--slate` | `#5A6478` | Secondary text |
| `--rule` | `#D5DCE6` | Borders |
| `--kesri` | `#D9952B` | Accent: focus rings, link underlines, prompt |
| `--kesri-ink` | `#9A6413` | Accent text on light backgrounds |
| `--code-bg` | `#13203A` | Code panels, terminal |
| `--get` | `#1F7A5A` | GET verb |
| LinkedIn | `#0A66C2` | LinkedIn button only |

**Dark mode (D29).** Same tokens, different values, set on `<html data-theme="dark">`: `--paper #0B1120`, `--panel #1A2438`, `--ink #E6ECF5`, `--slate #9AA5BA`, `--rule #283550`, `--kesri #E3A33F`, `--kesri-ink #F2C27B`, `--get #4CC38A`, `--post #E7B566`. White surfaces (cards, buttons, dialogs, inputs) use `--card` (`#fff` light, `#121A2B` dark). Code panels, the terminal and the LinkedIn button keep their colours in both modes. Every text pair meets WCAG AA.
- **Which mode shows:** picked at random once per visit (a coin flip kept in `sessionStorage`, so home, posts and 404 match), for freshness. The system setting is ignored. If the visitor has clicked the switch, their choice (`localStorage.theme`) wins on every later visit. Chosen in a tiny script in `<head>` so the page never flashes the wrong colours. Without JavaScript the page is light and the switch and label are hidden.
- **Where to switch:** a square sun/moon button floating at bottom left, right beside Ask Pulkit (D13) on the home page and alone on posts and the 404; also a ⌘K command.
- **Label:** the footer says which mode was picked and why, in API style: `theme: "dark" // picked at random for this visit`, or `// your choice` after a click.

### Typography
- **Schibsted Grotesk** for all prose and headings. Hero name: weight 900, tight letter-spacing.
- Both fonts are served from `/fonts/` on this site, not from Google, so text shows sooner (open license files are alongside).
- **JetBrains Mono** only for things that really are code: routes, JSON, tokens, the terminal, the counter.

### Shape
- Buttons and the floating button: small radius (6–7px), **not pill-shaped**.
- Code panels: 10px radius.

### Motion
Only two animated moments: the hero name scramble and the counter. Both respect `prefers-reduced-motion` (the scramble is skipped; the counter updates once a second).

## 4. Page structure

### 4.1 Top bar (sticky)
- Left: "Pulkit Sidhu" + `api v1` tag.
- Right: **transaction counter**, **Search ⌘K** button, **Ask Pulkit** button. (The light/dark switch floats beside Ask Pulkit at bottom left, not here: D29.)
- No LinkedIn button here.
- Mobile (≤820px): hide the `api v1` tag and the Ask Pulkit button (the floating button covers it). The counter shows `N txns`, then `N.NM txns` past a million.

### 4.2 Transaction counter
- Text: `● 105,437 transactions since you arrived [est.]`
- Rate: 3,000,000,000 ÷ 86,400 ≈ **34,722 per second**, starting from 0 on page load.
- Hover note: "Estimated from 3B+ transactions a day across payment systems I've led. Not live data."
- Tabular numbers so the width doesn't jitter. The green dot pulses (static with reduced motion).
- CSS class is `txc`. **Don't rename it to `tx`**: that collides with the README text column (bug fixed in v0.6).

### 4.3 Sidebar (desktop only)
Reference: Profile, Experience, Decisions, Writing, Working with me, Outside work, Contact (POST).
Highlights the section in view.

### 4.4 Profile (hero), `GET /v1/profile`
- Token line: `tok_` + 24 random hex characters.
- Name scrambles from random hex into "Pulkit Sidhu" over about 1.1s. The text below it must not move while it does.
- Lede: "I lead engineering for digital payments: authorization, tokenization and wallets, on systems that move billions of transactions a day."
- Supporting line (Pulkit's words): "Engineering leader, modernizing Payments Tokenization on high throughput and sub-millisecond latency on distributed global systems. Over 20+ years at Stripe, Broadridge and New York Life, I've moved mainframes to cloud-native and built 400+ engineer organizations. Now: AI-led delivery and building the AI-native engineering org."
- **Terminal block** (above the buttons; a `Terminal` header with its own **Copy** button, and clicking anywhere on the block also copies):
  ```
  # every endpoint on this page is live. try one.
  ~ $ curl pulkitsidhu.com/v1/profile.json▍
  { "status": 200, "hint": "click to copy" }
  ```
  On copy: `{ "status": 200, "copied": true }`. If the clipboard is blocked: `{ "status": 403, "error": "clipboard blocked, select and copy instead" }`.
  Live terminal (D24): after the name detokenizes, the command types in, a short "···" pause, then the response types back. The Experience, Decisions and Writing code panels do the same the first time they scroll into view: the `curl` request types in, then the response streams in line by line. Reduced motion or no JavaScript: everything shows at once.
- Buttons: **Connect on LinkedIn** (blue), **Subscribe to the newsletter** (scrolls to the signup and focuses it). No résumé button (D23).
- Right: headshot in a response panel (navy, 10px radius). Header: `GET /v1/profile/photo.jpg` and a green `200 OK` badge. Footer: `content-type: image/jpeg` · `subject: "Pulkit Sidhu"` · `location: "New York"`. The image is served for real at `/v1/profile/photo.jpg` (760 × 817). Alt text: "Pulkit Sidhu".

### 4.5 Experience, `GET /v1/experience`
Docs-style attribute list: `capital_one` (marked `current`), `stealth_genai_startup`, `stripe`, `broadridge`, `new_york_life`, `tech_startup_to_fortune_50`. Code panel with an abbreviated list response.

### 4.6 Decisions, `GET /v1/decisions`
Architecture decision records as expandable cards: ID, title, `accepted` status, then Context, Options (rejected ones struck through), Decision, Cost. The first one is open by default.
- ADR-001 Migrate the mainframe in slices, not in one cutover
- ADR-002 Treat AI as a delivery model, not a tool rollout
- ADR-003 Version the API instead of breaking it

Approved by Pulkit as his own on 2026-12-13, so the `draft copy` badge is removed. General patterns only.

### 4.7 Writing, `GET /v1/writing`
- List of posts: title, date, read time. Newest first. Show the latest 3 on the home page, with a link to all posts.
- Each post has its own page at `/writing/<slug>/`.
- **Newsletter box** under the list: "Get new posts by email", email field + Subscribe. Validation: empty → "Enter your email address."; malformed → "That email doesn't look right. Check it and try again."; success → "You're subscribed. I'll email you when I publish."; server error → "Something went wrong. Try again in a minute, or follow me on LinkedIn." Signups go to a Formspree form (endpoint in the form's `action`, so it also works without JavaScript; hidden `_gotcha` field traps bots). Formspree only collects addresses; sending posts by email is a separate step for later Includes "Prefer LinkedIn? Follow me there".
- See §6 for publishing.

### 4.8 Working with me, `GET /README.md`
Full-width file view: `README.md` tab, repo path `pulkitsidhu/working-with-pulkit`, line numbers, Markdown-style `#` and `##` markers. Sections: intro, How I make decisions, 1:1s, What I expect from senior leaders, Escalating to me. Approved by Pulkit as his own on 2026-12-17, so it has no `draft copy` badge.

### 4.9 Outside work, `GET /v1/outside_work`
- Intro (Pulkit's words): "I live in New York with my wife and our two sons. When I'm not at work I'm usually out with a camera, playing the dilruba instrument, or working on my next build!"
- Full-width section with no code panel. `/v1/outside_work.json` still exists.
- **Photo stream** (D25): four photos Pulkit took in different places, in a response panel headed `GET /v1/photos.json`: always one wide and three tall, so photos keep their shape. The wide one moves to a new random spot every round (on phones: above or below the tall ones). Every 7 seconds all four change, on a loop, in random order; every photo is shown once before it repeats. Each photo decodes: scattered pixel tiles resolve into the picture, rippling left to right, echoing the hero name.
  - Controls: **Pause/Play** and **Next**. Clicking a photo opens it full size; clicking again or Esc closes it. The clock stops while the photos are off screen or one is open full size.
  - Reduced motion: starts paused and swaps without the tile effect. No JavaScript: four fixed photos show.
  - Don't label the photos as "street" or "NYC".
  - Originals stay in `images/street/` on Pulkit's computer (git-ignored, about 800 MB). The site serves 1600px WebP copies (and 800px ones in `thumb/` for the strip) from `images/photos/` with camera metadata removed.
- "Things I build on weekends" cards: SikhTunes (with its logo beside the name, text underneath; Pulkit's words: "A YouTube channel I run to share Sikh devotional music with listeners worldwide." Links to https://www.youtube.com/@sikh-tunes), GurSikh (logo drawn for this site; "A mobile and web platform to connect Sikhs worldwide. Coming soon." No link until https://www.gursikh.com is live; replaced Nihang Singh Armory on 2026-12-18). VIRSA removed 2026-12-18.
- Approved by Pulkit on 2026-12-18, so it has no `draft copy` badge.
- No photos of family.

### 4.10 Contact, `POST /v1/contact`
- **Contact me** button opens a dialog with a form: name, email, message, **Send message**. Also a ⌘K command. Attribute list: LinkedIn only. No GitHub link and no public email address (D28).
- Messages go to a Formspree form of their own (endpoint in the form's `action`; hidden `_gotcha` field traps bots).
- Validation: "Enter your name."; "Enter your email address."; "That email doesn't look right. Check it and try again."; "Enter a message." Success: the form is replaced by "Message sent. Thanks, I'll get back to you." and a **Back to site** button that closes the dialog; opening it again shows an empty form. Server error: "Your message was not sent. Try again in a minute, or message me on LinkedIn." Typed text is kept after an error. Clicking outside the form does not close it, so a half-written message isn't lost; × and Esc do.
- The code panel shows an example `202 accepted` response, with the comment "just an example. use the Contact me button." It has no Copy button, because the endpoint isn't real.

### 4.11 Changelog (not on the site)
Kept in `CHANGELOG.md` in the repo: version, date and one-line description, newest first. Not shown on the site (D26).

### 4.12 Footer
`© 2027. Hand-built by Pulkit Sidhu` (fixed year, set by Pulkit) and `deploy <short commit hash> on main`, linked to the commit on GitHub. The hash is injected at build time.

### 4.13 ⌘K command menu
Opens with ⌘K / Ctrl+K or the Search button. Filter by typing, arrow keys to move, Enter to run, Esc to close.
Commands: jump to each section; Ask Pulkit a question; Contact me; Open LinkedIn profile; Subscribe to the newsletter; Copy profile API request.

### 4.14 Ask Pulkit
- Opened from the top-bar button, the **floating square button at bottom left**, and ⌘K.
- Answers come **only** from site content, and every answer links to its source sections.
- Suggested questions: migrations, AI in engineering, what he's like to work for, Stripe.
- Empty question → "Type a question first." No match → an honest "nothing on this site answers that yet" with a suggestion to email.
- **v1 (launch):** in-browser retrieval over a build-time search index (`/v1/search-index.json`).
- **v2 (later):** a serverless function sends the question plus the matching passages to the Claude API and returns a short answer with citations. GitHub Pages can't run server code, so this needs a small function host (Cloudflare Workers or Vercel). Requires an API key stored as a secret, rate limiting, and a "replies may be imperfect" note.
- **Question log (later, not started):** save what visitors ask, so Pulkit can find content gaps (unanswered questions first), fix poor matches, choose better suggested questions, find post ideas and decide whether v2 is worth building.
  - Save only: the question, time, answered or not, sections shown. No name, IP address, location or cookies. Mask emails and phone numbers. Delete after 90 days.
  - Tell visitors. Never store the log in this public repo. A logging failure must never block an answer.
  - Suggested approach: a Cloudflare Worker with a small private database, reusable for v2.

## 5. Real API and machine-readable files

| Path | Content |
|---|---|
| `/v1/profile.json` | Profile object, including links (LinkedIn, newsletter, photo) |
| `/v1/profile/photo.jpg` | Headshot shown in the hero |
| `/v1/experience.json` | List of roles |
| `/v1/decisions.json` | ADR summaries |
| `/v1/writing.json` | Published posts: id, title, date, url, linkedin_url, read_minutes |
| `/v1/outside_work.json` | Outside-work object |
| `/v1/photos.json` | Photos in the Outside work stream: id, url, size, alt text |
| `/v1/search-index.json` | Passages for Ask Pulkit |
| `/llms.txt` | Summary and links for AI agents. No visible link on the site; only a `<link>` tag in the page `<head>` points to it (D27) |
| `/rss.xml` | Feed of posts (drives the newsletter) |

All are generated at build time from `src/data` and `src/content/posts`, the same sources the page uses.

## 6. Publishing posts: write once, publish everywhere

**Rule:** the repo is the source of truth. A post is written once, as Markdown, and the pipeline sends it to the site, LinkedIn and email.

Why not read posts from LinkedIn: LinkedIn's API lets an app *publish* posts for you (self-serve "Share on LinkedIn" product, `w_member_social` permission). *Reading* your own posts back requires a restricted permission that LinkedIn gives only to approved partners, and scraping breaks LinkedIn's terms.

### Post file
`src/content/posts/2026-12-20-tokenization-migrations.md`

```markdown
---
title: What tokenization taught me about migrating systems nobody can turn off
date: 2026-12-20
summary: One or two sentences for the list and the newsletter.
status: published          # draft | published
linkedin: true             # post to LinkedIn when published
linkedin_text: |           # optional; the LinkedIn version (LinkedIn has no Markdown)
  Short LinkedIn-native version with line breaks…
linkedin_url:              # filled in automatically after posting. Never edit by hand.
---

Post body in Markdown.
```

### Flow
1. Create branch `post/tokenization-migrations` and add the Markdown file.
2. Open a PR. CI builds the site and runs tests. Optional: a preview deploy so you can read it on your phone.
3. Merge to `main`. The **deploy** workflow builds and publishes. The post is on the site, in `/v1/writing.json` and in `/rss.xml`.
4. The **linkedin** workflow runs after deploy. For each post with `status: published`, `linkedin: true` and an empty `linkedin_url`: it publishes to LinkedIn (the `linkedin_text` version, or the summary plus a link), then commits the returned post URL back into the file. Because the URL is then filled in, a post is never published twice.
5. The newsletter service (Buttondown or Kit, still to be chosen) watches `/rss.xml` and emails subscribers automatically.

### Secrets (GitHub → Settings → Secrets)
`LINKEDIN_ACCESS_TOKEN`, `LINKEDIN_PERSON_URN`. LinkedIn tokens expire after about two months. A scheduled workflow opens a GitHub issue reminder a week before expiry.

### Later
The LinkedIn content system (multi-agent post generator) can end by opening a `post/…` pull request in this repo instead of posting directly. Pulkit reviews and merges, and the same pipeline publishes everywhere.

## 7. Technical architecture

- **Now (v0.6):** a single `index.html` plus static JSON, served by GitHub Pages.
- **Launch (v1.0):** Astro static site. Same design, split into components, with data in `src/data` and posts in `src/content/posts`.
- **Hosting:** GitHub Pages from GitHub Actions, custom domain `pulkitsidhu.com`, HTTPS enforced.
- **DNS:** A records `@` → 185.199.108.153, .109.153, .110.153, .111.153; CNAME `www` → `pulkitsidhu.github.io`.
- **Quality floor:** Lighthouse 95+ on all four scores; works without JavaScript except the interactive features; keyboard-accessible; visible focus; WCAG AA contrast; responsive from 360px; custom 404 page; `sitemap.xml` and `robots.txt`.

### Rollout phases

The site ships section by section, in this order:

| Phase | Sections | Spec |
|---|---|---|
| 1 | Profile + Experience | §4.4, §4.5 |
| 2 | Decisions + Writing | §4.6, §4.7 |
| 3 | Working with me | §4.8 |
| 4 | Outside work | §4.9 |
| 5 | Contact + `llms.txt` | §4.10, §5 |
| Later | Ask Pulkit question log (not started) | §4.14 |

## 8. Decisions log

| # | Decision | Status |
|---|---|---|
| D1 | API-reference design (option A) | Accepted |
| D2 | Transaction-log dark theme (B), system diagram (C) | Rejected |
| D3 | Hero name "detokenizes" from a payment token | Accepted |
| D4 | Professional name only; never the nickname (test.md S-02 searches for it with the pattern `j[a]y`) | Accepted |
| D5 | Real JSON endpoints + llms.txt | Accepted |
| D6 | Ask Pulkit, grounded only in site content with sources | Accepted |
| D7 | Decision records (ADRs) | Accepted |
| D8 | Working with me as a README | Accepted |
| D9 | ⌘K menu, deploy hash in footer, changelog | Accepted (changelog reversed by D26) |
| D10 | Portrait in the hero | Rejected (reversed by D20) |
| D11 | Stage photo as an on-page Speaking section | Rejected (used only as link-preview image) |
| D12 | LinkedIn button in the top bar | Rejected (hero, Contact, ⌘K only) |
| D13 | Floating Ask Pulkit button, bottom left, square corners | Accepted |
| D14 | Terminal "every endpoint is live" line above the hero buttons | Accepted |
| D15 | Live transaction counter, labeled as an estimate | Accepted |
| D16 | Blameless postmortem section | Rejected |
| D17 | Newsletter signup in Writing + hero button | Accepted (Formspree collects signups; sending provider TBD) |
| D18 | Posts written in the repo, pushed to LinkedIn (not read from LinkedIn) | Accepted |
| D19 | Move to Astro for v1.0 | Accepted |
| D20 | Headshot replaces the hero code panel, framed as an API response (B1) | Accepted |
| D21 | Photo overlays: detokenize (B2), inspector (B3), curl headers (B4) | Rejected |
| D22 | Position Pulkit as a software engineering leader; never describe any role as program management | Accepted |
| D23 | No résumé on the site (no button, download or ⌘K command) | Accepted |
| D24 | Live terminal: code-panel requests type in and responses stream back on first view; hero terminal has its own Copy button; reduced motion shows everything at once | Accepted |
| D25 | Photo stream that decodes four random photos every 7s, replacing the section's code panel and the 6-frame "STREET NYC" contact sheet | Proposed (awaiting Pulkit's review) |
| D26 | No changelog on the site; kept in `CHANGELOG.md` in the repo | Accepted |
| D27 | `llms.txt` is published for AI tools but never linked visibly on the site | Accepted |
| D28 | Contact is a form in a dialog (Formspree) plus LinkedIn; no GitHub link or public email address | Accepted |
| D29 | Light or dark picked at random once per visit for freshness; system setting ignored; a floating switch beside Ask Pulkit overrides it and is remembered; footer label says which and why. Not a reversal of D2, which rejected a dark-only redesign | Proposed (awaiting Pulkit's review) |

## 9. Open items before launch

- [x] 404 page, `sitemap.xml`, `robots.txt` (2026-12-19). Until the Astro move, add each new post to `sitemap.xml` by hand
- [x] LinkedIn profile URL: https://www.linkedin.com/in/pulkitsidhu/ (Phase 1 files updated; later-phase sections still say `your-handle` and get fixed as each phase ships)
- [x] Contact form connected to its own Formspree form (2026-12-19)
- [x] Contact form: Pulkit confirmed a real message arrives (2026-12-19)
- [x] Contact copy approved by Pulkit (2026-12-19), no badge
- [x] Photos for Outside work (26 added 2026-12-18, 6 more on 2026-12-19)
- [x] Decisions approved by Pulkit (2026-12-13), badge removed
- [x] Working with me approved by Pulkit (2026-12-17), no badge
- [ ] Replace the 3 sample posts with real posts, or hide the list until the first post
- [ ] Choose a newsletter provider (Buttondown or Kit)
- [ ] Original high-resolution stage photo for a sharper `og.jpg`
- [x] SikhTunes card link: https://www.youtube.com/@sikh-tunes
- [ ] When https://www.gursikh.com is live: link the GurSikh card and drop "Coming soon."
- [x] Outside work copy approved by Pulkit (2026-12-18), no badge
- [ ] Ask Pulkit question log (§4.14, later). Pulkit to decide: storage (Cloudflare Worker suggested, Formspree or Google Sheet); notice (visible note suggested, opt-in checkbox, or log only unanswered questions); review (weekly email summary suggested, on demand, or an email per question)
