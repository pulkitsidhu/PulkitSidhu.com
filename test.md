# test.md — pulkitsidhu.com

How to check that the whole site works. Each test has an ID, steps and the expected result.
Run the **Every change** smoke test on every pull request, plus the sections your change touches. Run everything before a release.

**Where to run:**
- Local: `python3 -m http.server 8000` (now) or `npm run preview` (after the Astro move), then open http://localhost:8000.
- Live: https://pulkitsidhu.com.
- Set `BASE` to whichever you're testing: `BASE=http://localhost:8000` or `BASE=https://pulkitsidhu.com`.

**Viewports:** desktop 1280×900 and mobile 390×844 (Chrome DevTools → device toolbar).

Legend: 🤖 = should be automated in CI (Playwright or shell). 👀 = manual check.

---

## 0. Every change (smoke test, about 3 minutes)

| ID | Steps | Expected |
|---|---|---|
| S-01 🤖 | Load `/` | No console errors. Title is "Pulkit Sidhu \| API reference". |
| S-02 🤖 | `grep -riIE "j[a]y" dist/` (or the repo, excluding `archive/`). `-I` skips images, where the letters can occur by chance. The pattern is written as `j[a]y` so this file never contains the nickname itself. | No matches. |
| S-03 🤖 | `curl -s $BASE/v1/profile.json \| jq .name` | `"Pulkit Sidhu"` |
| S-04 👀 | Scroll the whole page on desktop and mobile | Every section renders; nothing overlaps or overflows sideways. |
| S-05 🤖 | Check the README section (`#readme .md .tx`) | Text wraps onto multiple lines (regression test for the v0.6 CSS class collision). |

---

## 1. Content rules

| ID | Steps | Expected |
|---|---|---|
| C-01 🤖 | Search all built files for the nickname (pattern `j[a]y`, case-insensitive) | None, including meta tags, JSON, `llms.txt` and the RSS feed. |
| C-02 👀 | Compare every number on the page with spec.md §2 "Approved facts" | Every claim is listed there. |
| C-03 🤖 | Search for `draft copy` badges | None on the page: Decisions, Working with me, Outside work and Contact were approved by Pulkit. Any new Claude-written section keeps its badge until he approves it. |
| C-04 🤖 | Search for `your-handle`, `hello@pulkitsidhu.com` placeholder, `CONTACT_FORM_ID`, `TODO` | Before launch: list them. At launch: none left. |
| C-05 👀 | Read Decisions and all posts | No confidential or internal Capital One details. |
| C-06 🤖 | Count `<img` in the hero; search for a `#speaking` section | Exactly one: the headshot. No Speaking section (spec D11, D20). |

## 2. Top bar and transaction counter

