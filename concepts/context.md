---
description: Learn how Comparator stores context for each player
icon: newspaper
metaLinks:
  alternates:
    - https://app.gitbook.com/s/R5a5vQthrOstajUMguZ2/concepts/context
---

# Context

## What is context?

Every time a player sends a message, Comparator stores it in a **conversation** for that player. Conversations let the assistant remember previous interactions, including its own responses and [tool](tools.md) results. Context is [scoped](conversation-scopes.md) per-player by default, meaning each player has their own unique conversation.

## Context lifecycle

Context is stored with a configurable **time to live (TTL)** — once set, context for a given player persists for that duration after the context store was last accessed. A few important behaviors to be aware of:

* **Context is runtime-only.** It is not persisted to disk, so it will not survive server restarts.
* **TTL is access-based.** The TTL resets each time the context store is accessed, not from when it was first created.
* **Message limits are configurable.** To prevent resource overload, you can cap the maximum number of messages per conversation in [comparator.conf](https://fletchly.gitbook.io/comparator-docs/basics/configuration/comparator.conf).
