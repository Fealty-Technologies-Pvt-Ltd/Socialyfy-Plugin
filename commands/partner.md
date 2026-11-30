---
description: For partners, set up a client's workspace and a link they use to connect their own account
argument-hint: the client's name
---

Set up the client $ARGUMENTS. First check `list_partner_workspaces` and reuse
an existing workspace for them. Otherwise confirm the details and call
`create_partner_workspace`. Then call `create_connect_link` (with the client's
email if it's known) and hand the link over. It is shown only once. A refusal
means this isn't a partner key.
