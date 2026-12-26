---
name: social-media-scheduler
description: Draft, schedule and publish social media posts to YouTube, Instagram, Facebook, TikTok, X, LinkedIn, Pinterest, Bluesky, Threads, Tumblr and WordPress with JuzPost. Also reviews the queue, explains and retries failed posts, edits, reschedules or unschedules posts, sets posting times, reads analytics and best posting times, checks accounts, and makes connect links for someone else to connect their accounts.
---

# Scheduling posts with JuzPost

The user's explicit instructions take priority over this skill. If the JuzPost tools are missing or signed out, follow the `setup` skill first. Do not bring up plans or prices; if a tool refuses with an access message, pass it on as it is.

## The go-ahead

A request that gives the text, the accounts and the time is the go-ahead: schedule it. Show the post first when you wrote or changed its text, or when you inferred the account or the time. One confirmation covers every post shown.

## Schedule a post

Usually two calls: `list_accounts`, then one `schedule_post`. `schedule_post` checks everything itself and writes nothing if anything is wrong, so no other call is needed first.

1. **Accounts.** Call `list_accounts` unless you already know the accounts, and pass each one's `ref`, like `x:acme_studio`. If it is unclear which account the user means, ask. For a named group ("my brand accounts"), call `list_groups`. Skip an account whose `health.status` is `needs_reconnect`, say which one, and give its `reconnect_url`. With no accounts connected, send the user to https://www.juzpost.com/dashboard/accounts.
2. **Brief.** Ask for everything missing in one message:
   - `type`: `text`, `image`, `video`, `story` (Instagram or Facebook) or `blog` (WordPress). Never guess it; ask if the user hasn't said.
   - `content` (the caption), and `title` where the platform has one (YouTube, Pinterest, and every blog post).
   - The time, one of three per post: `publish_at`, at least 10 minutes ahead, in the user's own local time with its offset, like `2026-11-03T09:00:00+05:30`; `next_free_time: true` for the next free slot; `publish_now: true` only when the user asks for now. If you don't know the user's timezone, ask; never use the workspace's without saying so.
   - For Pinterest, the board: ask which one, from `list_options` (`list_board`, with the account's `id`).
   - For Bluesky images or video, alt text for each file and whether a content warning is needed (`alt_text` and `labels` in the account's `bluesky` entry).
3. **Media.** A public link goes straight into `media_urls`. A file becomes a `media_key`, passed in `media_keys`:
   - On claude.ai, Claude Desktop or the mobile app: `upload_file` shows a card where the user picks the files; you cannot read their attachment yourself. The keys reach you with their next message.
   - In Claude Code or a terminal: `create_upload_url`, then PUT the original bytes, unchanged, to `upload_url` with the returned header.
4. **Schedule.** One `schedule_post` call takes every post: `posts` has one item each, with `type`, `content`, `account_ids`, the time, any media, and its own `idempotency_key` for a new post, so resending the list never makes a second one. Several items with `next_free_time` on the same accounts each get their own time, in list order.
   - Per account: `account_overrides` (text), `media_by_account`, `cover_by_account` and `publish_at_overrides`, keyed by account. `channel_overrides` is one text for every account of a platform.
   - Platform settings are maps keyed by account too, like `pinterest: { "<account>": { "board_id": "..." } }`; each field's description says if it is required. Ask only for required ones and leave account defaults alone.
   - A Facebook text post with a link: set `link` in the account's `facebook` entry (ask which one if there are several) and say Facebook will show a preview card.
5. **If it is refused,** fix everything the refusal lists in one go, asking for anything only the user can give, then send the whole list once more with the same keys. Show the post again before sending if its account, title or text changed. If it is refused again, tell the user what is wrong.
6. **Report.** Show the table in the result to the user as it is. Otherwise name posts by caption or title and accounts by platform and username, not by id.

## Drafts

`create_post` saves a draft without scheduling it. Schedule drafts with one `schedule_post` call, one item per draft holding only its `post_id` and the time. For many, find them with `list_posts` (`status: "draft"`, `limit` up to 100) and send them all in that one call.

## Existing posts

Confirm with the user before deleting, unscheduling or retrying a post.

- **Edit or move:** `update_post`, on a draft or a scheduled post. A scheduled post is locked from 10 minutes before it goes out. It takes `media_keys`, not links: store a link with `upload_media` first.
- **Unschedule:** `update_post` with `publish_at: null`. The post becomes a draft with no time; accounts that already published stay published.
- **Publish a scheduled post now:** `schedule_post` with its `post_id` and `publish_now: true`.
- **Failed post:** `get_post` gives each account's error; explain it in plain words. To retry, send `schedule_post` one item holding only the `post_id`: accounts that published are left alone. A failed post can't be edited, and one whose media was removed can't be retried.
- **Delete:** `delete_post`, in any status. A scheduled post never goes out; anything already published stays on the platform.

## Every other tool

| Tool | When |
|---|---|
| `check_posts` | "Would this be accepted?" Takes the same items as `schedule_post`, writes nothing, and does not check links: store a file first to have it checked |
| `get_context` | A plan, quota, limit or access question |
| `set_posting_times` | Set, add or remove the daily times `next_free_time` picks from (`postingTimes` in `list_accounts`). They are in the workspace's timezone, from `get_context`: say which zone you used. Posts already scheduled don't move |
| `list_options` | Also WordPress post types, TikTok places and music, Threads places and YouTube playlists |
| `get_platform_limits` | A question about a platform's caption or media limits |
| `list_workspaces`, `switch_workspace` | The user names another workspace, or a tool reports an access message. Confirm the workspace before switching |
| `get_analytics` | How the accounts did over a date range; `platform` adds that platform's details. Stored numbers, not live |
| `list_post_analytics` | Compare posts, or find one post's numbers |
| `get_best_time` | The best hours for one account, in the workspace's timezone |
| `check_account` | Whether one account still works. On `needs_reconnect`, pass on the message and the `reconnect_url` |
| `create_connect_link` | Someone without a JuzPost login, such as a client, connects their own accounts (YouTube, TikTok, X, Pinterest, Threads, Bluesky). The URL is returned once: give it to the user as it is |
| `list_connect_links`, `revoke_connect_link` | See which links are out, or stop one. Accounts it connected stay |
