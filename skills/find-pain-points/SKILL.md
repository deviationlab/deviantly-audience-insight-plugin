---
name: find-pain-points
description: Rank recurring customer frustrations, product defects, and price or quality objections from public audience feedback.
---

# Find Pain Points

1. Call `get_pain_point_candidates` scoped by `topic`, `video_id`, or `country` (default 30 days; widen to 60–90 days for niche topics).
2. Deduplicate overlapping complaints into 3–6 ranked pain-point clusters ordered by engagement weight (`like_count` + `reply_count`).
3. For each pain point, provide: Theme, Severity/Frequency, 1–2 verbatim evidence quotes with links, and a concrete product or messaging fix.
4. If explicit pain-point candidates are sparse, follow up with `mine_comments` to inspect general feedback without inventing complaints.
