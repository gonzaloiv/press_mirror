# Coverage integrity

Status: proposed, 2026-12-24

## Goal

Never show a failed feed as a country that did not cover a story.

## Why

- The site works out which countries it tracks from the headlines of the day. If
  all of a country's feeds fail, the map shows it as "Not tracked", as if we never
  followed it.
- If only some of its feeds fail, the country can appear as "Not covered", which
  may be false.
- Failures are only written to the pipeline's log. Nobody sees them on the site.

From 24 November to 23 December, Hungary had no headlines on 8 of 30 days and
Portugal on 2. Each has a single feed.

## Design

The pipeline saves the result of each feed every day. The site then uses four
states:

| State | Meaning |
|---|---|
| Covered | An outlet we track published the story |
| Not covered | The feeds worked and none had the story |
| No data | The country's feeds failed that day |
| Not tracked | We have no outlets there |

If some of a country's feeds failed and none of the others had the story, show
"No data": we cannot know.

## Tasks

- [ ] Save `history/<date>/ingest.json` with each feed's result, number of
      articles and error.
- [ ] Take the list of tracked countries from `config/sources.json`.
- [ ] Add "No data" to the map, its legend and the story page.
- [ ] Show a short note when feeds failed, such as "No data today from Hungary".
- [ ] Older days have no saved results: treat a country with no headlines as "No
      data".
- [ ] Warn in the daily job when a feed fails several days in a row.
- [ ] Fix or replace the Telex.hu feed.

## Done when

A test day with a failed feed shows "No data" for that country, not "Not covered"
or "Not tracked".
