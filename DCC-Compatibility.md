# DCC compatibility

`DCC_*` names provide the drop-in compatibility layer for the older
`samp-discord-connector` plugin. The bridge registers those names with the
same handles and callback behavior as the primary `Discord*` API.

Use the primary include for new scripts:

```pawn
#include <discord-bridge>
```

Use either compatibility include for existing scripts:

```pawn
#include <discord-connector>
// or
#include <discord-dcc-compat>
```

If that script needs a feature marked `No DCC equivalent`, include
`<discord-bridge>` as well and call the primary `Discord*` native or callback.

The build also emits `discord-connector.inc` under the old filename, so an
existing script can keep its include and DCC names while changing the plugin
binary from `discord-connector` to `discord-bridge`.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Native name map

The first column is the primary native. The second column is the matching
drop-in DCC name. `No DCC equivalent` marks a primary-only feature.

### Connection and channels

| Primary native | DCC compatibility name |
| --- | --- |
| `ConnectDiscordBot` | No DCC equivalent |
| `IsDiscordConnected` | No DCC equivalent |
| `FindDiscordConfiguredChannel` | No DCC equivalent |
| `FindDiscordChannelByID` | `DCC_FindChannelById` |
| `FindDiscordChannelByName` | `DCC_FindChannelByName` |
| `GetDiscordChannelID` | `DCC_GetChannelId` |
| `GetDiscordChannelType` | `DCC_GetChannelType` |
| `GetDiscordChannelGuild` | `DCC_GetChannelGuild` |
| `GetDiscordChannelName` | `DCC_GetChannelName` |
| `GetDiscordChannelTopic` | `DCC_GetChannelTopic` |
| `GetDiscordChannelPosition` | `DCC_GetChannelPosition` |
| `IsDiscordChannelNsfw` | `DCC_IsChannelNsfw` |
| `GetDiscordChannelParentCategory` | `DCC_GetChannelParentCategory` |
| `SendDiscordChannelMessage` | `DCC_SendChannelMessage` |
| `SetDiscordChannelName` | `DCC_SetChannelName` |
| `SetDiscordChannelTopic` | `DCC_SetChannelTopic` |
| `SetDiscordChannelPosition` | `DCC_SetChannelPosition` |
| `SetDiscordChannelNsfw` | `DCC_SetChannelNsfw` |
| `SetDiscordChannelParentCategory` | `DCC_SetChannelParentCategory` |
| `DeleteDiscordChannel` | `DCC_DeleteChannel` |

### Users, guilds, roles, and members

