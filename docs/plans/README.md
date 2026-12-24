# Backlog

Features in priority order. To change the priority, move the row.

| # | Feature | Why here | Size | Plan |
|---|---|---|---|---|
| 1 | Real titles | Removes wrong titles; the homepage and posts need it | M | [real-titles.md](proposed/real-titles.md) |
| 2 | One-page homepage | Shows every headline without a click; gives the page real text | M | [one-page-homepage.md](proposed/one-page-homepage.md) |
| 3 | Coverage integrity | A failed feed must not look like "not covered"; needed for reliable day-to-day counts | S-M | [coverage-integrity.md](proposed/coverage-integrity.md) |
| 4 | Recurring stories | Shows how a story develops; appears in the new homepage | L | [recurring-stories.md](proposed/recurring-stories.md) |
| 5 | More feeds per country | Most countries have one or two outlets; needed for the country filter | M | [more-feeds.md](proposed/more-feeds.md) |
| 6 | Country filter | The day as seen from one country; needs the new homepage and more feeds | S-M | [country-filter.md](proposed/country-filter.md) |
| 7 | Mastodon posts | Little code; could move up at any time after 1 | S | [mastodon-posts.md](proposed/mastodon-posts.md) |

Sizes are rough: S is small, M is medium, L is large.

### Mid-term direction

- [Worldwide sources](proposed/worldwide-sources.md): find what is missing from
  the news, country by country. Not scheduled, and it may change.

## How this folder works

One file per feature, in a folder that shows its state. A feature gets its own
file when we start designing it.

- `proposed/`: being designed or waiting to start
- `in-progress/`: being built (create the folder when needed)
- `done/`: finished or closed

Ideas for the content of social posts are in
[social-content-playbook.md](../social-content-playbook.md).

## Done

- [Title quality](done/title-quality.md): no more cut titles; larger model tested
