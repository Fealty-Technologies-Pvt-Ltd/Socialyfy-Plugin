---
description: Get started with Socialyfy, from no setup to a first post, in one short conversation
---

Get this user posting, one question at a time: the key (`list_accounts`),
then an account (`get_connect_link`, then `list_accounts`), then the credits
(`get_balance`). Then a first post: ask what the business is, draft one post
within `get_platform_rules`, show it, and only on a clear yes call
`publish_post` with an `idempotency_key`. Share the link from `get_post`.
$ARGUMENTS
