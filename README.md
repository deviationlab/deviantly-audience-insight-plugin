# Murmurly - Audience Research for Claude

**Turn public audience discussions into evidence-backed pain points, objections, and buying-intent insights.**

Murmurly (by Deviantly) brings structured voice-of-customer research into Claude: inspect audience engagement signals, synthesize praise and complaints, rank recurring pain points, and surface high-intent buyer questions grounded in verbatim viewer feedback.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `audience-profile` | Measure observed audience activity, language split, and regional mix for a topic or video | *"Profile the audience reacting to retinol skincare videos in the United States over the last 30 days."* |
| `mine-comments` | Cluster top audience reactions into praise, complaints, questions, and objections | *"Summarize what viewers praise and complain about on skincare videos in the United States."* |
| `find-pain-points` | Rank recurring frustrations, product defects, and price or quality objections | *"Find the top customer pain points around acne patches over the last 30 days."* |
| `winning-messages` | Extract high-intent buying questions and exact customer phrasing for copywriting | *"Surface buyer-intent questions and exact phrasing from audiences asking about matcha."* |

### Example prompts

- Give me an audience research brief on "skincare" in the United States over the last 30 days.
- What are the top recurring customer pain points around "retinol" right now?
- Surface high-intent buyer questions asking where to buy or how much a product costs in Vietnam.
- Summarize praise, objections, and questions for this specific video ID.
- Show language split and engagement signals for audiences discussing "unboxing" in the US.

## Who it is for

Product managers, consumer researchers, growth marketers, brand strategists, copywriters, and founders validating positioning and messaging with real customer language.

## How to use

1. Enable **Murmurly - Audience Research** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install murmurly --marketplace deviationlab/murmurly-claude-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask about any topic, country, language, or video ID in plain language.

## Good to know

- Country filters accept full English country names (such as `United States`, `Vietnam`, or `United Kingdom`) as well as ISO-2 codes (`US`, `VN`, `GB`).
- Audience signals reflect observed discussion metadata (comment counts, engagement, languages, and active regions); Murmurly never fabricates age, gender, or income demographics.
- Lookback windows support 1–90 days (default 30 days).

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/audience-insight` via OAuth. It queries structured public discussion analytics available to your Deviantly account and sends your research questions to that service.
- **Read-only research**: All audience research tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
