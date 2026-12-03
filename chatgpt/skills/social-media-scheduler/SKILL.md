---
name: social-media-scheduler
description: Draft, schedule and publish social media posts to YouTube, Instagram, Facebook, TikTok, X, LinkedIn, Pinterest, Bluesky, Threads, Tumblr and WordPress with JuzPost, confirming with the user before anything is published. Also reviews the queue, retries failed posts, unschedules posts, reads analytics and best posting times, checks accounts, and makes connect links for someone else to connect their accounts.
---

# Scheduling posts with JuzPost

The user's explicit instructions take priority over this skill. Never schedule, publish or delete without the user's go-ahead in this conversation.

## The flow

1. **Check the connection.** Call `get_context` for the workspace, timezone and anything blocked.
2. **Pick the accounts.** Call `list_accounts` for account ids, platforms and health. If the user names a group ("my brand accounts"), call `list_groups`. Skip accounts that need reconnecting and say which ones.
3. **Check the fit.** For captions, titles or media near a limit, call `get_platform_limits` for the platforms involved.
4. **Attach media.** For a file or a link, call `upload_media` and keep the returned `media_key`. `create_post` also takes public URLs in `media_urls`.
5. **Create the draft.** Call `create_post` with the `type` the user asked for (`text`, `image`, `video` or `blog`); if they have not said, ask. Put everything the post needs in this call, including `account_ids` and any platform settings. Pass an `idempotency_key` so a retry never creates a second draft.
   - Facebook text post with a link: set `platform_settings.facebook.link` to it (ask which one if there are several) and tell the user Facebook will show a preview card.
6. **Confirm.** Before showing the post, call `check_posts` with the items you will send to `schedule_post` (each draft's `post_id` and time). It writes nothing and returns, per item, the problems `schedule_post` would refuse with, warnings and suggested fixes: fix each problem with `update_post`, and mention the warnings. Then show the caption, media, accounts and time (in the workspace timezone). Do not schedule until the user agrees.
7. **Schedule or publish.** Call `schedule_post` once with `posts`, a list with one item per draft: only `post_id` and either `publish_at` (ISO 8601 UTC, at least 10 minutes ahead) or `publish_now: true`. Several drafts go in the same call. It schedules each draft as it was created, and any problem with any draft refuses the whole call before anything is scheduled. If the user wants a change after confirming, make it with `update_post` first, then schedule.
8. **Report.** The result has one row per post with its `post_id`, `preview_url` and time, and its text is a table with columns #, Accounts, Publishes and Preview. Show that table to the user as it is. For a failed account, `get_post` gives the reason.

## Existing posts

- `list_posts` filters by `status` (`draft`, `scheduled`, `published`, `failed`), account and date range.
- `update_post` edits a draft or a scheduled post, and `publish_at` moves a scheduled post to a new time. A scheduled post can no longer be edited from 10 minutes before it fires; published posts cannot be edited.
- `update_post` with `publish_at: null` unschedules a scheduled post: it becomes a draft with no time, and accounts that already published stay published. The same 10-minute lock applies, and a refused unschedule changes nothing. On a draft, `publish_at: null` clears its date. Confirm with the user first.
- `schedule_post` with one item holding a scheduled post's `post_id` and `publish_now: true` publishes it now instead of at its time. Confirm with the user first.
- `delete_post` deletes a post in any status: draft, scheduled (its timer is cancelled, so it never goes out), failed or published. Confirm with the user first; it never removes anything already published on a platform.
- For a failed post, `get_post` gives each account's error. `schedule_post` with one item holding only its `post_id` retries it: its failed and pending accounts go out again at their time, or now if that time has passed, and accounts that published are left alone. The result row lists `retried` and `skipped`. A failed post cannot be edited, and one whose media was removed cannot be retried. Confirm with the user first.

## Analytics

- `get_analytics` for how the accounts are doing over a date range (`from`, `to`): totals against the previous range, the split per platform, top posts and when the numbers were last read. With `platform` (and optionally `account_id`) it adds that platform's totals per metric, followers, content types and top posts. The numbers are the stored ones and update on their own schedule.
- `list_post_analytics` to compare posts or find one post's numbers, sortable and paged.
- `get_best_time` for when to post: the best hours for one account by weekday and hour, in the workspace timezone.

## Accounts

- `check_account` re-reads one account's name and avatar from its platform, as the dashboard's Refresh details does. Use it when the user asks whether an account still works. If it answers `needs_reconnect`, pass on the platform's message and the `reconnect_url`.
- `create_connect_link` makes a link that lets someone without a JuzPost login, such as a client, connect their own accounts to this workspace (YouTube, TikTok, X, Pinterest, Instagram, Threads, LinkedIn, Bluesky). The URL is returned once: give it to the user as it is. Accounts it adds use the workspace owner's account slots.
- `list_connect_links` shows the links, how many accounts each added and their status; `revoke_connect_link` stops one. Accounts a link already connected stay in the workspace.

## Limits

- One post per `create_post` call.
- A workspace can create 100 posts per hour through a connector, counted per call: a call is refused only when the workspace already made 100 connector posts in the last hour, so a list of any length goes through below that.
- Platform settings: every platform's settings are in `schedule_post`'s schema, keyed by account. Read each field's description (required / account default / optional). Ask the user only for required ones; leave account defaults alone unless asked. Use `list_options` for Pinterest boards, WordPress post types, TikTok locations, TikTok music and YouTube playlists.

## Every tool

| Tool | When |
|---|---|
| `get_context` | First, for the workspace, timezone, limits and anything blocked |
| `list_workspaces` | The user names another workspace, or a tool reports an access message |
| `switch_workspace` | Move the connection to another workspace, after the user confirms it |
| `list_accounts` | Account ids, platforms, usernames and health |
| `check_account` | Whether one account still works, or after its name or picture changed |
| `list_options` | Pinterest boards, WordPress post types, TikTok locations and music, YouTube playlists |
| `get_platform_limits` | Captions, titles or media near a platform limit |
| `list_groups` | The user names a group of accounts |
| `list_posts` | The queue, drafts, published or failed posts |
| `get_post` | One post's per-account status, time and error |
| `create_post` | Create the draft |
| `update_post` | Edit a draft or a scheduled post, move its time, or unschedule it with `publish_at: null` |
| `delete_post` | The user asks to delete a post |
| `schedule_post` | Schedule or publish confirmed drafts, publish a scheduled post now, or retry a failed post |
| `check_posts` | Before confirming: what `schedule_post` would refuse, warn about or suggest fixing, with nothing written |
| `upload_media` | A file the user attached in ChatGPT, or a public link |
| `upload_file` | An upload card for picking files, in chat apps that show cards (Claude); in ChatGPT, attached files go through `upload_media` |
| `create_upload_url` | A local file in a terminal or a script |
| `get_analytics` | How the accounts are doing over a date range |
| `list_post_analytics` | Per-post numbers, to compare posts |
| `get_best_time` | When to post, for one account |
| `create_connect_link` | Someone else, such as a client, connects their own accounts |
| `list_connect_links` | Which connect links are out and what they added |
| `revoke_connect_link` | Turn a connect link off |
