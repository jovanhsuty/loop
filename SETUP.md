# Install your own Loop

This is a private beta for ChatGPT accounts with Sites access. Initial setup is on ChatGPT web or desktop; after deployment and connection, the intended everyday experience is ChatGPT mobile plus the website. Availability, usage limits and any Sites hosting limits depend on your account. Loop itself requires no model API key.

1. Open a new ChatGPT web/desktop conversation in Work mode, if available on your account. Use the repository URL below.
2. Paste the prompt below. If the AI cannot fetch the repository, download the versioned Loop-Starter-v0.1.1.zip file from the repository and attach it in the same chat. The agent should use the supplied working source.
3. Follow any platform prompts to publish privately, install and connect the generated plugin. Bookmark your own new Site URL.
4. In a new ChatGPT conversation on your phone, select your Loop plugin and test it. Open your own Site in the phone browser to check the result.

## Copy-paste setup prompt

```text
Install my own private copy of Loop from this GitHub repository: https://github.com/jovanhsuty/loop.

First check that this conversation has the capabilities to work with source files, create and publish a private ChatGPT Site, provision D1 and connect its Site-hosted plugin. If not, stop and tell me which capability is missing; do not offer a fake local-only or paid API workaround. Fetch and extract the complete source archive https://github.com/jovanhsuty/loop/raw/refs/heads/main/Loop-Starter-v0.1.1.zip (not merely the README), or use that attached source ZIP if repository access is unavailable. If neither source is accessible, stop and ask me to attach the ZIP; do not invent a replacement implementation. Read README.md, AGENTS.md, docs/APPLICATION.md and docs/AGENT-BEHAVIOUR.md from the source. Use the actual supplied implementation rather than recreating Loop from a description. Use ChatGPT Sites to create a NEW private Site that I own, provision its own D1 database (DB), apply the supplied empty migrations, and retain the MCP capability so publishing creates my own ChatGPT Loop plugin. Do not reuse anyone else's Site identity, accounts, project data, credentials, or plugin. Keep it owner-private. Do not add a model API key, separate AI billing, a paid AI endpoint, or a laptop-dependent service.

Before publishing, run the supplied workflow tests, TypeScript check and Sites build. Publish the new private Site via the supported Sites workflow, then guide me through installing and connecting its associated plugin. Preserve the behaviour and UI. If a required platform feature is unavailable on my account, tell me exactly what is unavailable rather than claiming success or changing the architecture without discussing it.

After connection, verify with a read that my workspace is empty. Help me set my time zone, preferred number of daily suggestions and relevant areas/projects. Do not invent obligations from my history. Before adding real tasks, use one fictional task for a reversible smoke test: create it through ChatGPT in an existing empty project, verify it appears on the Site, then immediately undo that most recent mutation and verify it is gone. During subsequent real usage, verify that selecting Today is explicit and that a sent request records a separate waiting item when needed. Never undo unrelated real changes. Show the Site URL and explain how to open it on my phone. Ask me to verify the same interaction from mobile with my laptop off; do not claim mobile verification until it has been tested.
```

If you want to begin with a saved Loop backup, restore it via More → Restore a backup before setting preferences or entering real records. Restore creates a new audit entry; it transfers saved records, dates, preferences and selections, not the previous audit history.

## Upgrade

Download the new source and give it to your existing Site's ChatGPT editing conversation. Export your backup first. Ask it to inspect the changes, preserve the existing Site ID and D1 binding, review migrations, test and publish the upgrade to your existing private Site. Never reinstall over your live records or use a new empty Site unless you intend to migrate.
