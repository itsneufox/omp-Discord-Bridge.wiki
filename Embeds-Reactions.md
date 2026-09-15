# Embeds, reactions and bot controls

Sending consumes an embed. Recreate it before another send. Message reaction
functions are on [Messages](Messages). Rich components and message builders are
on [Commands and interactions](Commands-Interactions).
## Embeds

```pawn
native DiscordEmbed:DBR_CreateEmbed(const title[] = "", const description[] = "", const url[] = "", const timestamp[] = "", colour = 0, const footer_text[] = "", const footer_icon_url[] = "", const thumbnail_url[] = "", const image_url[] = "");
native DBR_DeleteEmbed(DiscordEmbed:embed);
native DBR_AddEmbedField(DiscordEmbed:embed, const name[], const value[], bool:inline = false);
native DBR_ClearEmbedFields(DiscordEmbed:embed);
native DBR_SetEmbedTitle(DiscordEmbed:embed, const title[]);
native DBR_SetEmbedDescription(DiscordEmbed:embed, const description[]);
native DBR_SetEmbedURL(DiscordEmbed:embed, const url[]);
// ISO 8601, for example "2026-01-31T18:00:00Z".
native DBR_SetEmbedTimestamp(DiscordEmbed:embed, const timestamp[]);
native DBR_SetEmbedColour(DiscordEmbed:embed, colour);
native DBR_SetEmbedColor(DiscordEmbed:embed, color) = DBR_SetEmbedColour;
native DBR_SetEmbedAuthor(DiscordEmbed:embed, const name[], const url[] = "", const icon_url[] = "");
native DBR_SetEmbedFooter(DiscordEmbed:embed, const footer_text[], const footer_icon_url[] = "");
native DBR_SetEmbedThumbnail(DiscordEmbed:embed, const thumbnail_url[]);
native DBR_SetEmbedImage(DiscordEmbed:embed, const image_url[]);
// Consumes the embed.  callback(DiscordMessage:message, ...)
native DBR_SendChannelEmbedMessage(DiscordChannel:channel, DiscordEmbed:embed, const message[] = "", const callback[] = "", const format[] = "", {Float, _}:...);
```

## Bot

```pawn
native DiscordUser:DBR_GetBotUser();
native DiscordBotPresenceStatus:DBR_GetBotPresenceStatus();
native DBR_SetBotPresenceStatus(DiscordBotPresenceStatus:status);
// Streaming activities use `url`; custom activities show `name` as the status text.
native DBR_SetBotActivity(const name[], DiscordActivityType:type = DISCORD_ACTIVITY_PLAYING, const url[] = "");
native DBR_SetBotNickname(DiscordGuild:guild, const nickname[]);
native DBR_SetBotUsername(const username[]);
// A png/jpg/gif/webp path (also looked up in scriptfiles/) or a data URI; "" removes it.
native DBR_SetBotAvatar(const image[]);
native DBR_SetBotBanner(const image[]);
native DBR_SetBotDescription(const description[]);

stock DBR_ClearBotActivity()
{
	return DBR_SetBotActivity("");
}

stock DBR_ClearBotNickname(DiscordGuild:guild)
{
	return DBR_SetBotNickname(guild, "");
}
```
