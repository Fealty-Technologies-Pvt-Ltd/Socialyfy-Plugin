---
description: Connect a social account with a one-tap link
argument-hint: instagram, facebook, threads, x or linkedin
---

Connect a $ARGUMENTS account. Ask which platform if none was named. Call
`get_connect_link`, give the user the link, and wait until they say it's done.
Then call `list_accounts`: say "Connected" with the account's name and offer
a first post, or offer a fresh link if the account isn't there.
