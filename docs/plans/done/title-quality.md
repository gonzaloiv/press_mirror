# Title quality plan

Started and closed: 2026-12-24. Generated titles were improved but are still
not reliable, so real headlines will replace them.

Generated titles fail in two ways, and each needs its own fix:

- **Cropped titles.** The code cut any title longer than 9 words. This affected
  78 of the 345 model-written titles up to 2026-12-24 (23%), for example
  "SpaceX limits Starlink internet in Ukraine due to drone".
- **Wrong meaning.** "French presidential elections postponed by a week due"
  is also false: the sources say the election was brought *forward* a week.
  The review only compares words, so it cannot catch a reversed meaning.

## Step 1: stop cropping titles

Status: done and run through the full pipeline on 2026-12-24. Not committed.

- [x] Ask for 9 words, but accept a complete title of up to 14.
- [x] Send a longer title back to the model to be shortened, never cut it.
- [x] Reject a title that is still too long (`too_long`).
- [x] When falling back to a publisher headline, skip those over 14 words
      instead of cutting them.
- [x] Reject titles ending in "due".
- [x] Raise the model's output limit from 32 to 64 tokens.
- [x] Check a 13-word title on its map image: it fits on two lines.
- [x] Run the full pipeline once and review the day's titles: 6 stories, none cut.
- [x] Match word forms ("doctors" with "doctor") when checking a title against
      its sources, so fewer good titles are rejected. It rejects none of the 345
      past titles that the old check accepted.

## Step 2: Qwen3-4B, clearly better but still makes meaning errors

Qwen3-4B was compared with the current Qwen2.5-1.5B-Instruct on the same 24
stories from 22-24 December. These are the stories where the difference matters:

| Story | Qwen2.5-1.5B (current) | Qwen3-4B |
|---|---|---|
| French election, brought forward a week | ...postponed due to May Day protests (wrong) | ...postponed a week due to labor day protests (wrong) |
| Starlink in Ukraine, morning | SpaceX limits Starlink internet in Ukraine due to drone issues | SpaceX lifts Starlink speed limits in Ukraine after drone concerns (misleading: most sources report the limits) |
| Crimea bridge | Russia targets Ukrainian railway bridge after Crimea attack (wrong) | Ukraine attacks Crimea bridge again (right) |
| Red Cross building | No usable title; the published one said Trump bought it from the Red Cross (wrong) | Trump's foundation buys Red Cross building near White House for fraction of price (right) |
| Iran and Kuwait | Iran accuses US of airstrike in Kuwait, four killed in Iraq attack (wrong) | Iran claims attack on Kuwait base, four killed in Iraq strike (right) |

- **Usable titles:** 24 of 24 with Qwen3-4B, 23 of 24 with the current model.
- **Memory:** 8.4 GB at peak, against 3.7 GB.
- **Download:** about 8 GB for the daily job. Not tested on a GitHub runner.

It fixes three wrong titles, but fails the test set beforehand (the French
election). Not adopted for now. It is the best free option if the site keeps
generated titles or keywords; the daily job's model cache key (`hf-models-v1`)
must then change too.

## Tried and not used

- **A word list for reversed dates.** It fixed the French title, but every new
  kind of mistake would need another rule.
- **Translating the headlines first.** The small model invents content.
- **Comparing meaning with the embedding model.** It scores false titles as high
  as correct ones.

## Next

Stop depending on generated titles: see
[real-titles.md](../proposed/real-titles.md). If generated titles are ever needed
again, test a hosted model on these same stories first.
