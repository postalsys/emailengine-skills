# EmailEngine skills

Agent Skills for building on [EmailEngine](https://emailengine.app), the self-hosted email API for IMAP/SMTP, Gmail API and Microsoft Graph accounts.

## emailengine

`emailengine/` teaches a coding agent how to work with the EmailEngine REST API, its webhooks and its MCP endpoint: authentication, accounts and folders, listing and searching messages, sending and replying, verifying webhook signatures, webhook routes and giving an agent its own mailbox. The `references/` folder holds the same documentation the EmailEngine MCP endpoint serves to agents.

### Install

Claude Code, for one project:

```
mkdir -p .claude/skills && cp -r emailengine .claude/skills/
```

or for every project:

```
mkdir -p ~/.claude/skills && cp -r emailengine ~/.claude/skills/
```

Other agents that read the Agent Skills format can load the `emailengine` folder the same way.

## Source

The reference files are copied from `lib/mcp/docs/` in the EmailEngine repository at each update. The full documentation is at https://learn.emailengine.app.
