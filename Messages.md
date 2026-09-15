# Messages

Message getters read cached data. Fetch uncached messages through REST using
the functions below. Primary completion callbacks receive the resulting handle
first; DCC completion callbacks use their legacy result getters.

`DBR_SendChannelMessage` is listed on [Connection and channels](Connection-and-Channels).
For rich messages, see [message builders and components](Commands-Interactions).
For delayed delivery and queue capacity, see [Queues and rate limits](Queues-and-Rate-Limits).
## Messages

```pawn
// callback(DiscordMessage:message, ...)
native DBR_FetchMessage(DiscordChannel:channel, const message_id[], const callback[], const format[] = "", {Float, _}:...);
native DBR_GetMessageID(DiscordMessage:message, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetMessageChannel(DiscordMessage:message, &DiscordChannel:channel);
native DBR_GetMessageAuthor(DiscordMessage:message, &DiscordUser:author);
native DBR_GetMessageContent(DiscordMessage:message, dest[], max_size = sizeof dest);
native DBR_IsMessageTTS(DiscordMessage:message, &bool:is_tts);
native DBR_IsMessageMentioningEveryone(DiscordMessage:message, &bool:mentions_everyone);
native DBR_GetMessageUserMentionCount(DiscordMessage:message, &mentioned_user_count);
native DBR_GetMessageUserMention(DiscordMessage:message, offset, &DiscordUser:mentioned_user);
native DBR_GetMessageRoleMentionCount(DiscordMessage:message, &mentioned_role_count);
native DBR_GetMessageRoleMention(DiscordMessage:message, offset, &DiscordRole:mentioned_role);
// Messages are only cached while their callback runs unless persistent.
native DBR_SetMessagePersistent(DiscordMessage:message, bool:persistent);
native DBR_ForgetMessage(DiscordMessage:message);
native DBR_EditMessage(DiscordMessage:message, const content[], DiscordEmbed:embed = DISCORD_INVALID_EMBED);
native DBR_EditMessageWithBuilder(DiscordMessage:message, DiscordMessageBuilder:builder);
// callback(DiscordMessage:reply, ...)
native DBR_ReplyMessage(DiscordMessage:message, const content[], bool:mention_author = true, const callback[] = "", const format[] = "", {Float, _}:...);
native DBR_DeleteMessage(DiscordMessage:message);
native DBR_DeleteMessageByID(DiscordChannel:channel, const message_id[], const reason[] = "");
// Deletes up to 100 recent messages younger than 14 days.  callback(deleted_count, ...)
native DBR_BulkDeleteMessages(DiscordChannel:channel, amount, const callback[] = "", const format[] = "", {Float, _}:...);
native DBR_PinMessage(DiscordMessage:message);
native DBR_UnpinMessage(DiscordMessage:message);
native DBR_CrosspostMessage(DiscordMessage:message);
native DBR_EscapeMarkdown(const src[], dest[], max_size = sizeof dest);

native DiscordEmoji:DBR_CreateEmoji(const name[DISCORD_EMOJI_NAME_SIZE], const snowflake[DISCORD_ID_SIZE] = "");
native DBR_DeleteEmoji(DiscordEmoji:emoji);
native DBR_GetEmojiName(DiscordEmoji:emoji, dest[DISCORD_EMOJI_NAME_SIZE], max_size = sizeof dest);
// Consumes the emoji handle.
native DBR_CreateReaction(DiscordMessage:message, DiscordEmoji:reaction_emoji);
native DBR_DeleteMessageReaction(DiscordMessage:message, DiscordEmoji:reaction_emoji = DiscordEmoji:0);
```
