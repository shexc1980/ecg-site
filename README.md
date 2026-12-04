# elevoncapitalgroup.com

Static site on GitHub Pages (custom domain in `CNAME`). No build step, no trackers, no third-party requests.

## Pages

| Path | File | Notes |
|---|---|---|
| / | index.html | ECG home (software and AI focus). Holds the impact.com site-verification meta tag — keep it. |
| /services, /about, /contact | services.html, about.html, contact.html | |
| /apps | apps.html | Apps list; Rapportly section links to /rapportly; support and delete-account anchors. |
| /rapportly | rapportly.html | Rapportly brand page (Dec 3-4 2026). Own brand: assets/rapportly/ (wordmark SVGs from the app repo, Plus Jakarta Sans 700/800 subset woff2 under OFL, rapportly.css, icons, og.png). Illustrative phone screens built in HTML with made-up people; swap for real screenshots (metadata stripped) after build 19. Holds the impact.com meta tag — keep it. Used as the Website channel on impact.com, Rakuten and Awin. |
| /rapportly-privacy | rapportly-privacy.html | Rapportly privacy policy (mentions affiliate links). |
| /privacy | privacy.html | ECG privacy. |

## Rules

- Public copy never names service providers or vendors (describe by type) and never says Elevon Agents belongs to ECG.
- Every image or font committed is stripped of metadata.
- The Rapportly page's facts must match the app and docs/RAPPORTLY-GTM.md (repo shexc1980/rapportly, branch claude-tools): no ads, affiliate disclosure in the FAQ ("How do gift links work?"), 4 groups, private beta.
- Affiliate network verification tags live in the `<head>` of index.html and rapportly.html.