| Primary native | DCC compatibility name |
| --- | --- |
| `FindDiscordUserByID` | `DCC_FindUserById` |
| `FindDiscordUserByName` | `DCC_FindUserByName` |
| `GetDiscordUserID` | `DCC_GetUserId` |
| `GetDiscordUserName` | `DCC_GetUserName` |
| `GetDiscordUserDiscriminator` | `DCC_GetUserDiscriminator` |
| `IsDiscordUserBot` | `DCC_IsUserBot` |
| `IsDiscordUserVerified` | `DCC_IsUserVerified` |
| `FindDiscordGuildByID` | `DCC_FindGuildById` |
| `FindDiscordGuildByName` | `DCC_FindGuildByName` |
| `GetDiscordGuildID` | `DCC_GetGuildId` |
| `GetDiscordGuildName` | `DCC_GetGuildName` |
| `GetDiscordGuildOwnerID` | `DCC_GetGuildOwnerId` |
| `FindDiscordRoleByID` | `DCC_FindRoleById` |
| `FindDiscordRoleByName` | `DCC_FindRoleByName` |
| `GetDiscordRoleID` | `DCC_GetRoleId` |
| `GetDiscordRoleName` | `DCC_GetRoleName` |
| `GetDiscordRoleColour` | `DCC_GetRoleColor` |
| `GetDiscordRolePermissions` | `DCC_GetRolePermissions` |
| `IsDiscordRoleHoist` | `DCC_IsRoleHoist` |
| `GetDiscordRolePosition` | `DCC_GetRolePosition` |
| `IsDiscordRoleMentionable` | `DCC_IsRoleMentionable` |
| `GetDiscordGuildRole` | `DCC_GetGuildRole` |
| `GetDiscordGuildRoleCount` | `DCC_GetGuildRoleCount` |
| `GetDiscordGuildMember` | `DCC_GetGuildMember` |
| `GetDiscordGuildMemberCount` | `DCC_GetGuildMemberCount` |
| `GetDiscordGuildMemberVoiceChannel` | `DCC_GetGuildMemberVoiceChannel` |
| `GetDiscordGuildMemberNickname` | `DCC_GetGuildMemberNickname` |
| `GetDiscordGuildMemberRole` | `DCC_GetGuildMemberRole` |
| `GetDiscordGuildMemberRoleCount` | `DCC_GetGuildMemberRoleCount` |
| `HasDiscordGuildMemberRole` | `DCC_HasGuildMemberRole` |
| `GetDiscordGuildMemberStatus` | `DCC_GetGuildMemberStatus` |
| `GetDiscordGuildChannel` | `DCC_GetGuildChannel` |
| `GetDiscordGuildChannelCount` | `DCC_GetGuildChannelCount` |
| `GetDiscordAllGuilds` | `DCC_GetAllGuilds` |
| `SetDiscordGuildName` | `DCC_SetGuildName` |
| `CreateDiscordGuildChannel` | `DCC_CreateGuildChannel` |
| `GetDiscordCreatedGuildChannel` | `DCC_GetCreatedGuildChannel` |
| `SetDiscordGuildMemberNickname` | `DCC_SetGuildMemberNickname` |
| `SetDiscordGuildMemberVoiceChannel` | `DCC_SetGuildMemberVoiceChannel` |
| `AddDiscordGuildMemberRole` | `DCC_AddGuildMemberRole` |
| `RemoveDiscordGuildMemberRole` | `DCC_RemoveGuildMemberRole` |
| `RemoveDiscordGuildMember` | `DCC_RemoveGuildMember` |
| `CreateDiscordGuildMemberBan` | `DCC_CreateGuildMemberBan` |
| `RemoveDiscordGuildMemberBan` | `DCC_RemoveGuildMemberBan` |
| `SetDiscordGuildRolePosition` | `DCC_SetGuildRolePosition` |
| `SetDiscordGuildRoleName` | `DCC_SetGuildRoleName` |
| `SetDiscordGuildRolePermissions` | `DCC_SetGuildRolePermissions` |
| `SetDiscordGuildRoleColour` | `DCC_SetGuildRoleColor` |
| `SetDiscordGuildRoleHoist` | `DCC_SetGuildRoleHoist` |
| `SetDiscordGuildRoleMentionable` | `DCC_SetGuildRoleMentionable` |
| `CreateDiscordGuildRole` | `DCC_CreateGuildRole` |
| `GetDiscordCreatedGuildRole` | `DCC_GetCreatedGuildRole` |
| `DeleteDiscordGuildRole` | `DCC_DeleteGuildRole` |

### Messages

| Primary native | DCC compatibility name |
| --- | --- |
| `CacheDiscordChannelMessage` | `DCC_CacheChannelMessage` |
| `GetDiscordMessageID` | `DCC_GetMessageId` |
| `GetDiscordMessageChannel` | `DCC_GetMessageChannel` |
| `GetDiscordMessageAuthor` | `DCC_GetMessageAuthor` |
| `GetDiscordMessageContent` | `DCC_GetMessageContent` |
| `IsDiscordMessageTTS` | `DCC_IsMessageTts` |
| `IsDiscordMessageMentioningEveryone` | `DCC_IsMessageMentioningEveryone` |
| `GetDiscordMessageUserMentionCount` | `DCC_GetMessageUserMentionCount` |
| `GetDiscordMessageUserMention` | `DCC_GetMessageUserMention` |
| `GetDiscordMessageRoleMentionCount` | `DCC_GetMessageRoleMentionCount` |
| `GetDiscordMessageRoleMention` | `DCC_GetMessageRoleMention` |
| `GetDiscordCreatedMessage` | `DCC_GetCreatedMessage` |
| `DeleteDiscordInternalMessage` | `DCC_DeleteInternalMessage` |
| `DeleteDiscordMessage` | `DCC_DeleteMessage` |
| `EditDiscordMessage` | `DCC_EditMessage` |
| `SetDiscordMessagePersistent` | `DCC_SetMessagePersistent` |

### Bot and utility natives

