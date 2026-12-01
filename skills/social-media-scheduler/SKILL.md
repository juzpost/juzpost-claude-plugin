---
name: social-media-scheduler
description: Draft, schedule and publish social media posts to YouTube, Instagram, Facebook, TikTok, X, LinkedIn, Pinterest, Bluesky, Threads, Tumblr and WordPress with JuzPost, confirming with the user before anything is published. Also reviews the queue, explains and retries failed posts, edits, reschedules or unschedules posts, reads analytics and best posting times, checks accounts, and makes connect links for someone else to connect their accounts.
---

# Scheduling posts with JuzPost

The user's explicit instructions take priority over this skill. Never schedule, publish or delete without the user's go-ahead in this conversation.

If the JuzPost tools are missing or signed out, follow the `setup` skill first. Do not bring up plans or prices; if a tool refuses with an access message, pass it on as it is.

## Schedule a post

1. **Check the connection.** Call `get_context` for the workspace, its timezone and default posting times, and `blocked[]`. If posting is blocked, pass the message on before collecting any post details.
2. **Pick the accounts.** Call `list_accounts` for account ids, platforms, usernames and health. If the user names a group ("my brand accounts"), call `list_groups`. Skip accounts with `health.status` `needs_reconnect` and say which ones. If there are no accounts, say they are connected at https://www.juzpost.com/dashboard/accounts.
3. **Get the brief.** Ask for anything missing:
   - `type`: `text`, `image`, `video` or `blog` (a WordPress blog post). Never guess it; ask if the user hasn't said.
   - `content` (the caption), and `title` where the platform has one (YouTube, Pinterest, and every blog post).
   - Media, if the type needs it.
   - The time, read in the workspace timezone, or "now".
4. **Check the fit.** For captions, titles or media near a limit, call `get_platform_limits` for the platforms involved.
5. **Platform choices.** For Bluesky images or video, ask for alt text for each file and whether a content warning is needed (`bluesky`: `alt_text`, `labels`).
6. **Attach media.**
   - A file the user attached in chat or has on their device, on claude.ai, Claude Desktop or the mobile app: `upload_file`. It shows an upload card where the user picks the files; you cannot read their attachment yourself, so never pass its path anywhere. When the card says Uploaded and the user sends a message, the `media_key` of each file is in your context.
   - A public link: `upload_media` with `url`, keep the `media_key`. A public link can also go straight into `media_urls`.
   - A local file or any video in Claude Code: `create_upload_url`, then PUT the original bytes, unchanged, to `upload_url` with the returned header. Keep the `media_key`.
7. **Confirm.** Before showing the posts, call `check_posts` with the same `posts` list `schedule_post` will get (media as `media_keys`). It writes nothing and returns, per item, the problems `schedule_post` would refuse with, warnings and suggested fixes: fix each problem, and mention the warnings. Then show the caption, media, each account (platform and username), any per-account differences, and the time in the workspace timezone. For several posts, show them all and get one go-ahead. Wait for the user to agree.
8. **Schedule.** One `schedule_post` call creates and schedules every confirmed post: `posts` is a list with one item per post. Each item has `type`, `content`, `title` if needed, `media_keys` or `media_urls`, `account_ids`, either `publish_at` (ISO 8601 UTC, at least 10 minutes ahead) or `publish_now: true`, and its own `idempotency_key`, so resending the same list never makes a second post. Any problem with any new post refuses the whole call before anything is created: fix the item the error names and send the list again.
   - Facebook text post with a link: set `platform_settings.facebook.link` to it (ask which one if there are several) and tell the user Facebook will show a preview card.
   - Different text per account: `account_overrides` keyed by account id (`title`, `description`, `hashtags`); one text for every account of a platform: `channel_overrides` keyed by platform id.
   - Different media or cover per account: `media_by_account`, `cover_by_account`.
   - Different time per account: `publish_at_overrides` keyed by account id.
   - Platform settings: every platform's settings are in `schedule_post`'s schema, keyed by account. Read each field's description (required / account default / optional). Ask the user only for required ones; leave account defaults alone unless asked. Use `list_options` for Pinterest boards, WordPress post types, TikTok locations, TikTok music and YouTube playlists.
   - All of these go inside each item.
9. **Report.** The result has one row per post with its `post_id`, `preview_url` and time, and its text is a table with columns #, Accounts, Publishes and Preview. Show that table to the user as it is. Otherwise refer to a post by its caption or title and to accounts by platform and username, not by id.

To save a draft without scheduling, use `create_post` with the same fields, and schedule it later with `schedule_post` and one item holding only its `post_id` and the time (`publish_at` or `publish_now: true`), as `{ posts: [{ post_id, publish_at }] }`. It schedules the draft as it was saved. To change the draft first, use `update_post`.

