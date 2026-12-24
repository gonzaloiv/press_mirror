# Mastodon posts

Status: proposed, 2026-12-24

## Goal

Publish the daily stories to Mastodon as well as the current Buffer channels.
This needs little or no new code.

## Post text

Use the same text as the other Buffer posts once [real titles](real-titles.md) are
in place: the headline and its outlet, for example:

> "26 Bolivian miners trapped by El Niño floods rescued after two days
> underground" (The Guardian)
>
> 6 outlets in 5 countries covered this story. See how: [link]

## Posting through Buffer

Buffer's API can post to Mastodon ([Buffer docs][buffer-posts]), and
`pipeline/publish.py` already posts to any channel listed in
`BUFFER_CHANNEL_IDS`.

- [ ] Create the account on a server whose rules allow automated news accounts,
      and mark it as automated.
- [ ] Connect it in Buffer and add its channel ID to the GitHub secret.
- [ ] Check the Buffer plan: the free plan lists 3 channels and 10 scheduled
      posts per channel ([Buffer pricing][buffer-pricing]). We schedule 3 a day.
- [ ] Check the server's character limit against the longest post.
- [ ] Add image alt text; today's posts have none.
- [ ] Do a dry run (`BUFFER_DRY_RUN=1`), then one real post.

If Buffer's limits get in the way, post directly. Mastodon's own API supports
scheduled posts and a key that prevents duplicates
([Mastodon docs][mastodon-statuses]).

## Open decision

- Which Mastodon server?

[buffer-posts]: https://developers.buffer.com/guides/posts-and-scheduling.html
[buffer-pricing]: https://buffer.com/pricing
[mastodon-statuses]: https://docs.joinmastodon.org/methods/statuses/
