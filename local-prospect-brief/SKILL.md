---
name: local-prospect-brief
description: Build a short prospect brief of local small businesses (by business type and town) that shows where each one is losing leads or time, using Firecrawl's local business search and website scraping. Use when someone asks to find local businesses to pitch, research a town's service businesses, or check which local shops could use automation or AI help.
---

# Local Prospect Brief

Turn "HVAC companies in Worcester, MA" into a ranked list of real businesses, each with
the gaps their website shows (no online booking, no after-hours capture, thin reviews)
and one friendly, specific opening line.

## Inputs

Ask for anything missing, then confirm before spending credits:

- **business_type**: e.g. "HVAC contractors", "landscapers", "dental offices"
- **city** and **state** (two-letter or full name), country defaults to USA
- **count**: how many businesses, default 10, max 25

Tell the user the cost first: about 8 credits per business found plus 1 credit per
website checked (10 businesses ≈ 90 credits).

## Step 1: Find the businesses

Run the Alexandria capability `openmart` / `businesses/search`
(with `alexandria_library_read`, or `firecrawl_scrape` with an `alexandria` body):

```json
{
  "provider": "openmart",
  "capability": "businesses/search",
  "options": {
    "query": "<business_type>",
    "location": [{ "country": "USA", "state": "<state>", "city": "<city>" }],
    "limit": <count>
  }
}
```

From each row's `content`, keep: `store_name` (or `business_name`), `street_address`,
`city`, website, `google_rating`, `google_reviews_count`, `num_stores`,
`social_media_links`, `business_specialty`.

For the website, use the first non-empty of: `website_url`,
`from_sources.GOOGLE_MAP.raw_associated_website`, then `root_domain`. `website_url` is
often empty even when Google lists a site.

Drop rows with `match_score` 0 (fallbacks, not matches). Drop multi-location chains
(`num_stores` > 5) unless the user wants them. Drop names that are clearly not the asked-for
kind of business (a large industrial manufacturer in an "HVAC contractors" search, for
example) and say which ones you dropped.

## Step 2: Check each website

For every business with a website, run `firecrawl_scrape` with
`formats: ["summary", "links"]`. One page (the homepage) is enough.

Read these signals from the result:

| Signal | Where to look | Counts as a gap when |
|---|---|---|
| Online booking | `links` | No link to a scheduler (calendly, housecallpro, servicetitan, jobber, acuity, square appointments, a `/book` or `/schedule` page) |
| After-hours capture | `metadata.jsonLd` → `openingHoursSpecification` | Closes at or before 5 PM and the site has only a phone number and a contact form |
| Review volume | Step 1 `google_reviews_count`, `google_rating` | Fewer than 25 reviews, or rating under 4.0 |
| Social presence | Step 1 `social_media_links` | Facebook only, or nothing |
| Freshness | `metadata` (video `uploadDate`, copyright year, seasonal headline) | Content looks 3+ years old |
| No or broken website | Step 1 (all three website fields empty), or the domain no longer shows the business | Always a gap; say so plainly |

Before scoring, confirm the site belongs to the business: the name, phone or address
on the page should match the listing. Two things happen in real runs:

- **Domain now shows something else** (expired and reused, no contact info for the
  business): count it as "no or broken website" and say so plainly. This is often the
  most useful thing you can tell an owner.
- **Listing links to a different company's site**: note the mismatch and score against
  the company the site actually shows.

If the scrape fails, mark the website "wouldn't load" and don't score the website signals.
Commercial-only contractors (big projects, request-a-quote) don't need online booking:
mark booking "doesn't apply".

Do not guess. If a signal can't be read from what came back, write "not checked".

## Step 3: Score and write the brief

Score each business: 1 point per gap. Sort highest first.

Output, in this order:

1. **Summary line**: how many found, how many checked, credits used.
2. **Table**: Business · Town · Rating (reviews) · Gaps found · Score.
3. **Per business**, 3 short lines:
   - What they're good at (from the summary, in plain words)
   - The one gap that would matter most to them
   - One opening line: friendly, specific, no hype, no claims about results.
     Example: "Saw you close at 4. Curious what happens to the calls that come in at 7?"
4. **CSV block** with the same columns, ready to paste into a CRM.

## Rules

- Public business info only. Do not look up owners' personal emails or phone numbers.
- Never send messages, emails or DMs. This skill researches; a person decides who to contact.
- Keep the tone respectful. These are small businesses doing real work, and the brief is
  about what could help them, not what they're doing wrong.
- If someone plans cold email from this list, remind them about CAN-SPAM (real address,
  clear opt-out).
