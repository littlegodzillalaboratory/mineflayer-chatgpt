---
title: Message
kind: class
longname: Message
description: Message payload sent to OpenAI API. A message consists of a role, content, and timestamp.
---

# Message

<SourceLink href="/mineflayer-chatgpt/doc/jsdoc/source/message-js/#L9" label="message.js:9" />

Message payload sent to OpenAI API. A message consists of a role, content, and timestamp.

---

## Constructor

<Signature
  code="new Message(
	role: string,
	content: string,
	timestamp?: number,
): Message"
/>

Initializes a new Message instance.

**Parameters**

- `role` (string) — Message role such as `user`, `assistant`, or `developer`.
- `content` (string) — Message content.
- `timestamp` (number, optional, default: `Date.now()`) — Unix timestamp in milliseconds.

---

## Instance Methods

<MemberHeading id="getrole" depth="3" name="getRole" sig="getRole(): string" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/message-js/#L28" sourceLabel="message.js:28" />

Retrieve the role of the message.

**Returns**

- `string` — Message role.

<MemberHeading id="getcontent" depth="3" name="getContent" sig="getContent(): string" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/message-js/#L37" sourceLabel="message.js:37" />

Retrieve the content of the message.

**Returns**

- `string` — Message content.

<MemberHeading id="gettimestamp" depth="3" name="getTimestamp" sig="getTimestamp(): number" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/message-js/#L46" sourceLabel="message.js:46" />

Retrieve the timestamp of the message.

**Returns**

- `number` — Unix timestamp in milliseconds.
