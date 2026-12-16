# h1-shodan-recon dashboard

A static front end for the private **h1-shodan-recon** bot. This repo holds
**only the page** — no scan data and no tokens.

Open the page and paste a fine-grained GitHub token (scoped to the private
`h1-shodan-recon` repo: **Contents: Read-only**, and **Actions: Read & write**
if you want to launch scans). The token is stored only in your browser and the
page reads the bot's `history/` results from the private repo through
`api.github.com`. Without a valid token, no data is shown.

Hosting: this repo is **public** so GitHub Pages works on the free plan, but it
contains no findings — the sensitive data stays in the private repo and is
fetched client-side on demand.