| Primary native | DCC compatibility name |
| --- | --- |
| `GetDiscordBotPresenceStatus` | `DCC_GetBotPresenceStatus` |
| `TriggerDiscordBotTypingIndicator` | `DCC_TriggerBotTypingIndicator` |
| `SetDiscordBotNickname` | `DCC_SetBotNickname` |
| `CreateDiscordPrivateChannel` | `DCC_CreatePrivateChannel` |
| `GetDiscordCreatedPrivateChannel` | `DCC_GetCreatedPrivateChannel` |
| `SetDiscordBotPresenceStatus` | `DCC_SetBotPresenceStatus` |
| `SetDiscordBotActivity` | `DCC_SetBotActivity` |
| `EscapeDiscordMarkdown` | `DCC_EscapeMarkdown` |

### Embeds

| Primary native | DCC compatibility name |
| --- | --- |
| `CreateDiscordEmbed` | `DCC_CreateEmbed` |
| `DeleteDiscordEmbed` | `DCC_DeleteEmbed` |
| `SendDiscordChannelEmbedMessage` | `DCC_SendChannelEmbedMessage` |
| `AddDiscordEmbedField` | `DCC_AddEmbedField` |
| `SetDiscordEmbedTitle` | `DCC_SetEmbedTitle` |
| `SetDiscordEmbedDescription` | `DCC_SetEmbedDescription` |
| `SetDiscordEmbedURL` | `DCC_SetEmbedUrl` |
| `SetDiscordEmbedTimestamp` | `DCC_SetEmbedTimestamp` |
| `SetDiscordEmbedColour` | `DCC_SetEmbedColor` |
| `SetDiscordEmbedFooter` | `DCC_SetEmbedFooter` |
| `SetDiscordEmbedThumbnail` | `DCC_SetEmbedThumbnail` |
| `SetDiscordEmbedImage` | `DCC_SetEmbedImage` |

### Emoji and reactions

| Primary native | DCC compatibility name |
| --- | --- |
| `CreateDiscordEmoji` | `DCC_CreateEmoji` |
| `DeleteDiscordEmoji` | `DCC_DeleteEmoji` |
| `GetDiscordEmojiName` | `DCC_GetEmojiName` |
| `CreateDiscordReaction` | `DCC_CreateReaction` |
| `DeleteDiscordMessageReaction` | `DCC_DeleteMessageReaction` |

### Commands and interactions

| Primary native | DCC compatibility name |
| --- | --- |
| `CreateDiscordCommand` | `DCC_CreateCommand` |
| `DeleteDiscordCommand` | `DCC_DeleteCommand` |
| `GetDiscordInteractionMentionCount` | `DCC_GetInteractionMentionCount` |
| `GetDiscordInteractionMention` | `DCC_GetInteractionMention` |
| `GetDiscordInteractionContent` | `DCC_GetInteractionContent` |
| `GetDiscordInteractionChannel` | `DCC_GetInteractionChannel` |
| `GetDiscordInteractionGuild` | `DCC_GetInteractionGuild` |
| `SendDiscordInteractionEmbed` | `DCC_SendInteractionEmbed` |
| `SendDiscordInteractionMessage` | `DCC_SendInteractionMessage` |

## Source-level aliases

The primary include uses the British spellings in the reference above. The
American spellings remain available as source-compatible aliases. The DCC
include keeps its old American names and also provides British aliases:

```pawn
native GetDiscordRoleColour(DiscordRole:role, &colour);
native GetDiscordRoleColor(DiscordRole:role, &color) = GetDiscordRoleColour;
native SetDiscordGuildRoleColour(DiscordGuild:guild, DiscordRole:role, colour);
native SetDiscordGuildRoleColor(DiscordGuild:guild, DiscordRole:role, color) = SetDiscordGuildRoleColour;
native SetDiscordEmbedColour(DiscordEmbed:embed, colour);
native SetDiscordEmbedColor(DiscordEmbed:embed, color) = SetDiscordEmbedColour;

stock ClearDiscordBotNickname(DiscordGuild:guild)
{
	return SetDiscordBotNickname(guild, "");
}

stock ClearDiscordBotActivity()
{
	return SetDiscordBotActivity("");
}
```

The compatibility include provides the equivalent legacy spellings:
`DCC_GetRoleColour`, `DCC_SetEmbedColour`, `DCC_ClearBotNickname`, and
`DCC_ClearBotActivity`.

## Callback aliases

See [Callbacks](Callbacks) for the full signatures. The bridge dispatches both
the primary `OnDiscord*` callback and its DCC counterpart when both publics
exist.

The [Callbacks](Callbacks) table marks `OnDiscordMessageUpdate` as having no
DCC equivalent.
