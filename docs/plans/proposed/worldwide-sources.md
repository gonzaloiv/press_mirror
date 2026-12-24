# Worldwide sources

Status: mid-term direction, 2026-12-24. Not scheduled, and it may change.

## Goal

Show what is missing from the news, not only what is there: which stories a
country's press does not tell, while others do. This matters most where the press
is censored, as in Cambodia, so it needs sources from all over the world.

## Where we are

- 42 feeds from 19 countries, all European.
- Partly ready: country names and map positions exist for Australia, Brazil,
  Canada, China, India, Japan, Mexico, Qatar and the United States, and the map
  can zoom out to the world.
- Tied to Europe: the About page ("We show a European view"), the post text ("How
  Europe covered...") and the map colours.

## Direction

Stories are chosen by coverage anywhere, not only in Europe. The site stops being
"what Europe is talking about" and becomes "who is telling this story, and who is
not".

An intermediate step is possible: keep choosing stories by European coverage, and
add other outlets as a comparison.

## What a gap can and cannot say

"No outlet we track covered this" can have many causes: censorship, little
interest, a different time zone, a failed feed, or too few outlets. The site
should show the gap and never claim the reason. To make gaps meaningful:

- **Several outlets per country**, with their ownership shown: state, private or
  independent.
- **Independent and exile media** next to the official press. The difference
  between them says more than silence alone.
- **Stories about the country itself.** The clearest gap is a story about a
  country that the world covers and its own press does not. This needs to know
  where a story happens, which the pipeline does not do today.
- **Several days of data**, because a story can arrive late.

## Tasks

- [ ] Choose outlets. For each: a working feed, terms that allow this use, and its
      ownership.
- [ ] Try them locally for a week without showing them.
- [ ] Check that grouping still works with new languages, such as Japanese, Hindi
      or Arabic, and with more headlines.
- [ ] Set new rules for choosing stories, so that a few large American outlets do
      not decide the selection. For example, require several regions.
- [ ] Review how [real titles](real-titles.md) are chosen; otherwise American
      outlets would lead many stories.
- [ ] Add regions to the map, the headline list and the
      [country filter](country-filter.md).
- [ ] Take time zones into account: the daily run is in the European morning.
- [ ] Update the About page and the post text.
- [ ] Measure the longer daily run.

## Risks

- More feeds means more silent failures. Build
  [coverage integrity](coverage-integrity.md) first.
- One outlet does not represent a country. Say "outlets we track".
