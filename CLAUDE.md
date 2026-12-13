# CLAUDE.md — pulkitsidhu.com

Read this file before doing any work in this repo. Then read `spec.md` for what to build and `test.md` for how to check it.

## What this site is

The personal website of **Pulkit Sidhu**, Sr. Director of Software Engineering at Capital One (Global Payment Network Tech, Payments Tokenization), with 20+ years at Stripe, Broadridge, TIAA and New York Life.

The site has one job: show that Pulkit is an **executive engineering leader who is still hands-on**. Every design and content choice should serve both halves at once:

- **Executive:** judgment, scale, clear communication, leadership philosophy.
- **Hands-on:** it is built like a product. Real API endpoints, a changelog, deploy hashes, decision records.

The design concept is **"the site is an API reference"**, in the style of Stripe's docs. Each section is an endpoint (`GET /v1/experience`), with readable prose on the left and a real request/response code panel on the right. The signature moment is the hero: Pulkit's name loads as a scrambled payment token and "detokenizes" into plain text.

## Who reads it

1. Recruiters and executive search firms: skim the hero, experience and LinkedIn.
2. Hiring executives (CTOs, CEOs): read Decisions and Working with me.
3. Engineers and future direct reports: try the `curl` commands, ⌘K, and Ask Pulkit.

## Non-negotiable rules

- **Name:** always "Pulkit Sidhu" or "Pulkit". **Never the nickname** (the three-letter one that `test.md` S-02 searches for with the pattern `j[a]y`) anywhere: page, JSON, `llms.txt`, meta tags, comments or commit messages. Don't spell it out in the docs either: the repo is public.
- **No confidential employer information.** Decision records and posts describe general patterns and public facts only. Nothing internal to Capital One. If unsure, leave it out and flag it.
- **No invented facts.** Use only numbers and claims from `spec.md` → "Approved facts". Do not add metrics, employers, events or titles that aren't there.
- **Draft copy stays labeled.** Content written by Claude rather than Pulkit keeps its `draft copy` badge until Pulkit rewrites it and removes the badge himself.
- **The transaction counter is labeled as an estimate** ("est." plus its hover note). Never present it as live data.
- **One photo on the page: the hero headshot**, inside its response frame (spec D20). The stage photo is used only as the link-preview image (`images/og.jpg`). No other portraits.
- **LinkedIn is not in the top bar.** It appears in the hero buttons, Contact and the ⌘K menu.
- Keep the design decisions in `spec.md` → "Decisions log". Don't reintroduce rejected ideas without asking.

## How to work in this repo

Pulkit is using this project to learn Git and GitHub. When working with him:

- Explain each Git step in plain English before running it (what a branch is, why we commit, what a PR does).
- **Never commit or push directly to `main`.** `main` is what's live on pulkitsidhu.com.
- One change per branch. Branch names: `feat/…`, `fix/…`, `content/…`, `post/…`, `chore/…`.
- Commit messages in the conventional style: `feat: add ⌘K menu`, `fix: counter class collides with README`, `post: tokenization migrations`.
- Open a pull request for every change. CI must pass before merging.
- After a user-visible change, add a line to the changelog (in `src/data/changelog.json` after the Astro move; in `index.html` before it).

## Commands

Before the Astro move (current state, plain HTML):

```bash
python3 -m http.server 8000          # serve the site at http://localhost:8000
curl http://localhost:8000/v1/profile.json
```

After the Astro move:

```bash
npm install          # once
npm run dev          # local dev server with live reload
npm run build        # production build into dist/
npm run preview      # serve the production build
npm test             # automated checks from test.md
```

## Where things live (after the Astro move)

```
src/
  content/posts/        one Markdown file per post (the Writing section)
  data/                 profile, experience, decisions, readme, changelog (single source of truth)
  pages/index.astro     the one-page site
  pages/v1/*.json.ts    the real API endpoints, generated from src/data
  pages/llms.txt.ts     generated from src/data
  pages/rss.xml.ts      feed used by the newsletter
public/images/og.jpg    link-preview image
.github/workflows/      ci.yml (test on PRs), deploy.yml (publish main), linkedin.yml (post sync)
```

The page and the JSON endpoints must read from the same `src/data` files, so they can't drift apart.

## Definition of done for any change

1. It matches `spec.md`.
2. The relevant sections of `test.md` pass, plus the "Every change" smoke test.
3. It works at 390px (mobile) and 1280px (desktop).
4. Changelog updated if visitors can see the change.
5. PR opened with a short description of what changed and how it was tested.
