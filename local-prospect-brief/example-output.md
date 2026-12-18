# Example: HVAC contractors in Worcester, MA

Real run, December 18, 2026. Business names are removed for this public example; the
skill shows them in your own runs.

**10 found · 1 dropped (large industrial firm, not a local HVAC shop) · 9 kept ·
6 websites checked, 1 wouldn't load, 3 have no website · about 87 credits at list price**

| # | Business | Rating (reviews) | Gaps found | Score |
|---|---|---|---|---|
| 1 | Company A (since 1983) | 4.4 (14) | No online booking · closes 4 PM, phone + form only · under 25 reviews · Facebook only · homepage video from 2019 | 5 |
| 2 | Company B (since 2000) | 4.0 (8) | No online booking · under 25 reviews · no socials · site on a free website-builder address | 3 |
| 3 | Company C | 1.0 (2) | Domain now shows an unrelated site with no contact info for the business · low rating · Facebook only | 3 |
| 4 | Company D | 5.0 (22) | No website · under 25 reviews · no socials | 3 |
| 5 | Company E | 5.0 (3) | No website · under 25 reviews · no socials | 3 |
| 6 | Company F (20+ years) | 4.6 (221) | No online booking · closes 4 PM, phone + form only · Facebook only | 3 |
| 7 | Company G | none (0) | No reviews · no socials · website wouldn't load | 2+ |
| 8 | Company H (commercial) | 4.0 (22) | Google listing name doesn't match its website · under 25 reviews · no socials · booking doesn't apply | 2 |
| 9 | Company I | 4.8 (82) | No online booking (open 24/7, call or text, Instagram) | 1 |

**Patterns across the 9:**
- None of the 6 working websites links to online booking.
- 3 have no website at all, and 1 more has a domain that no longer shows the business.
- 6 of 9 have fewer than 25 Google reviews.
- 2 close at 4 PM with only a phone number and a contact form.

## Sample notes

**Company A** (5)
- Good at: 40+ years in business, free estimates, 1-year parts and labor warranty.
- Biggest gap: closes at 4 PM with only a phone number and a contact form.
- Opener: "Saw you've been at it since '83. Curious what happens to the calls that come in after 4?"

**Company C** (3)
- Biggest gap: their domain now shows a different site, so searchers can't reach them.
- Opener: "Quick heads-up, not a pitch: your web address is showing a different site right now. Not sure if you knew."

**Company F** (3)
- Good at: 221 Google reviews at 4.6, financing offered.
- Opener: "221 reviews is a lot of happy customers. Have you thought about letting them book a tune-up online?"

## CSV (excerpt)

```csv
business,google_rating,google_reviews,no_booking,after_hours_gap,low_reviews,socials_thin,stale_content,no_or_broken_website,score
Company A,4.4,14,1,1,1,1,1,0,5
Company C,1.0,2,,,1,1,,1,3
Company F,4.6,221,1,1,0,1,0,0,3
Company I,4.8,82,1,0,0,0,,0,1
```
