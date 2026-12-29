# Hall Of Anime

A free-to-host anime discovery website starter.

## What works
- Live anime catalogue search powered by AniList's public GraphQL API.
- Real catalogue cover artwork, titles, descriptions, genres and scores supplied by AniList.
- Genre filters and a seasonal anime section.
- External watch links when the catalogue provider lists them.
- Responsive dark/purple design.

## Important limitations
- This is a catalogue/discovery site, not a video streaming host.
- Watch links and availability vary by title and country.
- It does not provide unauthorised anime downloads or copy anime videos.
- Real user accounts, persistent uploads, watch history and secure video storage need a backend and database. They are not included in this static starter.
- Seasonal section currently requests the 2026 season year; update the `seasonYear:2026` query as the calendar year changes, or add season-aware date logic.

## Run locally
Open `index.html` in a modern browser. Internet access is needed for catalogue data.

## Publish free with GitHub Pages
1. With help from a parent/guardian if needed, create or use a GitHub account.
2. Create a new public repository named `hall-of-anime`.
3. Upload `index.html` and this README to the repository root.
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish and use the URL shown in the Pages section.

No API key is required for this catalogue starter. Keep the repository public if using GitHub Pages on the free plan.
