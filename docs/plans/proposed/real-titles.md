# Real titles

Status: next to build, 2026-12-24

## Goal

Replace the generated title of every story with a real headline from one of its
outlets, always with the outlet and country. This works with the current cards,
so it does not wait for the [new homepage](one-page-homepage.md).

## Why

Generated titles can be wrong, and a larger model only partly fixes that (see
[title-quality.md](../done/title-quality.md)).

## How the title is chosen

Decided on 2026-12-24: the closest English headline. "Closest" means the most
similar to all the others in the story, which the pipeline already calculates.

1. Skip live blogs, podcasts, videos and opinion pieces when there is another
   choice.
2. Take the closest English headline.
3. If there is none, take the closest headline in any language and mark its
   language. The English keywords say what the story is about.
4. Never edit or shorten the headline.

### What the test showed

On the 149 stories of the last 30 days:

- 95 stories (64%) have a headline from an English-language outlet. Those
  outlets, mostly British, will lead about 6 in 10 stories.
- The closest headline in any language was in English in only 5 stories.
- 12 of those closest headlines had more than 16 words, and 6 were live blogs or
  similar formats.
- A headline can be out of date: for the Pakistan bombing, the closest English
  one says 19 dead while most outlets say 27.

### Options not chosen

- **Closest headline in any language:** most leads would not be in English.
- **The same, with an automatic translation:** readable, but can be wrong. Worth
  another look if British outlets lead too often.
- **No lead headline:** favours no outlet, but is harder to scan.

## Tasks

- [x] Know the language of each feed: `lang` is already in `config/sources.json`.
- [ ] Save the chosen headline in `clusters.json` with its outlet, country,
      language and link.
- [ ] Decide which stories to show without the title check. Today, a story whose
      generated title is rejected is dropped, which also removes some groups that
      mix several events.
- [ ] Show the real title, outlet and country on the map images, the story page
      and the browser tab. Check headlines of more than 16 words.
- [ ] Use it in the Buffer posts instead of "How Europe covered {title}".
- [ ] Older days: use the first English headline, then the first headline, and
      leave the saved files and images as they are.
- [ ] Remove the title generation code and its tests. Keep the keyword
      translation, which uses the same model.
- [ ] Update the README and the About page.
- [ ] Run the pipeline and check every title of the day.

## Done when

No generated sentence is shown as a story's title on the site, in new images or
in new posts.
