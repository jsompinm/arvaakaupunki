# Arvaa Mikä Kaupunki

Arvaa Mikä Kaupunki ("Guess Which City") is a casual mobile geography game that challenges players to identify Finnish cities and municipalities from photographs. The concept focuses on short, addictive play sessions and social competition through leaderboards and daily challenges.

## Core Gameplay Loop

1. The player is shown a geotagged photo taken somewhere in Finland (landmark, street, landscape, etc.).
2. They submit a guess by typing or selecting the city / municipality.
3. The game awards points based on accuracy and speed, and the next round begins.
4. Streaks, challenges, and leaderboards encourage repeat play.

## Game Modes

| Mode | Description | Ideal Session Length |
| --- | --- | --- |
| Quick Play | Timed round of 5 photos. Designed for fast play and streak building. | 2–3 minutes |
| Daily Challenge | One curated photo per day. Global leaderboard resets every 24 hours. | < 1 minute |
| Endless | Infinite stream of photos until the player misses three guesses. | 5–10 minutes |

## Scoring & Progression

- **Accuracy Points**: Awarded on a sliding scale based on distance between the guess and the correct location. Exact matches yield the highest score; partial credit is given for municipalities within a 50 km radius.
- **Speed Bonus**: Multiplies the accuracy points if the player answers within specific time thresholds.
- **Streak Multiplier**: Consecutive correct answers increase a multiplier that boosts subsequent scores.
- **Achievements**: Milestones such as "Lapland Expert" or "Capital City Guru" unlock badges and cosmetic rewards.

## Leaderboards & Social

- **Daily Leaderboard**: Resets each day based on the Daily Challenge score.
- **Weekly Leaderboard**: Aggregates points earned during the week across all modes.
- **Friends Leaderboard**: Optional, requires account sign-in or social login.
- **Shareable Results**: Players can share a stylised image summarising their streaks or best round.

## Content & Data Sources

- Curated photo library with location metadata (could leverage open data repositories such as the Finnish Transport Infrastructure Agency image archives or crowdsourced submissions vetted by moderators).
- Each photo includes: GPS coordinates, city/municipality name, region, tags, photographer attribution, and licensing details.
- A content pipeline periodically refreshes the photo pool, adds seasonal events, and removes stale or low-performing images.

## Monetisation Ideas (Optional)

- Cosmetic purchases (map themes, avatar frames).
- Premium subscription that unlocks advanced analytics, historical stats, and offline modes.
- Ad-supported free tier, with rewarded ads that grant hints or streak protection.

## Technical Overview (Draft)

- **Client**: Cross-platform mobile app (React Native or Flutter) for iOS and Android.
- **Backend**: Node.js/TypeScript or Python (FastAPI), providing APIs for photos, scoring, leaderboards, and authentication.
- **Database**: PostgreSQL (game data, users) + Redis (leaderboards, caching).
- **Storage**: Cloud Object Storage (e.g., AWS S3) for photo assets and metadata.
- **Map & Geo Services**: OpenStreetMap or Mapbox for distance calculations and map overlays.
- **Analytics**: Segment/Amplitude integration for player behaviour insights.

## Next Steps

1. Finalise detailed game design (see `docs/game-design.md`).
2. Build UI wireframes and navigation flows.
3. Prototype the core guessing mechanic with a limited photo set.
4. Implement scoring logic and local streak tracking.
5. Add authentication, persistent progress, and backend leaderboards.
6. Polish, test with closed beta, and prepare launch content.
