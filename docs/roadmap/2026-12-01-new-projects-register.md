# New project register — 2026-12-01

Status: prepared in the central cockpit repository; standalone repositories not yet created.

## Operating rule
Every new independent product, artist identity, app, website, AI or service receives its own repository. First inspect both connected GitHub accounts for duplicates. Keep shared components in shared packages/services only when their API, ownership and release lifecycle are genuinely common. Do not mix independent product codebases.

## New standalone repositories required
| Project | Proposed repository | Category | Dependencies / integration map | Status |
|---|---|---|---|---|
| Lyrical Assassin | `Lyrical-Assassin` | Artist website + release dashboard | Distributor delivery; Spotify for Artists; Ultima catalog | Planned |
| Aurealis Music | `Aurealis-Music` | Artist website + release dashboard | Distributor delivery; Spotify for Artists; Ultima catalog; keep separate from Aurealis Creative AI | Planned |
| Willi Gauss Music | `Willi-Gauss-Music` | Artist website + release dashboard | Distributor delivery; Spotify for Artists; Ultima catalog | Planned |
| Ultima Data Central | `Ultima-Data-Central` | Protected shared data API | Ultima admin, approved websites/apps, PostgreSQL | Planned |
| Ultima Rechnungsapp | `Ultima-Rechnungsapp` | Invoice/document management | Ultima admin, Data Central, private object storage, OCR | Planned |

## Other recent workstreams to track
- Music distribution: compare distributor subscriptions for three separate artist identities, fees, payout terms, release limits, takedown rules, content policies and verified Spotify delivery. Spotify Premium is a listening subscription, not a distributor account; do not treat it as music distribution.
- Hosting cost consolidation: keep Render and Fly.io as low-cost as practical, inventory the three existing Render databases before any changes, and honor the stated maximum technical budget of €50/month. No database or service may be removed based only on an estimate.
- Railway: inspect both connected Railway accounts, repair deploys only after reading logs, and verify service health independently.
- Ultima Data Central: read-only inventory first; do not migrate or modify existing user data.
- Invoice web app: upload PDFs/images, extract invoice fields with AI/OCR, require human confirmation and show a searchable invoice overview.
- Business outreach: prepare tailored outreach drafts before sending; offer websites, mobile apps, Telegram bots and AI development. No emails are sent without explicit approval.
- Blog publishing: route Ate Rea/spiritual writing to the relevant Ate Rea/Cosmican destinations; science to science blogs; AI/software/technology to technology blogs; distinguish fact, hypothesis, personal idea and fiction. Preserve source text and edited publication text separately.

## Release and integration gates
1. Search for duplicates in all connected accounts.
2. Create the standalone repository in the intended account.
3. Add a README, license decision, architecture, threat model, setup instructions and tests.
4. Register only verified repository URLs in the central cockpit.
5. Connect relevant admin surfaces and APIs with least privilege.
6. Deploy only when provider is available and the user has authorized the deployment.
7. Mark live only after public URL, health check, core flow and logs are verified.

## Current limitation
The connected GitHub actions in this session support repository listing/search and file/branch/commit operations but do not expose a create-repository action. These project specifications are therefore prepared here; no standalone repositories are claimed as created.