## Existing posts

- `list_posts` filters by `status` (`draft`, `scheduled`, `published`, `failed`), `accountId`, and `from`/`to`; `sort: "scheduledFor"` orders by publish time.
- `update_post` edits a draft or a scheduled post. `publish_at` on a scheduled post moves it to a new time. A scheduled post can no longer be edited from 10 minutes before it goes out, and published or failed posts can't be edited.
- `update_post` with `publish_at: null` unschedules a scheduled post: it becomes a draft with no time, and accounts that already published stay published. The same 10-minute lock applies, and a refused unschedule changes nothing. On a draft, `publish_at: null` clears its date. Confirm with the user first.
- `schedule_post` with one item holding a scheduled post's `post_id` and `publish_now: true` publishes it now instead of at its time. Confirm with the user first.
- `delete_post` deletes a post in any status: draft, scheduled (its timer is cancelled, so it never goes out), failed or published. Confirm with the user first. It never removes anything already published on a platform; that stays there.
- For a failed post, `get_post` gives each account's error; explain it in plain words.
- `schedule_post` with one item holding only a failed post's `post_id` retries it: its failed and pending accounts go out again at their time, or now if that time has passed, and accounts that published are left alone. The result row lists `retried` and `skipped`. A failed post can't be edited, and one whose media was removed can't be retried. Confirm with the user first.

## Analytics

- `get_analytics` for how the accounts are doing over a date range (`from`, `to`): totals against the previous range, the split per platform, top posts and when the numbers were last read. With `platform` (and optionally `account_id`) it adds that platform's totals per metric, followers, content types and top posts. The numbers are the stored ones and update on their own schedule.
- `list_post_analytics` to compare posts or find one post's numbers, sortable and paged.
- `get_best_time` for when to post: the best hours for one account by weekday and hour, in the workspace timezone.

## Accounts

- `check_account` re-reads one account's name and avatar from its platform, as the dashboard's Refresh details does. Use it when the user asks whether an account still works. If it answers `needs_reconnect`, pass on the platform's message and the `reconnect_url`.
- `create_connect_link` makes a link that lets someone without a JuzPost login, such as a client, connect their own accounts to this workspace (YouTube, TikTok, X, Pinterest, Instagram, Threads, LinkedIn, Bluesky). The URL is returned once: give it to the user as it is. Accounts it adds use the workspace owner's account slots.
- `list_connect_links` shows the links, how many accounts each added and their status; `revoke_connect_link` stops one. Accounts a link already connected stay in the workspace.

## Limits

- A workspace can create 100 posts per hour through a connector, counted per call: a call is refused only when the workspace already made 100 connector posts in the last hour, so a list of any length goes through below that.
- How far ahead a post can be scheduled is `limits.scheduleAheadDays` in `get_context`.

## Every tool

| Tool | When |
|---|---|
| `get_context` | First, for the workspace, timezone, posting times, limits and anything blocked |
| `list_workspaces` | The user names another workspace, or a tool reports an access message |
| `switch_workspace` | Move the connection to another workspace, after the user confirms it |
| `list_accounts` | Account ids, platforms, usernames and health |
| `check_account` | Whether one account still works, or after its name or picture changed |
| `list_options` | Pinterest boards, WordPress post types, TikTok locations and music, YouTube playlists |
| `get_platform_limits` | Captions, titles or media near a platform limit |
| `list_groups` | The user names a group of accounts |
| `list_posts` | The queue, drafts, published or failed posts |
| `get_post` | One post's per-account status, time and error |
| `create_post` | Save a draft without scheduling it |
| `update_post` | Edit a draft or a scheduled post, move its time, or unschedule it with `publish_at: null` |
| `delete_post` | The user asks to delete a post |
| `schedule_post` | Schedule or publish confirmed posts, publish a scheduled post now, or retry a failed post |
| `check_posts` | Before confirming: what `schedule_post` would refuse, warn about or suggest fixing, with nothing written |
| `upload_file` | A file the user attached or has on their device, on claude.ai, Claude Desktop or the mobile app |
| `upload_media` | A public link to an image or video |
| `create_upload_url` | A local file or any video in Claude Code |
| `get_analytics` | How the accounts are doing over a date range |
| `list_post_analytics` | Per-post numbers, to compare posts |
| `get_best_time` | When to post, for one account |
| `create_connect_link` | Someone else, such as a client, connects their own accounts |
| `list_connect_links` | Which connect links are out and what they added |
| `revoke_connect_link` | Turn a connect link off |
