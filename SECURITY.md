# Security

This repository holds only configuration: it points AI apps at
`https://console.socialyfy.com/mcp`. It contains no code and no keys.

## Reporting a vulnerability

Please report security issues **privately** through GitHub's
**Security → Report a vulnerability** on this repository, not in a public
issue. We aim to answer within 5 working days.

## Keeping your account safe

- Keep your API key in the `SOCIALYFY_API_KEY` environment variable. Never
  commit it, paste it into a chat, or put it in a shared config file.
- Give each app its own key, with only the scopes it needs, and revoke keys
  you no longer use (Console → API keys).
- Posts, replies and automations go live without an approval queue. Review
  what the AI proposes before you say yes.
