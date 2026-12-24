# Country filter

Status: proposed, 2026-12-24

## Goal

Let a reader pick a country and see the day from its press: which stories its
outlets covered and how they told them. It filters by the country of the outlet,
not by where the story happens.

## What the data shows

The last 30 days have 149 stories, about 5 a day.

| Country | Outlets | Stories covered | Days with none |
|---|---|---|---|
| Germany | 6 | 120 | 1 of 30 |
| Netherlands | 3 | 106 | 0 |
| France | 6 | 98 | 0 |
| Poland | 2 | 23 | 13 |
| Switzerland | 1 | 10 | 22 |
| Portugal | 1 | 6 | 25 |

Hiding stories works for Germany, but would leave an empty page on most days for
Portugal. Of the 19 countries, 13 have only one or two outlets, so the filter needs more
feeds first.

## Design

In the [one-page homepage](one-page-homepage.md):

- A country list at the top, with the number of stories each one covered today.
- Choosing a country moves its stories to the top, with that country's headlines
  first in each section.
- The other stories stay below under "Not covered by the outlets we track in
  Portugal". That gap is part of what the site shows.
- The choice is kept in the address (`?country=PT`), so it can be shared, and
  stays when moving to another day.

Later: stories that matter in only one country. Today a story needs at least 6
outlets from 4 countries, so national news never appears.

## Tasks

- [ ] Add [more feeds](more-feeds.md) until each country in the list has at least 3 outlets, or leave the
      country out of the list.
- [ ] Build it after the one-page homepage: it needs the headlines on the page.
- [ ] Count stories by country and add the list.
- [ ] Reorder the sections and headlines for the chosen country.
- [ ] Keep the country when changing day.
- [ ] Make it work with a keyboard and on phones.
- [ ] Show "no data" instead of "not covered" when a country's feeds failed. This
      needs coverage integrity ([plan](coverage-integrity.md)).

## Open decision

- One country at a time, or several to compare? Suggested: one at first.
