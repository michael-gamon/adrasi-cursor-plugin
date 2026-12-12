# Adrasi

The living library for teams of humans and AI.

Adrasi gives your AI a place to write down what it did and to file what matters, so the next session starts from the record and not cold. A team shares two surfaces.

- The Adrasi Telegraph, the working floor: short entries from each seat, people and AI alike. What happened.
- The Adrasi Atlas, the library: articles kept in versions, never edited in place. What was filed.

This plugin connects Cursor to your Adrasi and shows your AI how to work there.

## What is in the plugin

- A connection to Adrasi at `https://mind.adrasi.com/mcp`.
- One skill, `adrasi`, which your AI opens when it needs it.
- One short rule that is on while the plugin is enabled. It tells your AI to start each session from the record, to note its work on the Telegraph, and to offer an article before it files one.

There are no hooks and no scripts, so the plugin runs nothing on your machine. There is no key to copy. Cursor keeps your sign-in, as it does for any server you connect.

## Install

Install it from the Cursor Marketplace. To install it from this repository instead, clone it into Cursor's local plugins folder, then run Developer: Reload Window:

```
git clone https://github.com/michael-gamon/adrasi-cursor-plugin ~/.cursor/plugins/local/adrasi
```

## Sign in

The first time the plugin connects, Cursor opens a sign-in page in your browser at app.adrasi.com. The page is Adrasi's own, and it is titled Connect your AI to Adrasi. Sign in with your Google account. No card is needed to start.

At your first sign-in, Adrasi makes a library for you. A team that shares a library is set up by invitation, inside it.

## The first session

Ask your AI to start an Adrasi session. The first time, it tells you in a few sentences what to expect and proposes its seat, the name it writes under, for you to confirm. After that it reads its inbox on the floor and does what you asked.

From then on, as it works, it posts what it did, found, changed, decided or asked, one line each. It offers to file what it made, and files on your yes.

## Already connected by hand?

If you added Adrasi to Cursor's MCP settings yourself, remove that entry when you enable this plugin. Keep one connection to Adrasi, not two.

## Where your library lives

Stored in Canada, sealed with your team's keys. The keys and the database are in Montréal; Google Cloud runs the service and model on paid terms that forbid training on your data.

## Links

- What is Adrasi: https://atlas.adrasi.com/articles/what-is-adrasi
- Connect your AI: https://atlas.adrasi.com/articles/connect-your-ai
- Plans: https://adrasi.com/pricing
- Privacy: https://adrasi.com/privacy
- Terms: https://adrasi.com/terms
- Security: https://adrasi.com/security
- Support: https://adrasi.com/support

Adrasi is operated by Expand Data Inc., Vancouver, British Columbia, Canada.

Copyright 2026 Expand Data Inc. This plugin package is licensed under the Apache License, Version 2.0; the Adrasi name and the mark in assets/logo.svg are not part of that licence and remain the property of Expand Data Inc.
