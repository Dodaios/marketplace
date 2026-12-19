---
name: postgale
description: >-
  Publish and schedule social media posts through Postgale's hosted MCP server,
  with human review where the workspace requires it. Use when the user mentions
  Postgale, or asks to post, schedule or cross-post text, photos or videos to
  Instagram, Facebook Pages, Threads, TikTok, LinkedIn, Bluesky, Mastodon,
  Telegram or Discord, send a WhatsApp Business message, connect a social
  account, or check whether a post is waiting for approval, published or failed.
---

# Postgale

Postgale is a hosted MCP server at `https://postgale.com/mcp` (Streamable HTTP). Use its tools to work with the social accounts the user connected in Postgale. Each tool's current schema defines the accepted fields and per-network options; read it instead of guessing parameter names.

By default the server lists 17 tools: 14 core tools for accounts, media, posts and queued actions (such as `list_accounts`, `connect_account`, `upload_media`, `validate_post`, `create_post`, `get_post` and `list_actions`), plus `search_tools`, `describe_tool` and `call_tool` for everything else. To find a tool that is not listed (comment replies, WhatsApp messages, webhooks and more), call `search_tools`, read it with `describe_tool`, and run it with `call_tool`.

## 1. Check the connection

Call `list_accounts` first.

- **No Postgale tools are available**: Postgale isn't connected in this client. Tell the user to add Postgale from their client's connector or plugin directory, or as a remote MCP server at https://postgale.com/mcp, and sign in with their Postgale account (setup guides: https://postgale.com/guides), then stop.
- **The call fails with 401 / "requires sign-in"**: Postgale is not signed in yet. Do not retry. Ask the user to finish signing in to Postgale in their client, then try again.
- **No Postgale account yet**: they can create one at https://postgale.com/signup. There is a 7-day free trial, no card needed (one account and 10 of each action), then US$5 per connected account per month for accounts 1 to 10 and US$3 from the 11th, plus taxes. There is no free plan.

On the sign-in consent page the user picks the workspace the agent may use. For an agent that runs unattended (on a schedule or from a chat app), suggest ticking **Hold posts from this app for approval** (it starts unticked unless the workspace already requires approval), or turning approval on for its API key. `get_api_key_info` shows which approval policy applies.

## 2. Pick the account

- Never invent an account. With one connected account for the network, use it. With several, ask which one before anything that writes.
- If the network the user wants is not connected, or the account shows `status: needs_reconnect` (`get_account_health` checks the connection live and reports whether it is still valid, the last error (`lastError`) and `recommendations`, so it can flag an account that `list_accounts` still shows as `active`; its result is cached for up to 10 minutes unless called with `refresh: true`), call `connect_account`, give the user the `authUrl` it returns (valid for 10 minutes), ask them to say when they are done, and call `list_accounts` again. To reconnect an existing account pass its `accountId`. Do not publish to an account that is not connected.
- Exceptions: Telegram returns a one-time code (valid 15 minutes) instead of a link; after adding the bot as admin, a chat admin sends the code in the chat as the connect message the tool describes; Mastodon needs the server's domain as `instance`; Bluesky has no link and the tool takes no passwords: it returns the Dashboard → Accounts link, where the owner enters the handle and a Bluesky app password (never the account password). Never ask the user to paste a password into the chat.

## 3. Publish safely

Publishing is a public action on the user's own accounts.

1. Prepare the exact text per network, the media, the target accounts and the time (now or a scheduled time).
2. Run `validate_post` and fix what it reports.
3. Show that plan to the user and create the post only after they confirm, unless they already approved those exact details.
4. For media, use a public HTTPS URL or `upload_media`, then call `create_post`. Without `publishNow` or `scheduledFor` it saves a draft; `publishNow` publishes live right away unless approval applies (then it waits as `pending_approval`). TikTok direct posts always wait for a person in the dashboard; before every TikTok post, call `tiktok_get_creator_info`.
5. Read the result with `get_post` and report each account's status separately. Post statuses are `draft`, `scheduled`, `pending_approval`, `queued`, `publishing`, `published`, `partial`, `failed`, `rejected` and `deleted`; each account's own status is `pending`, `publishing`, `published`, `failed` or `deleted`:
   - `pending_approval`: approval applies (to the workspace, the account, or this API key or app), or it is a direct TikTok post. Tell the user it is waiting in **Dashboard → Approvals** at https://postgale.com/dashboard/approvals. You cannot approve it: the MCP server has no approve tool. Do not try to work around the review.
   - `published`: give the post URL when there is one.
   - `failed` or `partial`: give the error of each account that failed. A partial failure is not a success.
   - `rejected`: a reviewer rejected the post. Tell the user, and do not recreate it unless the user explicitly asks.

After a timeout, check `get_post` or `list_posts` before retrying, so the same post is not created twice.

## 4. Other work

- Comment replies, moderation, direct messages, edits to live posts and WhatsApp sends are visible to other people. Confirm the exact text and target first. While approval applies, they queue as actions; `list_actions` shows what is waiting.
- Anything that deletes data or disconnects an account needs the user's explicit confirmation of that exact action.

## Errors

- Summarize errors by their message; never repeat an API key in the reply.
- A 429 means a rate limit was reached (by default 60 requests per minute per API key or per OAuth grant). Wait the number of seconds in `Retry-After` before retrying. On the MCP endpoint (`/mcp`) a rate limit arrives as a JSON-RPC error with code `-32000` whose message says "retry after N seconds": read N from the message and wait that many seconds before retrying. The publishing caps (`velocity_limited`, `daily_post_cap_reached`) also answer 429 with `Retry-After`.
- A 402 with `card_required`, `trial_expired`, `payment_required` or `seat_limit_reached` is a billing error. Tell the user that billing must be fixed in Postgale, and do not retry.
