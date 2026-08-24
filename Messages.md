# Messages

Message handles refer to objects in the process-local gateway or REST cache.
Use the `Discord*` declarations below for new scripts. [DCC compatibility](DCC-Compatibility)
lists the names used by existing DCC scripts.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Discord* API

```pawn
native CacheDiscordChannelMessage(const channel_id[DISCORD_ID_SIZE], const message_id[DISCORD_ID_SIZE], const callback[] = "", const format[] = "", {Float, _}:...);
native GetDiscordMessageID(DiscordMessage:message, dest[DISCORD_ID_SIZE], max_size = DISCORD_ID_SIZE);
native GetDiscordMessageChannel(DiscordMessage:message, &DiscordChannel:channel);
native GetDiscordMessageAuthor(DiscordMessage:message, &DiscordUser:author);
native GetDiscordMessageContent(DiscordMessage:message, dest[], max_size = sizeof dest);
native IsDiscordMessageTTS(DiscordMessage:message, &bool:is_tts);
native IsDiscordMessageMentioningEveryone(DiscordMessage:message, &bool:mentions_everyone);
native GetDiscordMessageUserMentionCount(DiscordMessage:message, &mentioned_user_count);
native GetDiscordMessageUserMention(DiscordMessage:message, offset, &DiscordUser:mentioned_user);
native GetDiscordMessageRoleMentionCount(DiscordMessage:message, &mentioned_role_count);
native GetDiscordMessageRoleMention(DiscordMessage:message, offset, &DiscordRole:mentioned_role);
native DiscordMessage:GetDiscordCreatedMessage();
native DeleteDiscordInternalMessage(DiscordMessage:message);
native DeleteDiscordMessage(DiscordMessage:message);
native EditDiscordMessage(DiscordMessage:message, const content[], DiscordEmbed:embed = DiscordEmbed:0);
native SetDiscordMessagePersistent(DiscordMessage:message, bool:persistent);
```

`CacheDiscordChannelMessage` queues a REST fetch. Its callback and format
parameters use the same contract as the DCC compatibility name.

Message content follows Discord's 2,000-character limit. Getters return `0`
when the handle or output address is invalid.

## Legacy DCC forms

These declarations are for existing DCC scripts. New scripts use the primary
declarations above.

```pawn
native DCC_GetMessageId(DCC_Message:message, dest[DCC_ID_SIZE], max_size = DCC_ID_SIZE);
native DCC_GetMessageChannel(DCC_Message:message, &DCC_Channel:channel);
native DCC_GetMessageAuthor(DCC_Message:message, &DCC_User:author);
native DCC_GetMessageContent(DCC_Message:message, dest[], max_size = sizeof dest);
native DCC_IsMessageTts(DCC_Message:message, &bool:is_tts);
native DCC_IsMessageMentioningEveryone(DCC_Message:message, &bool:mentions_everyone);
native DCC_GetMessageUserMentionCount(DCC_Message:message, &mentioned_user_count);
native DCC_GetMessageUserMention(DCC_Message:message, offset, &DCC_User:mentioned_user);
native DCC_GetMessageRoleMentionCount(DCC_Message:message, &mentioned_role_count);
native DCC_GetMessageRoleMention(DCC_Message:message, offset, &DCC_Role:mentioned_role);

native DCC_DeleteMessage(DCC_Message:message);
native DCC_Message:DCC_GetCreatedMessage();
native DCC_DeleteInternalMessage(DCC_Message:message);
native DCC_EditMessage(DCC_Message:message, const content[], DCC_Embed:embed = DCC_Embed:0);
native DCC_SetMessagePersistent(DCC_Message:message, bool:persistent);
native DCC_CacheChannelMessage(const channel_id[DCC_ID_SIZE], const message_id[DCC_ID_SIZE], const callback[] = "", const format[] = "", {Float, _}:...);
```

Mention offsets start at `0`. `DCC_CacheChannelMessage` invokes its callback
after the worker receives the message. The callback can use
`DCC_GetCreatedMessage`.

Messages returned by send and cache callbacks are temporary. Call
`SetDiscordMessagePersistent` during the callback to keep the message in the
local cache. `GetDiscordCreatedMessage` is valid only while that callback
runs. The DCC spellings have the same lifetime rules.
