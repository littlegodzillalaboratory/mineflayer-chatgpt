---
title: Conversation
kind: class
longname: Conversation
description: Conversation history for a single player.
---

# Conversation

<SourceLink href="/mineflayer-chatgpt/doc/jsdoc/source/conversation-js/#L8" label="conversation.js:8" />

Conversation history for a single player.

---

## Constructor

<Signature code="new Conversation(limit?: number): Conversation" />

Initializes a new Conversation instance.

**Parameters**

- `limit` (number, optional, default: `20`) — Maximum number of messages to keep.

---

## Instance Methods

<MemberHeading id="getmessages" depth="3" name="getMessages" sig="getMessages(): Array.<Message>" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/conversation-js/#L24" sourceLabel="conversation.js:24" />

Retrieve the list of messages in the conversation.

**Returns**

- `Array.<`[`Message`](/mineflayer-chatgpt/doc/jsdoc/message)`>` — Conversation messages.

<MemberHeading id="addmessage" depth="3" name="addMessage" sig="addMessage(message: Message)" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/conversation-js/#L33" sourceLabel="conversation.js:33" />

Add a new message to the conversation.

**Parameters**

- `message` ([Message](/mineflayer-chatgpt/doc/jsdoc/message)) — Message to append.
