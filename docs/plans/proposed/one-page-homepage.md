# One-page homepage with original headlines

Status: proposed, 2026-12-24

## Goal

Show the whole day on one page. Each story is a full-width section led by a real
headline from an outlet, followed by how the other outlets told it. Readers no
longer need to open a card.

## Why

- Days are small. Over the last 30 days there were 2 to 7 stories a day (median
  5), with a median of 8 articles per story and a maximum of 26.
- The original headlines are the interesting part, and today they are one click
  away.
- The homepage is images only, so search engines and screen readers get no story
  text (see [feature-proposals.md](../../feature-proposals.md)).

## Story section

1. English keywords (`terms`), number of outlets and countries.
2. Lead headline: quoted, with outlet and country, linked to the article.
3. Coverage map beside the text; below it on phones.
4. All other headlines in their original language, grouped by country. Show
   about 8, with the rest behind "show all".

The lead headline comes from [real titles](real-titles.md), which is built first.

## Tasks

- [ ] Reuse the detail page's country grouping in `web_app/server.py` for every
      story on the homepage.
- [ ] Replace the image grid in `web_app/templates/home.html` with the sections.
- [ ] Draw the maps. Start with one lightweight map image per story, without the
      title in it; use live maps only if they stay fast with 7 on a page.
- [ ] Give each section an anchor (`/#story-5`) and each map useful alt text.
- [ ] Mark each headline's language (`lang`) for screen readers and browser
      translation.
- [ ] Keep `/map/<id>?date=` pages working: published posts link to them.
- [ ] Check phone and desktop layouts on a day with 7 stories and on a story with
      26 outlets.
- [ ] Update the README and the About page, which describe cards and labels.

## Open decisions

- **Keywords:** the local model still translates them, sometimes badly ("fly" in
  the Iran story). Suggested: keep them at first and review after a week.

## Done when

- A reader can see every story, headline and map of the day without leaving the
  page.
- Old links and older days still work.
