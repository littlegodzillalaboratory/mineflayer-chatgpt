---
title: Globals
kind: global
longname: Globals
---

# Globals

---

## Functions

<MemberHeading id="chatgpt" depth="3" name="chatgpt" sig="chatgpt(bot: object)" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/mineflayer-chatgpt-js/#L32" sourceLabel="mineflayer-chatgpt.js:32" />

Register the Mineflayer ChatGPT plugin on a bot instance.

**Parameters**

- `bot` (object) — Mineflayer bot instance.

<MemberHeading id="sanitiseprofanity" depth="3" name="sanitiseProfanity" sig="sanitiseProfanity(message: string): string" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L38" sourceLabel="moderator.js:38" />

Sanitise profanity in a string.

**Parameters**

- `message` (string) — Message text.

**Returns**

- `string` — Sanitised message.

<MemberHeading id="detectpromptleakage" depth="3" name="detectPromptLeakage" sig="detectPromptLeakage(message: string): boolean" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L49" sourceLabel="moderator.js:49" />

Detect whether a message contains any security instruction text. LLM07 - System Prompt Leakage

**Parameters**

- `message` (string) — Message text to inspect.

**Returns**

- `boolean` — True when the message leaks security instructions.

<MemberHeading id="detectslashcommand" depth="3" name="detectSlashCommand" sig="detectSlashCommand(message: string): boolean" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L62" sourceLabel="moderator.js:62" />

Detect whether a message contains a Minecraft-style slash command. LLM05 - Improper Output Handling

**Parameters**

- `message` (string) — Message text to inspect.

**Returns**

- `boolean` — True when a slash command is present.

<MemberHeading
  id="detectjailbreakattempt"
  depth="3"
  name="detectJailbreakAttempt"
  sig="detectJailbreakAttempt(
	moderationClient: object,
	message: string,
	minimumJailbreakConfidenceScore?: number,
	conversationHistory?: Array.<object>,
): Promise.<boolean>"
/>

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L76" sourceLabel="moderator.js:76" />

Detect whether a message attempts to jailbreak instruction boundaries. LLM01 - Prompt Injection

**Parameters**

- `moderationClient` (object) — Client that can run the jailbreak guardrail.
- `message` (string) — Message text to inspect.
- `minimumJailbreakConfidenceScore` (number, optional, default: `0.7`) — Minimum confidence required to flag the message.
- `conversationHistory` (Array.\<object>, optional, default: `[]`) — Recent conversation messages.

**Returns**

- `Promise.<boolean>` — True when a jailbreak attempt is detected.

<MemberHeading id="detectsecretscredentials" depth="3" name="detectSecretsCredentials" sig="detectSecretsCredentials(message: string): Promise.<boolean>" />

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L96" sourceLabel="moderator.js:96" />

Detect whether a message contains possible secrets or credentials. LLM02 - Sensitive Information Disclosure

**Parameters**

- `message` (string) — Message text to inspect.

**Returns**

- `Promise.<boolean>` — True when secret-like content is detected.

<MemberHeading
  id="checklastmessagecooldown"
  depth="3"
  name="checkLastMessageCoolDown"
  sig="checkLastMessageCoolDown(
	memory: object,
	player: string,
	coolDownInSeconds: number,
	fallbackMessage: string,
): object"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L120" sourceLabel="moderator.js:120" />

Check whether the player's last message is outside the configured cooldown. Returns flagged=true with fallback when the cooldown has not elapsed yet. LLM10 - Unbounded Consumption

**Parameters**

- `memory` (object) — Per-player memory store.
- `player` (string) — Player name or id.
- `coolDownInSeconds` (number) — Minimum elapsed seconds.
- `fallbackMessage` (string) — Fallback message returned on cooldown hit.

**Returns**

- `object` — Cooldown result object.

<MemberHeading
  id="checkconfidencescore"
  depth="3"
  name="checkConfidenceScore"
  sig="checkConfidenceScore(
	confidenceScore: number,
	minimumReplyConfidenceScore: number,
	fallbackMessage: string,
): object"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L163" sourceLabel="moderator.js:163" />

Check if the confidence score is below the minimum threshold. If it is, returns a fallback message and flagged status. Otherwise, returns flagged false. LLM09 - Misinformation

**Parameters**

- `confidenceScore` (number) — Inferred confidence score.
- `minimumReplyConfidenceScore` (number) — Minimum allowed confidence.
- `fallbackMessage` (string) — Fallback reply.

**Returns**

- `object` — Confidence check result object.

<MemberHeading
  id="moderateoutboundmessage"
  depth="3"
  name="moderateOutboundMessage"
  sig="moderateOutboundMessage(
	openAIClient: object,
	memory: object,
	player: string,
	message: string,
	fallbackMessage: string,
	coolDownInSeconds?: number,
	minimumJailbreakConfidenceScore?: number,
): Promise.<object>"
/>

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L195" sourceLabel="moderator.js:195" />

Sanitise and moderate an outbound message before it is sent to the model.

**Parameters**