| ID | Steps | Expected |
|---|---|---|
| T-01 🤖 | Desktop: inspect the top bar | Brand + `api v1`, counter, Search ⌘K, Ask Pulkit. **No LinkedIn button.** |
| T-02 🤖 | Read the counter at about 1s and 3s after load | Difference ≈ 69,000 (±10%). Rate ≈ 34,722/s. |
| T-03 🤖 | Read the counter text | Ends with "transactions since you arrived" and shows the `est.` tag. |
| T-04 👀 | Hover the counter | Note: "Estimated from 3B+ transactions a day across payment systems I've led. Not live data." |
| T-05 🤖 | Mobile | Shows `N txns`; past 1,000,000 shows `N.NM txns`. `api v1` tag and Ask Pulkit header button hidden. |
| T-06 👀 | Watch the number for 5s | Width doesn't jitter (tabular digits). |
| T-07 🤖 | Emulate `prefers-reduced-motion: reduce` | Counter updates about once a second; the dot doesn't pulse. |
| T-08 🤖 | Scroll down | Top bar stays pinned. |
| T-09 🤖 | 20 fresh visits (new browser session each), some with the system set to dark | Both modes appear; the system setting makes no difference; footer reads `theme: "…" // picked at random for this visit`; no flash of the wrong colours on load. |
| T-10 🤖 | In one visit: home → a post → 404 → home | Same mode on every page. |
| T-11 🤖 | Click the floating light/dark switch on a post, press Back, then open a new session | Mode flips; `aria-pressed`, tooltip and footer (`// your choice`) update; the page Back returns to shows the choice too (even when restored from the browser's cache); the new session keeps the choice. |
| T-12 🤖 | Disable JavaScript | Page is light; no switch and no theme label. |
| T-13 👀 | Dark mode: scroll every section, open ⌘K, Ask Pulkit and Contact | All text readable (WCAG AA); no white boxes left; code panels, photos and the LinkedIn button look as in light mode. |

## 3. Hero

| ID | Steps | Expected |
|---|---|---|
| H-01 🤖 | Load the page | Token line shows `tok_` + 24 hex characters, different on every load. |
| H-02 👀 | Watch the name | Starts as scrambled monospace characters and resolves to "Pulkit Sidhu" in about 1–1.5s. |
| H-03 🤖 | Reduced motion on | Name shows immediately, with no scramble. |
| H-04 🤖 | Screen reader name of the `h1` | Always "Pulkit Sidhu", even mid-animation. |
| H-05 🤖 | `curl -sI $BASE/v1/profile/photo.jpg` | `200` and `content-type: image/jpeg` |
| H-06 🤖 | Read the hero image's `alt` | "Pulkit Sidhu" |
| H-07 👀 | Mobile 390px | Photo stacks under the buttons, full width, face not cropped |
| H-05 🤖 | Order of elements | Lede → supporting line → terminal block → buttons (terminal above the buttons). |
| H-06 🤖 | Click the terminal block or its **Copy** button | Clipboard holds `curl https://pulkitsidhu.com/v1/profile.json`; response line shows `"copied": true`, then resets after about 2s. |
| H-07 👀 | Open the page from `file://` in a browser that blocks the clipboard | Response line shows the `403` message instead of failing silently. |
| H-08 🤖 | Click **Connect on LinkedIn** | Opens the LinkedIn profile in a new tab. |
| H-09 🤖 | Click **Subscribe to the newsletter** | Scrolls to the signup box; email field gets focus. |
| H-10 🤖 | Hero buttons | Only **Connect on LinkedIn** and **Subscribe to the newsletter**. No Résumé button (D23). |
| H-11 👀 | Load the page, then scroll to Experience | Hero command types in, "···", then the hint types back. Each code panel types its `curl` request and streams the response the first time it scrolls into view, and never again. |
| H-12 🤖 | Reduced motion on | Hero terminal and all code panels show their full text immediately, with no typing. |
| H-13 🤖 | Click a panel's **Copy** while it is still typing | Clipboard holds the full `curl` command, not the partly typed one. |

## 4. Sidebar and navigation

| ID | Steps | Expected |
|---|---|---|
| N-01 🤖 | Click each sidebar link | Scrolls to the right section; heading isn't hidden under the top bar. |
| N-02 🤖 | Scroll through the page | The highlighted sidebar item matches the section in view. |
| N-03 🤖 | Mobile | Sidebar hidden. |
| N-04 🤖 | Search the visible page for `llms.txt` | No visible link (D27). The `<head>` has a `<link rel="alternate" type="text/plain">` to `/llms.txt`, which returns 200. |

## 5. Code panels and Copy buttons

| ID | Steps | Expected |
|---|---|---|
| P-01 🤖 | Click each **Copy** button | Clipboard holds that panel's `curl` command; button says "Copied", then resets. |
| P-02 👀 | Compare each code panel with its real endpoint | Same field names and values (the page panel may be abbreviated). |
| P-03 🤖 | Desktop at 1280px | No horizontal scrollbar inside any panel. |
| P-04 👀 | Desktop | Code panels stick while the prose beside them scrolls. |

## 6. Real API (spec §5)

Run these from any terminal. With `jq` installed (`brew install jq`), each command also proves the file is valid JSON: `jq` errors on invalid JSON.

```bash
BASE=https://pulkitsidhu.com   # or http://localhost:8000

for p in profile experience decisions writing outside_work search-index; do
  printf "%-14s " "$p"; curl -s -o /dev/null -w "%{http_code} %{content_type}\n" "$BASE/v1/$p.json"
done
curl -s $BASE/v1/profile.json | jq '.name, .role, .links.linkedin'
curl -s $BASE/v1/experience.json | jq '.data | length'
curl -s $BASE/v1/writing.json | jq '.data[0] | {title, date, url, linkedin_url}'
curl -s $BASE/llms.txt | head -5
curl -s $BASE/rss.xml | head -20
```

| ID | Expected |
|---|---|
| A-01 🤖 | Every endpoint returns `200` and `application/json`. |
| A-02 🤖 | Every endpoint parses with `jq`. |
| A-03 🤖 | `profile.name` = "Pulkit Sidhu"; no `goes_by` field; `links.linkedin` is the real URL (not `your-handle`). |
| A-04 🤖 | `experience.data` has 5 entries; the first is `capital_one` with `current: true`. |
| A-05 🤖 | `writing.data` matches the published posts, newest first. Drafts never appear. |
| A-06 🤖 | `llms.txt` starts with `# Pulkit Sidhu` and links only to URLs that return 200. |
| A-07 🤖 | The values in the page's code panels match the endpoint responses (same source data). |
| A-08 👀 | Run the `curl` from the hero on a different computer | It works for someone who isn't you. |

## 7. Decisions

| ID | Steps | Expected |
|---|---|---|
| D-01 🤖 | Load the page | 3 records; ADR-001 open, the others closed. |
| D-02 🤖 | Click a record's header; press Enter on a focused header | Toggles open and closed; the chevron rotates. |
| D-03 👀 | Read an open record | Context, Options (rejected ones struck through), Decision, Cost. |
| D-04 🤖 | Mobile | Labels stack above their text; nothing overflows. |

## 8. Writing and newsletter

| ID | Steps | Expected |
|---|---|---|
| W-01 🤖 | Home page Writing section | Latest 3 published posts, newest first, each with date and read time. |
| W-02 🤖 | Click a post | Opens `/writing/<slug>/` with the full post; 200. |
| W-03 🤖 | Submit the newsletter form empty | "Enter your email address." Field focused. |
| W-04 🤖 | Submit `a@b` | "That email doesn't look right. Check it and try again." |
| W-05 🤖 | Type into the field after an error | The error disappears. |
| W-06 👀 | Submit a real email (after the provider is connected) | Success message; confirmation email arrives; address shows in the provider's dashboard. |
| W-07 🤖 | "Follow me there" link | Opens the LinkedIn profile. |

## 9. Publishing pipeline (spec §6)

Use a test post on a branch. **For the LinkedIn steps, use a test LinkedIn app, or set `linkedin: false` until you're ready for a real post.**

| ID | Steps | Expected |
|---|---|---|
| PB-01 🤖 | Add a post with `status: draft`, open a PR | CI passes. After merge, the post is **not** on the site, in `writing.json` or in RSS. |
| PB-02 🤖 | Change it to `status: published`, open a PR, merge | Within ~2 min: on the home page, at `/writing/<slug>/`, in `writing.json`, in `rss.xml`. |
| PB-03 👀 | Check the Actions tab after the merge | The `deploy` and `linkedin` workflows both pass. |
| PB-04 👀 | With `linkedin: true` | One LinkedIn post appears. The bot commits `linkedin_url` into the post file. |
| PB-05 🤖 | Re-run the deploy and linkedin workflows | No second LinkedIn post (the filled `linkedin_url` prevents it). |
| PB-06 🤖 | `linkedin: false` | No LinkedIn post; still published on the site. |
| PB-07 👀 | After the newsletter provider is connected | Subscribers get the email within the provider's RSS polling window. |
| PB-08 🤖 | Expired or missing `LINKEDIN_ACCESS_TOKEN` | The linkedin workflow fails with a clear message; the site deploy still succeeds. |
| PB-09 🤖 | Front matter missing `title` or `date` | CI fails the build with a message naming the file. |

## 10. Working with me (README)

| ID | Steps | Expected |
|---|---|---|
| R-01 🤖 | Desktop | File tab `README.md`, path `pulkitsidhu/working-with-pulkit`, line numbers on the left, text wrapping normally. |
| R-02 👀 | Read it | Heading "Working with Pulkit"; sections: decisions, 1:1s, expectations, escalating. |
| R-03 🤖 | Mobile | Line numbers hidden; text readable at full width. |

## 11. Outside work

| ID | Steps | Expected |
|---|---|---|
| O-01 🤖 | Watch the photo stream for 15s | Four photos, always one wide and three tall, with the wide one in a different spot each round (mobile: above or below). All four change about every 7s, in random order. Within each shape, no repeats until all have been shown; never the same photo twice at once. |
| O-02 🤖 | Click any photo; click again or press Esc | Opens full size; closes. The rotation waits while it is open. |
| O-03 🤖 | Every entry in `/v1/photos.json` | Image returns 200, has `alt` text and carries no camera metadata. |
| O-05 🤖 | **Pause**, then **Next**, then **Play** | Stops; moves on to four new photos; resumes. |
| O-06 🤖 | Reduced motion on | Starts paused; **Next** swaps with no tile effect. |
| O-04 🤖 | Weekend-build cards | SikhTunes opens its YouTube channel; GurSikh says "Coming soon." with no link until gursikh.com is live. |

## 12. Contact and footer

| ID | Steps | Expected |
|---|---|---|
| F-01 🤖 | Contact links | LinkedIn opens. No GitHub link or email address (D28); no résumé link (D23). |
| F-05 🤖 | Click **Contact me**; also run it from ⌘K | The form opens with Name focused. × and Esc close it. |
| F-06 🤖 | Send it empty, then with only a name, then with email `a@b`, then with no message | Each shows its own message (spec §4.10) and focuses that field. |
| F-07 🤖 | Make the send fail | "Your message was not sent…" and the typed text is still there. |
| F-08 👀 | Send a real message | The form is replaced by the success message and **Back to site**, which closes the dialog. Reopening shows an empty form. The message arrives in Pulkit's inbox. |
| F-02 🤖 | Footer year | Current year. |
| F-03 🤖 | Footer deploy hash | Matches the latest commit on `main` (`git rev-parse --short HEAD`); the link opens that commit on GitHub. |
| F-04 🤖 | Changelog | Not on the page (D26). In `CHANGELOG.md`, newest version first; the top entry matches the latest release tag. |

## 13. ⌘K command menu

| ID | Steps | Expected |
|---|---|---|
| K-01 🤖 | Press ⌘K (Mac) / Ctrl+K (Windows); click Search | Menu opens with the input focused. |
| K-02 🤖 | Type `dec` | Only "Decisions" shows. |
| K-03 🤖 | ↓ ↓ Enter | Runs the highlighted command. |
| K-04 🤖 | Type `zzz` | "No matches" message suggesting Ask Pulkit. |
| K-05 🤖 | Run every command once | Each one does what its name says (jump, Ask, Contact me, LinkedIn, Subscribe, Copy). |
| K-06 🤖 | Esc, click outside, press ⌘K again | Closes in all three cases. |

## 14. Ask Pulkit

| ID | Steps | Expected |
|---|---|---|
| Q-01 🤖 | Click the top-bar button, the floating button, and the ⌘K command | All three open the same dialog. |
| Q-02 🤖 | Floating button | Bottom left, square corners, visible on every scroll position; label hidden on mobile (icon only). |
| Q-03 🤖 | Click "How does he run large migrations?" | Answer cites ADR-001 with a link. |
| Q-04 🤖 | Ask "What is he like to work for?" | Cites README sections (decisions, 1:1s, escalating), not "Outside work". |
| Q-05 🤖 | Ask "What's his favorite pizza?" | Honest "nothing on this site answers that yet" message. |
| Q-06 🤖 | Submit empty | "Type a question first." |
| Q-07 🤖 | Click a source link | Dialog closes and the page scrolls to that section. |
| Q-08 🤖 | Ask with HTML in it, such as `<img src=x onerror=alert(1)>` | Shown as plain text; nothing runs. |
| Q-09 👀 | v2 only (Claude API): ask 5 varied questions | Answers are short, cite sources, never invent facts outside spec §2; rate limit works; the API key is not visible in page source or network responses. |

## 15. Accessibility

| ID | Steps | Expected |
|---|---|---|
| X-01 🤖 | Run axe (Playwright `@axe-core/playwright`) or Lighthouse | No serious or critical issues; Accessibility score ≥ 95. |
| X-02 👀 | Tab through the whole page | Every control reachable in a sensible order; orange focus ring always visible. |
| X-03 🤖 | "Skip" behavior: dialogs | Focus moves into ⌘K / Ask dialogs when they open and returns when they close; Esc closes. |
| X-04 👀 | VoiceOver (Mac: ⌘F5) on the hero, counter and dialogs | Name read correctly; the counter isn't read out every tick. |
| X-05 🤖 | Contrast check | All text meets WCAG AA. |

## 16. Performance and SEO

| ID | Steps | Expected |
|---|---|---|
| L-01 🤖 | Lighthouse (mobile) on the live site | Performance, Accessibility, Best Practices, SEO all ≥ 95. |
| L-02 🤖 | Page weight | Under 300 KB before photos load. |
| L-03 👀 | Paste the URL into LinkedIn Post Inspector (linkedin.com/post-inspector) | Shows title, description and the stage photo preview. |
| L-04 👀 | Paste the URL into Slack and iMessage | Same preview. |
| L-05 🤖 | `curl -I https://pulkitsidhu.com` and `http://` and `www.` | HTTPS works; http and www redirect to https://pulkitsidhu.com. |
| L-06 🤖 | `/sitemap.xml` and `/robots.txt` | Present and valid. The sitemap lists the home page and every post in `/v1/writing.json`; each URL returns 200. |
| L-07 🤖 | A missing page, such as `/nope` | Custom 404 page in the same design. |

## 17. Cross-browser

| ID | Steps | Expected |
|---|---|---|
| B-01 👀 | Latest Chrome, Safari, Firefox on Mac | Everything in sections 2–14 works. |
| B-02 👀 | Safari on iPhone, Chrome on Android | Mobile layout, floating button, dialogs, counter work. |

---

## Release checklist (before tagging a version)

1. All 🤖 tests pass in CI.
2. 👀 tests for the sections you changed are done.
3. spec.md §9 open items reviewed.
4. `CHANGELOG.md` entry added; tag the release: `git tag v1.0.0 && git push origin v1.0.0`.
