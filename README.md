# Türkiye Trend Radar · Merak Radarı

[![Daily radar](https://github.com/NyksNightBender/trend-radar/actions/workflows/daily.yml/badge.svg)](https://github.com/NyksNightBender/trend-radar/actions/workflows/daily.yml)
[![CI](https://github.com/NyksNightBender/trend-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/NyksNightBender/trend-radar/actions/workflows/ci.yml)

**What did Türkiye suddenly look up yesterday?** Every morning this pipeline scans the 1,000 most-read pages on Turkish Wikipedia, compares each one with its own normal traffic, and publishes the pages that jumped far above it.

**Live site: [nyksnightbender.github.io/trend-radar](https://nyksnightbender.github.io/trend-radar/)** (in Turkish, with an archive and an RSS feed)

<!-- TODAY:START -->
**Biggest jumps on Turkish Wikipedia, 20 December 2026** ([full list](https://nyksnightbender.github.io/trend-radar/))

| # | Page | Views | Usual | Jump |
| ---: | --- | ---: | ---: | ---: |
| 1 | [Ekim 2011 Van depremi](https://tr.wikipedia.org/wiki/Ekim_2011_Van_depremi) · Türkiye'nin Van şehrinde gerçekleşmiş bir deprem | 13,000 | ~110 | 117.6× |
| 2 | [M12 (İstanbul Metrosu)](https://tr.wikipedia.org/wiki/M12_%28%C4%B0stanbul_Metrosu%29) · İstanbul Metrosu hattı | 11,850 | ~638 | 18.6× |
| 3 | [Mete Atatüre](https://tr.wikipedia.org/wiki/Mete_Atat%C3%BCre) · Türk fizik profesörü | 7,278 | ~24 | 145.6× |
| 4 | [Maraş Katliamı](https://tr.wikipedia.org/wiki/Mara%C5%9F_Katliam%C4%B1) · Aralık 1978'de K.Maraş'ta Alevilere ve solculara yönelik katliam | 5,253 | ~144 | 36.4× |
| 5 | [Zodiac (seri katil)](https://tr.wikipedia.org/wiki/Zodiac_%28seri_katil%29) · Kuzey Kaliforniya'da 1968 ve 1969 yılları arasında en az yedi kişiyi öldüren ve şifreli mesajlar göndermesiyle tanınan seri katil | 5,158 | ~60 | 86.7× |
<!-- TODAY:END -->

## Why

Lists of the most popular pages are dull: Atatürk, Türkiye and Google top them every single day. The interesting signal is the *change*. A page that is normally read 400 times a day and suddenly gets 60,000 views means something happened: a match, a death, an earthquake, a series finale.

Finding those days is an anomaly detection problem. It is the same problem I work on in my TÜBİTAK 2209-A research on abnormal water consumption, applied here to about a thousand live time series a day.

## How it works

```mermaid
flowchart LR
  A[Wikimedia top 1,000<br/>for yesterday] --> B[Screen with a censored<br/>baseline from stored lists]
  B --> C[Exact 42-day history<br/>for the 40 best candidates]
  C --> D[Robust z-score and ratio<br/>against the 28-day median]
  D --> E[Automated-traffic filter<br/>desktop share, lockstep]
  E --> F[Wikipedia summaries]
  F --> G[(data/days/*.json)]
  G --> H[Static site and RSS<br/>on GitHub Pages]
```

1. **Normal traffic** is the median of the page's previous 28 days. The median ignores the odd extreme day, unlike the mean.
2. **A spike** needs at least 2,000 views, at least 3 times the usual level, and a robust z-score of at least 5, where `z = (views − median) / (1.4826 · MAD)` and MAD is the median absolute deviation. Spikes are ranked by views above normal.
3. **Two passes keep the API load small.** Screening uses only the stored daily top lists. A page missing from a day's list had fewer views than that list's cutoff, so the cutoff is used as a right-censored upper bound. The baseline can then only be overestimated, which means screening never inflates a spike. Only the 40 strongest candidates get their exact history. That is about 45 requests a day instead of about 1,000.
4. **Automated-traffic filter.** Some bot traffic slips past Wikimedia's own filter. Two signs give it away:
   - *Desktop share.* Leaked bot traffic is overwhelmingly desktop, while real interest from Türkiye is mostly mobile. Spikes with less than 20% mobile views are set aside.
   - *Lockstep.* People don't spread themselves evenly over unrelated pages. When four or more pages gain the same number of extra views on the same day, to within 3%, one automated source is hitting them all. On 6 November 2026, for example, Tarih, Coğrafya, Sanat, Bilim, Teknoloji and İstanbul each gained about 5,900 views; the lockstep check removes that group.

   Removed pages are still listed at the bottom of each day.
5. Pages that are not articles (main page, search, categories) and adult content are left out.

**Schedule.** The workflow runs four times a day (00:37, 06:37, 12:37 and 18:37 UTC). The first run after Wikimedia publishes yesterday's data does the work and commits it; later runs see the day is done and stop.

**Catching up.** Every run fills in any of the last 7 days (yesterday and the six days before it) that has no data yet, so a missed run or a Wikimedia delay of up to a week heals on its own. A longer gap needs a backfill: `trend-radar fetch --backfill 30` looks back 30 days instead of 7, or run the workflow by hand from the Actions tab with a backfill value. A backfill only ever widens the window. The 7 is `catch_up_days` in [`config.py`](src/trend_radar/config.py).

## Data

| Path | What |
| --- | --- |
| `data/top/YYYY/YYYY-MM-DD.csv` | The raw daily top list: `rank, article, views` |
| `data/days/YYYY/YYYY-MM-DD.json` | The day's spikes with views, usual level, ratio, z-score, mobile share, summary and a 42-day history, plus suspected bots |
| [`api/latest.json`](https://nyksnightbender.github.io/trend-radar/api/latest.json) | The latest day, served by the site |

## Run it locally

```bash
uv sync
uv run trend-radar fetch                 # analyse any of the last 7 days (UTC) still missing
uv run trend-radar fetch --backfill 30   # look back 30 days instead of 7
uv run trend-radar site                  # render the site into _site/
uv run pytest && uv run ruff check . && uv run mypy
```

Python 3.13, [uv](https://docs.astral.sh/uv/), httpx and Jinja2. The tests run the whole pipeline against a synthetic Wikipedia, so they need no network.

## Credits

Pageview data: Wikimedia Foundation, CC0. Article summaries: Wikipedia contributors, CC BY-SA 4.0. Code: MIT.
