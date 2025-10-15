# Arvaa Mikä Kaupunki – Game Design Draft

## Vision & Pillars

1. **Instant Recognition Challenge** – Evoke the thrill of spotting familiar Finnish landmarks or discovering new locations.
2. **Snackable Sessions** – Make play sessions fast and repeatable, ideal for commuting or quick breaks.
3. **Meaningful Progression** – Reward mastery with streaks, achievements, and fair competitive systems.
4. **Community-Driven Content** – Encourage contributions and social sharing while maintaining quality via curation.

## Target Audience

- Geography enthusiasts and travellers who enjoy map-based trivia.
- Casual mobile gamers seeking light, educational entertainment.
- Finns living abroad and locals wanting to test their knowledge of regions.

## User Experience Flow (Quick Play)

1. **Home Screen**: Shows current streak, daily challenge status, and leaderboards.
2. **Round Start**: Countdown timer displays while the photo loads.
3. **Guess Input**: Player chooses a city via search-as-you-type field or map selection.
4. **Result Reveal**: Displays correct answer, distance between locations, and awarded points.
5. **Feedback Screen**: Presents streak progression, achievement progress, and a teaser image for the next round.

## Scoring Formula (Draft)

```
base = max(0, 1000 - (distance_km * 10))
speed_bonus = 1 + max(0, (5 - response_time_seconds)) * 0.1
streak_multiplier = 1 + (current_streak // 5) * 0.2
round_score = round(base * speed_bonus * streak_multiplier)
```

- `distance_km` is the haversine distance between guessed and actual coordinates.
- Base points floor at 0 to avoid negative scores.
- Speed bonus caps at 1.5× if answered within 0–5 seconds.
- Streak multiplier increases every 5 consecutive correct answers to avoid runaway scores.

### Accuracy Bands

| Distance | Feedback | Bonus |
| --- | --- | --- |
| 0–5 km | "Spot On!" | +100 bonus points |
| 5–25 km | "Close!" | +50 bonus points |
| 25–50 km | "Not Far" | No bonus |
| 50+ km | "Off the Mark" | Streak resets |

## Hints & Power-Ups

- **Region Reveal**: Shows the Finnish region (maakunta) – costs in-game coins or rewarded ad.
- **Letter Hint**: Reveals the first letter of the city name – limited per session.
- **Streak Shield**: Prevents the next incorrect answer from breaking the streak.

## Progression & Economy

- **Currencies**: Coins (earned in-game) and premium gems (optional purchase).
- **Shop**: Offers hints, streak shields, and cosmetic themes for the UI.
- **Season Pass** (optional): Time-limited progression track with exclusive rewards.

## Content Management

- Photos stored with metadata: `id`, `city`, `municipality`, `region`, `latitude`, `longitude`, `tags`, `attribution`, `license`, `quality_rating`.
- **Rotation Rules**: Ensure regional diversity and avoid repeating the same municipality within a short span.
- **Quality Review**: Automated image analysis (blurriness, exposure) plus manual curator approval.

## Backend Feature Breakdown

| Feature | Description |
| --- | --- |
| Authentication | Email/password, Apple, Google, and optional anonymous guest mode. |
| Photo Service | Serves random or curated photos with metadata; handles difficulty tiers. |
| Guess Evaluation | Calculates distance, determines accuracy band, and returns score + feedback. |
| Leaderboards | Real-time leaderboards using Redis sorted sets; daily and weekly resets via scheduled jobs. |
| Player Profile | Stores streaks, achievements, inventory, and session history. |
| Analytics | Tracks session duration, guess accuracy, retention metrics. |

## Tech Stack Assumptions

- **Mobile**: React Native + Expo (fast iteration) or Flutter (native performance).
- **Backend**: Node.js (NestJS) or Python (FastAPI) microservice with REST endpoints.
- **Database**: PostgreSQL for relational data; Redis for caching and leaderboards.
- **Cloud**: AWS (Lambda + API Gateway) or Vercel for serverless functions; S3 for photos.
- **Maps & Geo**: Mapbox APIs (reverse geocoding, static maps) and Turf.js for calculations.

## Roadmap (High-Level)

1. **Concept Validation**
   - Paper prototype and user interviews
   - Collect initial photo set (30–50 images)

2. **Vertical Slice**
   - Implement Quick Play core loop
   - Local scoring and streak logic
   - Basic UI in React Native/Flutter

3. **Beta Features**
   - User accounts, cloud sync, and leaderboards
   - Daily Challenge and push notifications
   - Content pipeline tooling

4. **Launch Readiness**
   - QA, localisation (Finnish & English), accessibility audit
   - App Store / Google Play preparations
   - Marketing assets and soft launch

5. **Post-Launch**
   - Seasonal events (e.g., "Lapland Week")
   - Community photo submissions with moderation
   - Expand to Nordic neighbours as DLC
