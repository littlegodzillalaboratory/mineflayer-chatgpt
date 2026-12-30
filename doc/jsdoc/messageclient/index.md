---
title: MessageClient
kind: class
longname: MessageClient
description: Chat completion client wrapper. Builds the conversation payload, sends it to an OpenAI-compatible chat completion endpoint, and returns the reply with a self-reported confidence score. Pointing opts.baseURL at a local server (e.g. a vMLX OpenAI-compatible endpoint) allows a local LLM to be used instead of OpenAI.
---

# MessageClient

<SourceLink href="/mineflayer-chatgpt/doc/jsdoc/source/message-client-js/#L43" label="message-client.js:43" />

Chat completion client wrapper.

Builds the conversation payload, sends it to an OpenAI-compatible chat completion endpoint, and returns the reply with a self-reported confidence score. Pointing `opts.baseURL` at a local server (e.g. a vMLX OpenAI-compatible endpoint) allows a local LLM to be used instead of OpenAI.

---

## Constructor

<Signature
  code="new MessageClient(
	messageApiKey: string,
	opts?: object,
): MessageClient"
/>

Initializes a new message client.

**Parameters**

- `messageApiKey` (string) — API key for the chat completion endpoint. Any placeholder value works for local LLM servers that don't require authentication.
- `opts` (object, optional, default: `{}`) — Client options.
  - `opts.model` (string, optional, default: `'gpt-5.6'`) — Chat completion model. The minimum supported OpenAI model is GPT-5.6.
  - `opts.instructions` (string, optional) — Base developer instructions.
  - `opts.enableSecurityInstructions` (boolean, optional, default: `true`) — Append security instructions to the base instructions.
  - `opts.baseURL` (string, optional) — Base URL of the chat completion endpoint. Set this to use a local OpenAI-compatible LLM server (e.g. vMLX) instead of OpenAI.

---

## Instance Methods

<MemberHeading
  id="chat"
  depth="3"
  name="chat"
  sig="chat(
	memory: Memory,
	player: string,
	message: string,
): Promise.<{reply: string, confidenceScore: number}>"
/>

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/message-client-js/#L84" sourceLabel="message-client.js:84" />

Send a message to the chat completion endpoint and return the generated reply.

**Parameters**

- `memory` ([Memory](/mineflayer-chatgpt/doc/jsdoc/memory)) — Per-player conversation memory.
- `player` (string) — Player name or id.
- `message` (string) — Player message.

**Returns**

- `Promise.<{reply: string, confidenceScore: number}>` — Reply and confidence score.

<MemberHeading id="parsestructuredreply" depth="3" name="_parseStructuredReply" sig="_parseStructuredReply(message: object): Object" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/message-client-js/#L154" sourceLabel="message-client.js:154" />

Parse and validate a structured reply returned by the model.

The API enforces the JSON schema for supported models. Validation here keeps failures explicit when an OpenAI-compatible endpoint does not.

**Parameters**

- `message` (object) — OpenAI completion message.

**Returns**

- `Object` — Structured reply.
