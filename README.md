# pulkitsidhu.com

The personal website of Pulkit Sidhu. Right now (v0.6) it is plain HTML, CSS and JavaScript with no build step. It moves to Astro for v1.0. The section-by-section rollout plan is in `spec.md`, section 7.

- `spec.md`: what the site is and every decision made (source of truth)
- `test.md`: how the site is tested
- `CLAUDE.md`: rules Claude Code follows in this repo

## Run it locally

From this folder in the VS Code terminal:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Try the API: `curl http://localhost:8000/v1/profile.json`.

## How changes get made

`main` is what's live on pulkitsidhu.com. Never commit to it directly.

1. Make a branch: `git switch -c fix/short-description`
2. Make the change, then `git add .` and `git commit -m "fix: short description"`
3. Push the branch: `git push -u origin fix/short-description`
4. Open a pull request on GitHub, check it, then merge. GitHub Pages redeploys in about a minute.

## Hosting

GitHub Pages serves the `main` branch. The `CNAME` file sets the custom domain to `pulkitsidhu.com`. DNS records are listed in `spec.md`, section 7.

The `archive/` folder (old drafts) is listed in `.gitignore`, so it stays on this computer and is never pushed.
