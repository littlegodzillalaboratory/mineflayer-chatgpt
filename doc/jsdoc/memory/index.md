---
title: Memory
kind: class
longname: Memory
description: Per-player conversation memory. Each player gets their own conversation history so context does not leak between players.
---

# Memory

<SourceLink href="/mineflayer-chatgpt/doc/jsdoc/source/memory-js/#L13" label="memory.js:13" />

Per-player conversation memory.

Each player gets their own conversation history so context does not leak between players.

---

## Constructor

<Signature code="new Memory(historySize?: number): Memory" />

Initializes a new Memory instance.

**Parameters**

- `historySize` (number, optional, default: `20`) — Maximum messages stored per player.

---

## Instance Methods

<MemberHeading id="exists" depth="3" name="exists" sig="exists(player: string): boolean" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/memory-js/#L30" sourceLabel="memory.js:30" />

Check if a conversation exists for a player.

**Parameters**

- `player` (string) — Player name or id.

**Returns**

- `boolean` — True when the player exists in memory.

<MemberHeading id="initialize" depth="3" name="initialize" sig="initialize(player: string)" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/memory-js/#L39" sourceLabel="memory.js:39" />

Initialize a conversation for a player.

**Parameters**

- `player` (string) — Player name or id.

<MemberHeading id="retrieve" depth="3" name="retrieve" sig="retrieve(player: string): Conversation" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/memory-js/#L55" sourceLabel="memory.js:55" />

Retrieve the conversation for a player, creating it if needed.

**Parameters**

- `player` (string) — Player name or id.

**Returns**

- [`Conversation`](/mineflayer-chatgpt/doc/jsdoc/conversation) — Player conversation.

<MemberHeading id="register" depth="3" name="register" sig="register(player: string, message: Message)" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/memory-js/#L68" sourceLabel="memory.js:68" />

Register a new message for a player.

**Parameters**

- `player` (string) — Player name or id.
- `message` ([Message](/mineflayer-chatgpt/doc/jsdoc/message)) — Message to register.