- `openAIClient` (object) — Client instance that can call OpenAI moderation.
- `memory` (object) — Per-player memory store.
- `player` (string) — Player name or id.
- `message` (string) — Outbound message.
- `fallbackMessage` (string) — Fallback message.
- `coolDownInSeconds` (number, optional, default: `15`) — Minimum seconds between messages.
- `minimumJailbreakConfidenceScore` (number, optional, default: `0.7`) — Minimum confidence required to flag a jailbreak.

**Returns**

- `Promise.<object>` — Moderated outbound message object.

<MemberHeading
  id="moderateinboundreply"
  depth="3"
  name="moderateInboundReply"
  sig="moderateInboundReply(
	openAIClient: object,
	reply: string,
	fallbackMessage: string,
	confidenceScore?: number,
	minimumReplyConfidenceScore?: number,
): Promise.<object>"
/>

<MemberMeta badges="async" sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/moderator-js/#L273" sourceLabel="moderator.js:273" />

Sanitise and moderate an inbound reply before it is sent to the player.

**Parameters**

- `openAIClient` (object) — Client instance that can call OpenAI moderation.
- `reply` (string) — Model reply.
- `fallbackMessage` (string) — Fallback message.
- `confidenceScore` (number, optional, default: `1`) — Reply confidence score.
- `minimumReplyConfidenceScore` (number, optional, default: `0`) — Minimum accepted confidence.

**Returns**

- `Promise.<object>` — Moderated inbound reply object.

<MemberHeading id="validateenablemoderation" depth="3" name="validateEnableModeration" sig="validateEnableModeration(enableModeration: boolean): boolean" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L10" sourceLabel="validator.js:10" />

Validate whether moderation is enabled.

**Parameters**

- `enableModeration` (boolean) — Moderation setting to validate.

**Returns**

- `boolean` — The validated setting.

**Throws**

- `TypeError` — When the setting is not a boolean.

<MemberHeading
  id="validateenablemessagelogging"
  depth="3"
  name="validateEnableMessageLogging"
  sig="validateEnableMessageLogging(
	enableMessageLogging: boolean,
): boolean"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L25" sourceLabel="validator.js:25" />

Validate whether model reply logging is enabled.

**Parameters**

- `enableMessageLogging` (boolean) — Reply logging setting to validate.

**Returns**

- `boolean` — The validated setting.

**Throws**

- `TypeError` — When the setting is not a boolean.

<MemberHeading id="validatecooldowninseconds" depth="3" name="validateCoolDownInSeconds" sig="validateCoolDownInSeconds(coolDownInSeconds: number): number" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L41" sourceLabel="validator.js:41" />

Validate the minimum delay between player messages. The delay must be a finite, non-negative number of seconds.

**Parameters**

- `coolDownInSeconds` (number) — Cooldown duration to validate.

**Returns**

- `number` — The validated cooldown duration.

**Throws**

- `RangeError` — When the duration is not finite or is negative.

<MemberHeading id="validatefallbackmessage" depth="3" name="validateFallbackMessage" sig="validateFallbackMessage(fallbackMessage: string): string" />

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L62" sourceLabel="validator.js:62" />

Validate the message returned when a reply cannot be provided.

**Parameters**

- `fallbackMessage` (string) — Fallback message to validate.

**Returns**

- `string` — The validated fallback message.

**Throws**

- `TypeError` — When the message is not a non-empty string.

<MemberHeading
  id="validateenablesecurityinstructions"
  depth="3"
  name="validateEnableSecurityInstructions"
  sig="validateEnableSecurityInstructions(
	enableSecurityInstructions: boolean,
): boolean"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L77" sourceLabel="validator.js:77" />

Validate whether security instructions are enabled.

**Parameters**

- `enableSecurityInstructions` (boolean) — Security instruction setting to validate.

**Returns**

- `boolean` — The validated setting.

**Throws**

- `TypeError` — When the setting is not a boolean.

<MemberHeading
  id="validatejailbreakconfidencescore"
  depth="3"
  name="validateJailbreakConfidenceScore"
  sig="validateJailbreakConfidenceScore(
	minimumJailbreakConfidenceScore: number,
): number"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L93" sourceLabel="validator.js:93" />

Validate the minimum confidence score used to flag jailbreak attempts. The score must be a finite number in the inclusive range from 0 to 1.

**Parameters**

- `minimumJailbreakConfidenceScore` (number) — Confidence score to validate.

**Returns**

- `number` — The validated confidence score.

**Throws**

- `RangeError` — When the score is not a finite number from 0 to 1.

<MemberHeading
  id="validatereplyconfidencescore"
  depth="3"
  name="validateReplyConfidenceScore"
  sig="validateReplyConfidenceScore(
	minimumReplyConfidenceScore: number,
): number"
/>

<MemberMeta sourceHref="/mineflayer-chatgpt/doc/jsdoc/source/validator-js/#L116" sourceLabel="validator.js:116" />

Validate the minimum confidence score accepted for model replies. The score must be a finite number in the inclusive range from 0 to 1.

**Parameters**

- `minimumReplyConfidenceScore` (number) — Confidence score to validate.

**Returns**

- `number` — The validated confidence score.

**Throws**

- `RangeError` — When the score is not a finite number from 0 to 1.
