---
name: mine-comments
description: Synthesize top-engaged audience discussions into structured themes of praise, complaints, questions, and objections.
---

# Audience Discussion Synthesis

1. Call `mine_comments` filtered by `topic`, `video_id`, `search_text`, `country`, `platform`, or `lang`.
2. Group returned verbatim entries into 4 clear buckets: Praise, Complaints, Questions, and Objections.
3. Quote only real entries returned by the tool, citing `like_count`, `reply_count`, and `video_url`.
4. If the tool returns `no_results`, state clearly that no matching discussions were found in the selected window and suggest widening `days` (up to 90) or broadening the keyword.
