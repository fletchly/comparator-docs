---
description: Learn about the different types of conversations you can have
icon: message-minus
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/R5a5vQthrOstajUMguZ2/concepts/conversation-scopes
---

# Conversation Scopes

## What are conversation scopes?

Conversation scopes define the "world" a conversation takes place in — who sends messages, where responses appear, and who can see them. Each scope has a context strategy associated with it.

### Default Scope

Used when a player executes the `/ask` command. Default scope conversations are strictly one-on-one between the player and the assistant - only the executing player can see responses, and the assistant's context only includes messages from that player.

### Public Chat Scope

Used when a player sends a chat message prefixed with [`@bot`](#user-content-fn-1)[^1]. In this scope, messages from any player who has mentioned the assistant are included in the shared conversation, and the assistant's responses are visible to everyone in chat. The assistant is also aware of the name of the player who sent each message.

### Console Scope

Used when `/ask` is executed from the server console. Messages and responses in this scope are visible to anyone with console access. Unlike the Public Chat scope, the assistant has no awareness of who is sending the message.

[^1]: May be different depending on what you have it set to in comparator.conf
