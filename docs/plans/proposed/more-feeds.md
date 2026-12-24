# More feeds per country

Status: proposed, 2026-12-24

## Goal

At least 3 outlets in each country, so that "not covered" means something and the
[country filter](country-filter.md) is useful.

## Where we are

42 feeds from 19 countries:

| Outlets | Countries |
|---|---|
| 1 | Belgium, Czechia, Estonia, Finland, Hungary, Ireland, Norway, Portugal, Sweden, Switzerland, Ukraine |
| 2 | Austria, Poland |
| 3 or more | France and Germany (6), Italy, Spain and the UK (4), the Netherlands (3) |

Reaching 3 everywhere takes 24 new feeds.

## How to choose

- A working public feed with general news, whose terms allow this use.
- Different owners and political leanings within a country. `sources.json`
  already records a leaning (`lean`).
- Each language area where it matters, such as Belgium and Switzerland.

## Tasks

- [ ] Start with the countries that have one outlet, beginning with Portugal,
      Switzerland, Ukraine and Ireland, which appear in the fewest stories.
- [ ] Test each feed for a week before adding it.
- [ ] Compare the stories chosen before and after: more outlets make it easier to
      reach the minimum of 6 outlets from 4 countries, so more stories may appear.
- [ ] Check how much longer the daily run takes.

Build [coverage integrity](coverage-integrity.md) first, so that new feeds that
fail are noticed.
