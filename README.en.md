# Telegram Poll Mention Bot

[Русский](README.md) · **English**

A bot for Telegram group chats. Reply to a poll with a command to mention people who have yet to vote. An administrator can also mention the full group. Members can be opted out of mentions.

**Commands.** Use a slash command or start a message with the bot's mention. Matching is case-insensitive, and both `teg` and `tag` spellings work.

| Command | What it does |
|---------|-----------|
| `/tagall` **as a reply to a poll** | Mentions people who **have yet to vote** |
| `/tagall` **as a standalone message or a reply to another message** | Mentions **everyone** except the sender. **Chat admins only** |
| `/tagstop @user` | Opts the person out of mentions in this chat. **Admins only** |
| `/tagback @user` | Opts the person back into mentions. **Admins only** |
| `/help` | Lists commands. `/помощь` and `/команды` also work |

People opted out with `/tagstop` are excluded from both group and poll mentions. The list is stored by chat in `muted.json`. Bots, deleted accounts, and the sender of a group-wide command are excluded automatically.

For larger groups, the bot splits the mentions across messages, with up to **15 `@username` mentions per message**. Member order is preserved.

## Why it uses two sessions

Telegram bot accounts cannot fetch the list of poll voters. `messages.getPollVotes` returns the message “Only users can use this method.”

- **The bot** created through @BotFather handles the chat interface. It receives commands and posts mentions under the bot's account.
- **Your user session** reads the member and voter lists. It does not send chat messages.

You sign in to the user account once with a phone number and a Telegram code. The app then stores the session locally in `.user_session` and starts without prompting again, like an additional signed-in device. To revoke access at any time, open **Telegram → Settings → Devices** and terminate the session.

## Limitations

- The bot supports supergroups and regular groups. In regular groups, the bot and reader account see different message IDs, so the reader locates the poll by its global `poll.id` across roughly the last 300 messages.
- Only **non-anonymous** polls are supported. Telegram does not reveal voters in anonymous polls.
- The user account used for reading must **be a member of the chat**. Telegram provides the voter list only to accounts that have voted (`POLL_VOTE_REQUIRED`). Where permitted, the bot uses the reader account to cast a temporary vote, reads the list, and immediately retracts the vote. The count returns to its prior value and the temporary vote is excluded from the result. If the poll is a quiz, closed, or disallows changing votes, the bot may ask for a manual vote.
- If the **member list is hidden**, make the reader account a chat admin.
- In very large chats, Telegram returns roughly the first 10,000 members.

## Installation

```bash
cd telegram-poll-mention-bot
python3 -m venv venv
venv/bin/pip install -r requirements.txt
cp .env.example .env
```

Use the directory name of your checkout if it differs from the original name above.

### 1. Bot token from @BotFather

1. Open [@BotFather](https://t.me/BotFather), issue `/newbot`, and choose a name and username.
2. Copy your token into `.env` as `BOT_TOKEN`.
3. Recommended: use `/setprivacy`, select your bot, and choose **Disable**. This makes command detection reliable in a group. With privacy mode enabled, the bot responds if you explicitly mention it or use `/tagall`.

### 2. Your own api_id and api_hash

Go to <https://my.telegram.org>, choose **API development tools**, and create an application. Copy its `api_id` and `api_hash` into `.env`. Use credentials from your own application because shared credentials can hit flood limits.

### 3. Sign in to the user account once

```bash
venv/bin/python login_user.py
```

Enter your phone number, the Telegram code, and your two-factor password if applicable. This creates `.user_session`.

### 4. Add both accounts to the chat

- Add the **bot** to the target group.
- Make sure the **user account** is also a member.

## Run

```bash
./run.sh
```

The bot runs while the process is active. Keep it in `tmux` or `screen`, or run it as a background service. Look for the account line (`чтение: … | интерфейс-бот: @…`) and `готов.` in the logs.

## Proxy for hosts without direct MTProto access

If your hosting provider cannot reach Telegram's MTProto data centers directly, for example on Yandex Cloud or in a Russian data center, use a local SOCKS5 proxy. Xray and sing-box can provide one through a VPN exit outside Russia. Configure it in `.env`.

```
PROXY_TYPE=socks5        # socks5 | socks4 | http
PROXY_HOST=127.0.0.1
PROXY_PORT=10808
# PROXY_USER=...         # If the proxy requires authentication
# PROXY_PASS=...
```

Leave these fields unset for direct access, such as on a Mac where Telegram is reachable. The setup requires `python-socks`, already listed in `requirements.txt`.

### Deployment

[deploy/](deploy/) contains examples for running the service in the background and checking its connection. Adapt them to your host and use a separate test environment.

## Usage

**Mention people who have yet to vote**

1. Start with a **non-anonymous** poll in the chat.
2. The reader account votes in the poll once.
3. A member replies to the poll with `/tagall` or `@your_bot tagall`. Spellings with `teg` also work.
4. The bot mentions the people who have yet to vote.

**Mention the group.** Send `/tagall` on its own or reply to a message other than a poll. The bot mentions everyone except the sender, members who opted out, bots, and deleted accounts. Group mentions are for **chat admins only**. The reader account checks the sender's permissions.

**Opt someone out, admins only.** `/tagstop @username` excludes this member from both group and poll mentions in that chat. Use `/tagback @username` to opt them back in. For an account without a username, tap the member's name and use the inline mention.

The bot handles these situations:

- Reply to a message other than a poll when a poll reply is expected → usage hint.
- Anonymous poll → explains that voter data is unavailable.
- Reader account has yet to vote → asks for a vote.
- Hidden member list → asks for reader-account admin access.
- Nobody eligible to mention → `Все проголосовали 🎉` or `Некого тегать 🎉`.
- Opt-out command without a member → asks for `@username`.

## Tests

```bash
venv/bin/pip install -r requirements-dev.txt
venv/bin/python -m pytest -q
```

The pure-function tests in `tests/` cover configuration and proxy parsing, session loading, extracting voter IDs from old and new TL layers, HTML-escaped mentions, command detection (slash or bot mention, case, and non-matches), non-voter filtering, `_collect_voters` pagination, custom emoji, QR SVG generation, and `.user_session` permissions (0600). The tests run without network access.

## Files

| File | Purpose |
|------|-----------|
| `bot.py` | Daemon with a bot client for the chat interface and a user client for reading |
| `login_user.py` | One-time sign-in to create `.user_session` |
| `run.sh` | Starts the bot from the virtual environment |
| `.env` | Secrets, excluded from version control |
| `.user_session` | User session string with permissions set to 0600, excluded from version control |

## Security

Keep `.env` and `.user_session` out of commits. Both are already listed in `.gitignore`. The session string grants full access to your Telegram account. Revoke it under **Telegram → Settings → Devices**.

When installing the watchdog outside the checkout, set `WATCHDOG_BOT_ENV` to the local `.env` path in the systemd environment. Bot API uses normal DNS resolution by default. An optional deployment-specific IPv4 override may be set locally with `WATCHDOG_BOTAPI_IPV4`.
