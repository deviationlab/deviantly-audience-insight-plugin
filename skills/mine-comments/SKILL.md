---
name: mine-comments
description: Mine top-liked TikTok and YouTube comments for a video or topic and group them into praise, complaints, questions, and buying objections.
---

Call `mine_comments` with `video_id` or `topic` (plus optional `platform`, `country` full name, `lang`, `limit`).

Organize the real comments into:
1. Praise / positive sentiment (cite exact likes + quotes).
2. Complaints / pushback.
3. Repeated questions / confusion.
4. Objections or hesitations.

If `status` is `no_results`, say clearly no matching comments were found and never fabricate quotes.
