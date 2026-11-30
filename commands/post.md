---
description: Draft a social post, show it, and publish or schedule it after you say yes
argument-hint: what the post is about, which accounts, and when
---

Write a post about: $ARGUMENTS

Use `list_accounts` and `get_platform_rules`, and draft within the limits.
Show the exact text, media and accounts, and **wait for a clear yes**. Then
call `publish_post`, or `schedule_post` for a later time, always with an
`idempotency_key`. Report the status and link from `get_post`.
