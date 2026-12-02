---
description: Check what Socialyfy still needs (sign-in, accounts, credits) and fix it here
---

Check this user's Socialyfy setup. Call `list_accounts`. On unauthorized,
ask the user to sign in to Socialyfy again (in Claude Code: `/mcp`) and stop. Then call `get_balance` and summarise the accounts and credits.
For a missing account or a reconnect, offer `get_connect_link` right here. When
everything is ready, offer to write a post. $ARGUMENTS
