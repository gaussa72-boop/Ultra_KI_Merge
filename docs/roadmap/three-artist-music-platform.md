# Three independent artist platforms

Status: specification prepared — awaiting three standalone repositories.

## Separate artist repositories
- Lyrical Assassin → `Lyrical-Assassin`
- Aurealis → `Aurealis-Music`
- Willi Gauss → `Willi-Gauss-Music`

Each artist gets an independent brand, public profile, discography, metadata, artwork, release calendar, social links, analytics and financial/royalty records. No shared artist credentials or cross-artist data access.

## Product scope
- Public artist website and responsive mobile layout.
- Authenticated artist dashboard.
- Release catalogue and workflow states: draft, review, asset validation, submitted, accepted, scheduled, live, rejected, takedown requested.
- Metadata fields: track/release title, version, artist, collaborators, language, genre, explicit flag, release date, territories, label, copyright and phonogram lines.
- Artwork/audio validation against current distributor requirements.
- Store ISRC/UPC/EAN only when assigned by a legitimate distributor; never invent IDs.
- Promotion calendar, press kit, biography and social links.
- Admin overview across all artists with separated permissions and statements.

## Distribution clarification
Spotify is a streaming service, not a general-purpose distributor for ordinary independent releases. Choose a distributor for delivery and use Spotify for Artists for profile claiming and analytics. Compare current provider plans, per-artist pricing, royalties, release limits, content rules, takedowns and API access before selecting. A Spotify Premium listening plan does not distribute music. Never promise playlists, streams or revenue.

## Security / rights
Documented OAuth only; secrets remain in server-side secret storage. No scraping or provider-control bypass. Confirm ownership/licensing for every recording, composition, sample, cover image and collaborator contribution. GDPR export/deletion and retention controls. Keep all unreleased assets private.

## Done criteria
Artist separation tests pass; rights and metadata are confirmed before submission; distributor submission and live status are provider-backed; public artist pages and release links are verified. No fake streams, royalties, profiles or delivery status.
