![Local Prospect Brief](docs/banner.png)

# Local Prospect Brief

A free Claude skill that finds local small businesses by type and town, checks each
website, and tells you where each one is likely losing leads. You also get one friendly,
specific opening line per business.

Built for consultants, agencies and freelancers who help small businesses with AI,
automation or marketing. Runs on [Firecrawl](https://firecrawl.dev): Alexandria's local
business search plus website scraping.

```
"Find 10 HVAC contractors in Worcester, MA"
        │
        ▼
 openmart/businesses/search   → name, address, website, Google rating, socials
        │
        ▼
 firecrawl_scrape on each homepage (summary + links)
        │
        ▼
 6 gap checks: booking · after-hours · reviews · socials · freshness · website
        │
        ▼
 ranked table + 1 opener per business + CSV for your CRM
```

## Real results

First real run: 9 HVAC companies in Worcester, MA, December 2026. Names removed.

<p>
  <img src="docs/results.png" width="400" alt="Ranked results table">
  <img src="docs/patterns.png" width="400" alt="Patterns found">
</p>

Full sample: [example-output.md](local-prospect-brief/example-output.md)

## What you need

- A [Firecrawl](https://firecrawl.dev) account (the free tier covers a test run)
- The Firecrawl MCP server connected to Claude (Claude Code, Claude Desktop or claude.ai),
  or any agent that loads `SKILL.md` skills

## Install

**Claude Code:** copy the `local-prospect-brief` folder to `~/.claude/skills/`

```bash
git clone https://github.com/<your-username>/local-prospect-brief.git
cp -r local-prospect-brief/local-prospect-brief ~/.claude/skills/
```

**Claude app (claude.ai or Desktop):** zip the `local-prospect-brief` folder and upload
it under Settings → Capabilities → Skills.

## Use it

Ask in plain words:

> Find 10 landscapers in Shrewsbury, MA and tell me who's missing online booking.

The skill tells you the credit cost first and waits for your OK.

## Cost

About 8 credits per business found plus 1 per website checked.
10 businesses ≈ 90 credits.

## What it checks

| Gap | Why it matters to a small business |
|---|---|
| No online booking | Customers who don't want to call go elsewhere |
| Closes by 5 PM, phone + form only | Evening calls go to voicemail and often don't come back |
| Fewer than 25 Google reviews, or under 4.0 | Hurts local search ranking and trust |
| Facebook only, or no socials | Harder to find, fewer referral paths |
| Content 3+ years old | Signals the site isn't maintained |
| No website, or the domain no longer shows the business | Searchers can't reach them at all |

It also catches messy real-world data: Google listings that link to a different company's
website, expired domains that now show something else, and results that aren't really
the kind of business you asked for.

## Ground rules

- Public business info only. No personal contact lookups.
- The skill never sends anything. You decide who to contact and how.
- Write openers that help, not ones that criticize.
- Planning cold email? Follow CAN-SPAM (real address, clear opt-out).

## Ideas to extend it

- Check a second page per site (`/contact`) to catch booking widgets the homepage misses
- Push the CSV into a CRM (GoHighLevel, HubSpot) with a webhook
- Re-run monthly with Firecrawl `/monitor` to spot businesses that just launched a new site

## License

MIT. Use it, change it, sell services with it.

---

Made by Nick Boschetto, [Innovative Growth Solutions](https://igss.ai), Paxton, MA.
I teach small-business teams to use AI in one-day, hands-on classes.
