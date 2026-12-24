# Recurring stories and trends

Status: proposed, 2026-12-24

## Goal

Show which stories keep coming back and how they develop, under short names such
as "SpaceX · Starship". This builds on idea 1, "Story timelines", in
[feature-proposals.md](../../feature-proposals.md).

## What the last 30 days show

Tested on 149 stories from 2026-11-25 to 2026-12-24.

**Keywords alone are too broad.** The most frequent are "trump" (15 days), "dead"
(11), "ukraine" (10), "russia" (8) and "attack" (8). Names of organisations work
better: "spacex" appears on 7 days, but covers both the Starship flights and
Starlink in Ukraine.

**Similarity finds real stories.** Linking stories up to 3 days apart whose
headlines are similar on average, with a minimum of 0.8, gives 22 recurring
stories that cover 52 of the 149. Examples:

| Name | Days | Development |
|---|---|---|
| SpaceX · Starship | 21, 22, 23 Dec | Launch postponed; booster caught; both stages caught |
| Trump · Epstein | 17, 18, 19 Dec | Veto; Senate vote; veto fails in Congress |
| Cuba · Trump | 20, 21, 24 Dec | Warning; reply to threats; talk of US military action |

**The limit matters.** At 0.6 or 0.7, a war or a person joins separate events
into one long chain: at 0.7, an 8-day chain runs from a G20 invitation to an
explosion in Serbia. At 0.8 there is still a loose 4-day Trump and Putin chain.

## Design

Two levels, each with its own method:

1. **Recurring story:** the same event developing, found by similarity.
2. **Topic:** a name that returns across different stories, such as SpaceX, found
   by keywords. Only people, organisations and places count, not words like
   "dead" or "attack".

Start with level 1. Add topics later, if level 1 proves useful.

**Naming:** the two or three keywords shared by most days of the story. No
generated sentence.

**On the homepage:**

- A line in the story's section: "Day 3 · 21, 22, 23 Dec", with links to those
  days.
- Later, a short "Still in the news" strip at the top, with the number of days
  and how many outlets covered it each day.

"Trend" should mean coverage by the outlets we track, not popularity.

## Tasks

- [ ] Save the average headline vector of each story with its day.
      `data/embeddings.npz` is overwritten on every run.
- [ ] Compare each new story with those of the previous 3 days, and give it the
      same story ID when it matches.
- [ ] Compare with the story's most recent days, not any earlier one, to avoid
      long chains.
- [ ] Check all links from the last 30 days by hand and choose the limit from
      that.
- [ ] Build the names from shared keywords and review them.
- [ ] Fill in story IDs for older days with a one-time script.
- [ ] Show the "Day 3" line in the [new homepage](one-page-homepage.md).

## Risks

- A wrong link claims that two events are the same story. Prefer missing a link.
- A failed feed can look like fading interest. Coverage counts per day should
  wait for idea 2, "Coverage integrity", in the feature proposals.
- Keywords are translated by the local model and are sometimes wrong, which would
  show in the names.

## Open decisions

- Should a story still count as recurring after a gap of several days?
- Are topics needed as well as recurring stories?
