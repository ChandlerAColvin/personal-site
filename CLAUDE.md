# Personal Site

A GitHub Pages site that currently shows only a "Coming soon" placeholder (`index.html`). Set up 2026-11-27 so the
address works before the real site is built.

- Repo: `ChandlerAColvin/personal-site` (public, branch `main`, Pages serves the repo root).
- Address: https://chandleracolvin.github.io/personal-site/
- Publish: commit, then `git push origin main`. GitHub Pages rebuilds in about a minute.
- The placeholder has `<meta name="robots" content="noindex">`. Remove it when the real site goes live.
- Commits use the GitHub no-reply email (set in this repo's local git config), so no personal email is published.

Off-limits: `ChandlerAColvin/chandleracolvin.github.io` (the root address) belongs to `Website-Business\`.
Don't touch it from here.

Custom domain (later, optional): add A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
`185.199.111.153` and a `www` CNAME to `chandleracolvin.github.io`, then set the domain under the repo's
Settings → Pages and tick Enforce HTTPS. Check those IPs against GitHub's docs first.
