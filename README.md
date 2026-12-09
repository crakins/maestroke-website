# maestroke-website

Static site for https://maestroke.a6ents.com. Plain HTML and CSS, no build step.

Preview: `npx wrangler pages dev .` (serves `/privacy` and `/support` like Cloudflare does).

Cloudflare Pages settings: framework preset **None**, build command empty, output directory `/`.

Before publishing, `grep -n "TO CONFIRM" *.html` should find nothing. The policy text came from `docs/privacy-policy.md` in the app repo; keep the two in step.
