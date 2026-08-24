# Embeds, emoji, reactions, and bot controls

The primary API exposes `Discord*` names for emoji, reactions, embeds, and bot
controls. The DCC forms remain available for scripts using the older
compatibility contract. See [DCC compatibility](DCC-Compatibility) for the
legacy include and full name map.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Primary emoji and reaction names

```pawn
native DiscordEmoji:CreateDiscordEmoji(const name[DISCORD_EMOJI_NAME_SIZE], const snowflake[DISCORD_ID_SIZE] = "");
native DeleteDiscordEmoji(DiscordEmoji:emoji);
native GetDiscordEmojiName(DiscordEmoji:emoji, dest[DISCORD_EMOJI_NAME_SIZE], maxlen = DISCORD_EMOJI_NAME_SIZE);

native CreateDiscordReaction(DiscordMessage:message, DiscordEmoji:reaction_emoji);
native DeleteDiscordMessageReaction(DiscordMessage:message, DiscordEmoji:reaction_emoji = DiscordEmoji:0);
```

Passing a zero emoji handle to `DeleteDiscordMessageReaction` removes every
reaction from the message. A non-zero handle removes that emoji's reaction.

## Primary bot controls and utility natives

```pawn
native DiscordBotPresenceStatus:GetDiscordBotPresenceStatus();
native TriggerDiscordBotTypingIndicator(DiscordChannel:channel);
native SetDiscordBotNickname(DiscordGuild:guild, const nickname[]);
stock ClearDiscordBotNickname(DiscordGuild:guild)
{
	return SetDiscordBotNickname(guild, "");
}
native DiscordChannel:CreateDiscordPrivateChannel(DiscordUser:user, const callback[], const format[] = "", {Float, _}:...);
native DiscordChannel:GetDiscordCreatedPrivateChannel();
native SetDiscordBotPresenceStatus(DiscordBotPresenceStatus:status);
native SetDiscordBotActivity(const name[]);
stock ClearDiscordBotActivity()
{
	return SetDiscordBotActivity("");
}

native EscapeDiscordMarkdown(const src[], dest[], max_size = sizeof dest);
```

`CreateDiscordPrivateChannel` invokes its callback after Discord creates the
DM. Use `GetDiscordCreatedPrivateChannel` inside that callback.

## Primary embeds

```pawn
native DiscordEmbed:CreateDiscordEmbed(const title[] = "", const description[] = "", const url[] = "", const timestamp[] = "", color = 0, const footer_text[] = "", const footer_icon_url[] = "", const thumbnail_url[] = "", const image_url[] = "");
native DeleteDiscordEmbed(DiscordEmbed:embed);
native SendDiscordChannelEmbedMessage(DiscordChannel:channel, DiscordEmbed:embed, const message[] = "", const callback[] = "", const format[] = "", {Float, _}:...);
native AddDiscordEmbedField(DiscordEmbed:embed, const name[], const value[], bool:inline = false);
native SetDiscordEmbedTitle(DiscordEmbed:embed, const title[]);
native SetDiscordEmbedDescription(DiscordEmbed:embed, const description[]);
native SetDiscordEmbedURL(DiscordEmbed:embed, const url[]);
native SetDiscordEmbedTimestamp(DiscordEmbed:embed, const timestamp[]);
native SetDiscordEmbedColor(DiscordEmbed:embed, color);
native SetDiscordEmbedColour(DiscordEmbed:embed, colour) = SetDiscordEmbedColor;
native SetDiscordEmbedFooter(DiscordEmbed:embed, const footer_text[], const footer_icon_url[] = "");
native SetDiscordEmbedThumbnail(DiscordEmbed:embed, const thumbnail_url[]);
native SetDiscordEmbedImage(DiscordEmbed:embed, const image_url[]);
```

## DCC compatibility bot controls

```pawn
native DCC_BotPresenceStatus:DCC_GetBotPresenceStatus();
native DCC_TriggerBotTypingIndicator(DCC_Channel:channel);
native DCC_SetBotNickname(DCC_Guild:guild, const nickname[]);
stock DCC_ClearBotNickname(DCC_Guild:guild)
{
	return DCC_SetBotNickname(guild, "");
}
native DCC_CreatePrivateChannel(DCC_User:user, const callback[], const format[] = "", {Float, _}:...);
native DCC_Channel:DCC_GetCreatedPrivateChannel();
native DCC_SetBotPresenceStatus(DCC_BotPresenceStatus:status);
native DCC_SetBotActivity(const name[]);
stock DCC_ClearBotActivity()
{
	return DCC_SetBotActivity("");
}

native DCC_EscapeMarkdown(const src[], dest[], max_size = sizeof dest);
```

`DCC_CreatePrivateChannel` invokes its callback after Discord creates the DM.
Use `DCC_GetCreatedPrivateChannel` inside that callback.

## DCC compatibility embeds

```pawn
native DCC_Embed:DCC_CreateEmbed(const title[] = "", const description[] = "", const url[] = "", const timestamp[] = "", color = 0, const footer_text[] = "", const footer_icon_url[] = "", const thumbnail_url[] = "", const image_url[] = "");
native DCC_DeleteEmbed(DCC_Embed:embed);
native DCC_SendChannelEmbedMessage(DCC_Channel:channel, DCC_Embed:embed, const message[] = "", const callback[] = "", const format[] = "", {Float, _}:...);
native DCC_AddEmbedField(DCC_Embed:embed, const name[], const value[], bool:inline = false);
native DCC_SetEmbedTitle(DCC_Embed:embed, const title[]);
native DCC_SetEmbedDescription(DCC_Embed:embed, const description[]);
native DCC_SetEmbedUrl(DCC_Embed:embed, const url[]);
native DCC_SetEmbedTimestamp(DCC_Embed:embed, const timestamp[]);
native DCC_SetEmbedColor(DCC_Embed:embed, color);
native DCC_SetEmbedColour(DCC_Embed:embed, colour) = DCC_SetEmbedColor;
native DCC_SetEmbedFooter(DCC_Embed:embed, const footer_text[], const footer_icon_url[] = "");
native DCC_SetEmbedThumbnail(DCC_Embed:embed, const thumbnail_url[]);
native DCC_SetEmbedImage(DCC_Embed:embed, const image_url[]);
```

An embed handle is consumed by `DCC_SendChannelEmbedMessage`,
`DCC_EditMessage`, or `DCC_SendInteractionEmbed`. Delete an embed that you do
not send.
