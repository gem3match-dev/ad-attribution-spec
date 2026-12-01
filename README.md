# Ad attribution pipeline: re-pull windows and upsert keys

One page. Written for whoever builds this, not for a manager.

Why it exists: every one of these four platforms revises numbers for a past date
after the date has closed. If the pipeline writes each day once and never looks
back, those revisions never arrive, and CPL / ROAS drift away from what the
platform's own dashboard shows. Nobody notices for weeks. Then a client compares
two screens and the whole report loses credibility.

The fix is two settings: re-pull a rolling window, and upsert on a stable key
instead of inserting.

---

## The two settings that matter

**1. Re-pull window** - how far back every scheduled run must re-fetch, not just
yesterday.

**2. Upsert key** - the columns that identify one row, so a re-fetched day
overwrites instead of duplicating.

Everything else (auth, pagination, field mapping) is ordinary engineering. These two
are the ones that get skipped.

---

## Meta (Facebook / Instagram)

```
re-pull window   28 days
upsert key       account_id, campaign_id, adset_id, ad_id, date, attribution_setting
latency          not stated in the docs page read this session; the attribution
                 window is the governing number, and 28 days is the standard maximum
```

Notes worth passing on:

- Attribution setting belongs in the key. The same ad can report different conversion
  counts under a 1-day-click / 7-day-click view and a 7-day-click / 1-day-view view.
  If `attribution_setting` is not in the key, those two rows overwrite each other and
  the number silently halves or doubles.
- Spend is in the ad account currency. If clients span currencies, store the currency
  and the fx rate per row; converting at report time gives a different total every
  run and nobody can reconcile it.

## TikTok

```
re-pull window   48 hours minimum, 7 days if UV / reach metrics are used
upsert key       advertiser_id, campaign_id, adgroup_id, ad_id, stat_date
latency          day-level 48 hours; hour-level 16 hours; minute-level ~30 minutes
```

This is the best-documented of the four, and the numbers are from TikTok's own data
latency page:

- Day-level data, including `tax_spend` in Business Center reports: **48 hours**
  latency.
- Hour-level data - unique visitor metrics, `cash_spend`, `voucher_spend`, and all
  data when breaking down by `ad_type`, asset dimensions or `search_terms`:
  **16 hours** latency.
- Minute-level (real-time) data: about **30 minutes**, but TikTok states it can
  reach or exceed **2 hours** in extreme cases.
- Real-time data gets "minor modifications" and **"a data fix script is executed
  every day at 12:00 (UTC+0)"**.

That last line is the practical one: if you pull before 12:00 UTC you are reading
pre-fix numbers. Schedule the daily run after it.

Two further traps:

- **Rate limit is per advertiser, not per app.** With several clients under one
  developer app, a shared token throttles mid-run. The workflow needs backoff and a
  resume point, not a `continue on error` that silently drops the day.
- Reach and frequency are deduplicated metrics. They cannot be summed across days -
  adding Monday's reach to Tuesday's double-counts anyone who saw both. Any "total
  reach" column has to be computed by the platform, not by the pipeline.

## LinkedIn Ads

```
re-pull window   7 days
upsert key       account_id, campaign_id, creative_id, date, pivot
latency          no latency figure could be read from the official reporting page
                 in this session; treat the first 7 days after a date closes as
                 provisional
```

Notes:

- LinkedIn reports are pivot-based. The same campaign produces different rows
  depending on whether the pivot is by campaign, by creative, or by member company.
  `pivot` must be in the key or the pivots overwrite each other.
- Spend arrives in the account currency with no conversion performed. Same rule as
  Meta: store currency and rate per row.
- The reporting API version in use expires on a published schedule (the 202601
  version sunsets 2027-01-15). Pin the version in config and put the sunset date in
  the runbook, or the pipeline stops one morning with no code change.

## YouTube (Google Ads + Analytics)

```
re-pull window   7 days
upsert key       channel_id or customer_id, campaign_id, video_id, date
latency          "analytics data is not real-time. Data processing typically
                 introduces a latency" (Google's data model page, read this session)
```

Notes:

- Cost data lives on the Google Ads side; view and engagement data lives in YouTube
  Analytics. They are two different APIs with two different property sets and two
  different date boundaries. Joining them on date alone will not reconcile; join on
  date plus video or campaign.
- Google Ads reports "cost" for the account currency and also exposes a
  customer-level currency code; convert once, at write time.
- YouTube Analytics is not real-time and its data settles over roughly a day. Do not
  run the dashboard off "today".

---

## The table to hand over

| platform | re-pull | upsert key | why |
|---|---|---|---|
| Meta | 28 days | account, campaign, adset, ad, date, attribution_setting | attribution window restates conversions for up to 28 days |
| TikTok | 48 h (7 d if UV) | advertiser, campaign, adgroup, ad, stat_date | day-level latency is 48 h; fix script runs 12:00 UTC |
| LinkedIn | 7 days | account, campaign, creative, date, pivot | pivot changes the row set; version sunsets on a date |
| YouTube | 7 days | channel/customer, campaign, video, date | analytics is not real-time; cost and views are separate APIs |

## The three checks that prove it works

1. **Row count reconciliation.** After each run, compare the rows written for a date
   against the platform's own reported total for that date. Disagreement means the
   pull was partial, and a partial pull is the failure that looks like success.
2. **Re-run produces no new rows.** Run the same date twice; the second run must
   update zero rows and insert zero. If it inserts, the upsert key is wrong.
3. **A revised figure overwrites.** Take a date, change a stored spend value, re-run,
   and confirm the platform's value returns. If the old value survives, the write is
   append-only somewhere in the chain.

## What this document does not cover

- Auth flows, token refresh, and secret storage.
- Field-by-field mapping into your warehouse schema.
- Backfilling history: that is one large paged pull per platform, using the same
  upsert keys, with the platform's own total as the reconciliation target.

I have not run this against a live ad account - I do not have one. The windows and
keys above are from the platform documentation and the failure modes are the ones
that show up in pipelines of this shape. Treat the first week as a check against the
platform's own dashboard, and if a number disagrees, the upsert key is the first
place to look.

---

Sources read while writing this:

- TikTok, *Data latency for reports* -
  https://business-api.tiktok.com/portal/docs/data-latency-for-reports/v1.3
- Google, *YouTube Analytics API data model* -
  https://developers.google.com/youtube/analytics/data_model
- LinkedIn, *Ads reporting* -
  https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/ads-reporting
- Meta, *Marketing API insights best practices* -
  https://developers.facebook.com/docs/marketing-api/insights/best-practices

---

Related: a runnable demo of the same failure class in a different setting - a
missed-call follow-up that cannot double-text a customer, queues a failed send instead
of losing it, and repairs the queue on replay:

**[missed-call-followup-demo](https://github.com/gem3match-dev/missed-call-followup-demo)**
