---
title: ModerationClient
kind: class
longname: ModerationClient
description: OpenAI moderation client wrapper.
---

# ModerationClient

<SourceLink href="/mineflayer-chatgpt/doc/jsdoc/source/moderation-client-js/#L13" label="moderation-client.js:13" />

OpenAI moderation client wrapper.

---

## Constructor

<Signature code="new ModerationClient(moderationApiKey: string): ModerationClient" />

Initializes a new moderation client.

**Parameters**

- `moderationApiKey` (string) — OpenAI API key used for the moderation endpoint.

---

## Instance Methods

<MemberHeading id="createguardrailllm" depth="3" name="_createGuardrailLlm" sig="_createGuardrailLlm(): object" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderation-client-js/#L34" sourceLabel="moderation-client.js:34" />

Create the OpenAI client adapter used by LLM-based guardrails.

OpenAI Guardrails currently adds a temperature to GPT-5 requests. GPT-5.6 uses reasoning by default and does not accept that parameter, so the adapter removes it before forwarding the request.

**Returns**

- `object` — OpenAI-compatible client for guardrail execution.

<MemberHeading id="normalizeopenaierror" depth="3" name="_normalizeOpenAIError" sig="_normalizeOpenAIError(error: unknown): Error" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderation-client-js/#L55" sourceLabel="moderation-client.js:55" />

Convert OpenAI and guardrail execution failures to a consistent error.

**Parameters**

- `error` (unknown) — Error raised by OpenAI or OpenAI Guardrails.

**Returns**

- `Error` — Normalized error.

<MemberHeading
  id="detectjailbreakattempt"
  depth="3"
  name="detectJailbreakAttempt"
  sig="detectJailbreakAttempt(
	message: string,
	minimumJailbreakConfidenceScore?: number,
	conversationHistory?: Array.<object>,
): Promise.<boolean>"
/>

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderation-client-js/#L79" sourceLabel="moderation-client.js:79" />

Use OpenAI Guardrails to detect a jailbreak attempt.

**Parameters**

- `message` (string) — Message text to inspect.
- `minimumJailbreakConfidenceScore` (number, optional, default: `0.7`) — Minimum confidence required to flag the message.
- `conversationHistory` (Array.\<object>, optional, default: `[]`) — Recent conversation messages.

**Returns**

- `Promise.<boolean>` — True when the jailbreak tripwire is triggered.

<MemberHeading id="moderate" depth="3" name="moderate" sig="moderate(message: string): Promise.<object>" />

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderation-client-js/#L115" sourceLabel="moderation-client.js:115" />

Use OpenAI's moderation API to check if the message violates content policy.

**Parameters**

- `message` (string) — Message text to moderate.

**Returns**

- `Promise.<object>` — Moderation result object.
