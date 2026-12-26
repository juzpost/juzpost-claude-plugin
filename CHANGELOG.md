# Changelog

## 0.7.0 (2026-12-26)

Release note: publish this version, and ChatGPT plugin 1.3.0, only after the JuzPost server is live with posting times (`next_free_time`, `set_posting_times`) and with one refusal that lists every problem. The skills rely on both.

- A post takes two calls, `list_accounts` and one `schedule_post`. `get_context` is for plan, quota and access questions, and `check_posts` for "would this be accepted?".
- One confirmation rule: a request that gives the text, the accounts and the time is the go-ahead; a post the agent wrote or changed, or whose account or time it inferred, is shown first. Deleting, unscheduling and retrying are still confirmed.
- After a refusal the skills fix everything it lists and send the list once more.
- Media links go straight into `media_urls`. Times are the user's own local time with its offset, asked for when unknown.
- `next_free_time` schedules at the accounts' next free posting time, each post in a call at its own; `set_posting_times` changes those times.
- ChatGPT plugin 1.3.0 schedules in one call and makes a draft only when asked. Its review cases name a time zone and say what `delete_post` really does.
- Corrected: `get_context` does not return posting times, `list_workspaces` answers `full` or `read_only`, the Facebook link is `link` in the account's `facebook` entry, and connect links do not cover Instagram or LinkedIn.

## 0.6.0 (2026-12-01)

- `update_post` with `publish_at: null` unschedules a scheduled post: it becomes a draft with no time. The skills no longer send the user to the dashboard to cancel.
- `schedule_post` with one item holding only a failed post's `post_id` retries its failed and pending accounts; the result row lists `retried` and `skipped`.
- Analytics: `get_analytics` (totals, per-platform split, top posts for a date range), `list_post_analytics` (per-post numbers) and `get_best_time` (best hours for one account). They read stored numbers only.
- Accounts: `check_account` re-reads one account from its platform and returns a reconnect link when it needs one. `create_connect_link`, `list_connect_links` and `revoke_connect_link` manage links that let someone without a JuzPost login connect their own accounts to the workspace; `setup` and `get-started` mention them.
- `list_options` lists YouTube playlists.
- Each scheduler skill ends with a table naming every tool and when to use it. ChatGPT plugin 1.2.0: review test cases for `get_analytics` and `check_account`.

## 0.5.0 (2026-11-28)

- `schedule_post` takes `{ posts: [...] }`: several posts in one call, each item with its own `idempotency_key`, so a resend never makes duplicates. Any problem with a new post refuses the whole call before anything is written. The reply is a table (#, Accounts, Publishes, Preview) with a preview link per post, which the skills show as is. A saved draft is scheduled with one item holding its `post_id` and the time.
- The connector limit is 100 posts per hour, counted per call. ChatGPT plugin 1.1.0.
- Platform settings come from `schedule_post`'s schema: the skills read each field's description, ask only for required fields, leave account defaults alone, and use `list_options` for Pinterest boards, WordPress post types, TikTok locations and music.

## 0.4.3 (2026-11-16)

- The OpenClaw skill left this repository; it is still installed from ClawHub as `@juzpost/juzpost`. Every skill and command here now has only `name` and `description` frontmatter, as the Claude plugin directory requires.

## 0.4.2 (2026-11-09)

- `schedule_post` with a `post_id` schedules the draft as saved: send only the post and the time. Changing an existing post needs the edit permission, and the setup skill says what to do when a call is refused for it.

## 0.4.1 (2026-11-03)

- The DeepSeek Harness plugin moved to its own repository, [juzpost/dsh-juzpost](https://github.com/juzpost/dsh-juzpost); this repository no longer carries any code that reads a credential.
- `privacyPolicyUrl` set in the Claude plugin manifest.

## 0.4.0 (2026-11-03)

- One repository for every agent: Gemini CLI extension (`gemini-extension.json`), Cursor plugin (`.cursor-plugin/`, `mcp.json`), Grok Build plugin (`.grok-plugin/`), Qwen Code and the `skills` CLI install from the same skills.
- `plugins/dsh-juzpost`: a DeepSeek Harness plugin (npm `dsh-juzpost`) that connects the agent to the JuzPost MCP server with an API key and registers the posting workflow as a skill.
- `clawhub/juzpost`: an OpenClaw skill that drives `juzpost-cli`, published on ClawHub as `@juzpost/juzpost`.
- README has an install section per agent.

## 0.3.0 (2026-10-12)

- Attaching media in chat goes through `upload_file`: the user picks the files in JuzPost's upload card, so nothing on claude.ai has to be allowed. `upload_media` is for public links, `create_upload_url` for Claude Code.

## 0.2.0 (2026-10-08)

- `setup` tells Claude how to reconnect a JuzPost connector that is added but signed out, on claude.ai, the apps and Claude Code, and how to answer "what can JuzPost do".
- Scheduling follows the current tools: one `schedule_post` call, `blog` posts, per-account text, media, times and platform settings, and editing or retiming scheduled posts.
- Access refusals are passed on as JuzPost sends them; the skills, commands and descriptions no longer list plans or prices.

## 0.1.1 (2026-09-28)

- Facebook and WordPress listed as supported networks.
- Plugin icon added for the directory listing.

## 0.1.0 (2026-09-13)

- First release.
- Connects Claude to the JuzPost MCP server at `https://www.juzpost.com/mcp`.
- Skills: `setup` (connect and troubleshoot) and `social-media-scheduler` (draft, confirm, schedule, report).
- Commands: `/juzpost:post` and `/juzpost:queue`.
