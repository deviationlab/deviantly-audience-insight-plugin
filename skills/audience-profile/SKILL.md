---
name: audience-profile
description: Build a real, evidence-backed audience profile from TikTok and YouTube comments (languages, countries, engagement patterns, top interests) without fabricated demographics.
---

Call `get_audience_signals` (or `get_audience_brief` for a single round-trip snapshot). Always pass full country names (e.g. `United States`, `Vietnam`) when filtering by country.

Report:
- Exact comment count, videos covered, unique commenters, platform split (TikTok vs YouTube), and total/avg likes.
- Observed language breakdown (noting `unknown_yt` means YouTube language was not tagged).
- Active countries if joined via `topic` or `country`.
- Persona hypotheses strictly grounded in quoted top-liked comments — explicitly state there are no hard age/gender/income demographics.
