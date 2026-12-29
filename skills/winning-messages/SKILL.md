---
name: winning-messages
description: Extract real buyer-intent signals and persuasive messaging angles from TikTok and YouTube comments.
---

Call `get_purchase_intent_candidates` (keep `include_tiktok_flag=false` by default because TikTok's crawler flag mostly captures generic questions).

Filter out false positives yourself, then highlight:
- Genuine purchase-intent comments (asking for link, price, where to buy, brand name, restock, worth it).
- Language/phrases real buyers use.
- 3–5 actionable ad hooks or video talking points grounded in those comments.
