---
name: find-pain-points
description: Find and rank the top audience frustrations, problems, and friction points from high-engagement comments on TikTok and YouTube.
---

Call `get_pain_point_candidates` (optionally paired with `mine_comments` for full context). Always pass full country names when filtering.

Synthesize and rank 3–7 concrete pain points weighted by `like_count` and `reply_count`. For each pain point include:
- Core frustration in plain language.
- Evidence count + highest-liked quote.
- Concrete content/product angle to address it.
