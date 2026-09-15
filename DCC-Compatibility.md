# DCC compatibility

Install `discord-connector.inc` and `discord-dcc-compat.inc` from
[omp-Discord-Bridge-compat](https://github.com/itsneufox/omp-Discord-Bridge-compat)
alongside the bridge's `discord-bridge.inc`, then use the matching bridge binary:
```pawn
#include <discord-connector>
// Alternatively: #include <discord-dcc-compat>
```

Recompile legacy scripts against these includes. They load `discord-bridge.inc`
and adapt supported `DCC_*` calls to the `DBR_*` API. Existing compiled AMX files
are not covered by this source-compatibility contract.

## Callback differences

Primary result callbacks receive the result handle first. DCC result callbacks
receive only their original caller-supplied arguments. During a DCC callback,
use the appropriate `DCC_GetCreatedMessage`, `DCC_GetCreatedGuildChannel`,
`DCC_GetCreatedGuildRole` or `DCC_GetCreatedPrivateChannel` getter. These getters
return `0` outside the matching callback.

DCC event names alias the corresponding `DBR_On*` public; do not define both
spellings for the same event. See [Callbacks](Callbacks).

## Scope and differences

This is source compatibility for the declarations provided below, not an
identical implementation of the original plugin. Discriminator and interaction
mention getters are supported through the following counterparts.

| DCC function | Bridge counterpart |
| --- | --- |
| `DCC_GetUserDiscriminator` | `DBR_GetUserDiscriminator` |
| `DCC_GetInteractionMentionCount` | `DBR_GetInteractionMentionCount` |
| `DCC_GetInteractionMention` | `DBR_GetInteractionMention` |

The discriminator getter returns the cached string unchanged, including `"0"`
when supplied by Discord. It returns `0` if the user is not cached or the output
cannot be written.

Mention getters scan string command options, including nested subcommands, for
`<@id>` and `<@!id>`. They preserve encounter order and duplicates. Role mentions,
channel mentions and typed user options are excluded. The count getter succeeds
with a count of `0` when a valid interaction contains no mentions. The indexed
getter uses a zero-based offset and returns a user handle even when that user is
not cached; fetch the user before reading uncached profile data. Invalid or expired
interaction handles, invalid offsets and invalid output references return `0`.

This extends the original connector's mention handling, which inspected its first
string option in guild commands and used cached users. It is not a byte-for-byte
reproduction of that parser.

`DCC_CreateCommand` creates a chat-input command with an optional string option
named `arguments`. `DCC_GetInteractionContent` reads that option. Check the stock
adapters below before migrating commands that rely on other behavior.

The outbound REST queue holds **8,192 tasks**, matching the original connector's
8,192-entry request capacity. The bridge reuses HTTP connections and defers blocked
buckets while processing ready ones. Retry handling and network deadlines differ;
see [Queues and rate limits](Queues-and-Rate-Limits).

## Supported compatibility declarations

The declarations and adapters below are copied from the separate compatibility
include. `= DBR_*` identifies the native implementation used by the compiled call;
`DBR_DCC_*` targets are internal adapters, not the primary API for new scripts.

```pawn
#define DCC_Channel DiscordChannel
#define DCC_User DiscordUser
#define DCC_Role DiscordRole
#define DCC_Guild DiscordGuild
#define DCC_Message DiscordMessage
#define DCC_Embed DiscordEmbed
#define DCC_Emoji DiscordEmoji
#define DCC_Command DiscordCommand
#define DCC_Interaction DiscordInteraction
#define DCC_MessageReactionType DiscordMessageReactionType



enum DCC_ChannelType
{
	GUILD_TEXT = 0,
	DM = 1,
	GUILD_VOICE = 2,
	GROUP_DM = 3,
	GUILD_CATEGORY = 4,
	GUILD_NEWS = 5,
	GUILD_STORE = 6,
	GUILD_NEWS_THREAD = 10,
	GUILD_PUBLIC_THREAD = 11,
	GUILD_PRIVATE_THREAD = 12,
	GUILD_STAGE_VOICE = 13,
	GUILD_DIRECTORY = 14,
	GUILD_FORUM = 15,
	GUILD_MEDIA = 16
};

enum DCC_UserPresenceStatus
{
	INVALID = 0,
	ONLINE = 1,
	IDLE = 2,
	DO_NOT_DISTURB = 3,
	OFFLINE = 4
};

enum DCC_BotPresenceStatus
{
	INVALID = 0,
	ONLINE,
	IDLE,
	DO_NOT_DISTURB,
	INVISIBLE,
	OFFLINE
};

#define REACTION_ADD DISCORD_REACTION_ADD
#define REACTION_REMOVE DISCORD_REACTION_REMOVE
#define REACTION_REMOVE_ALL DISCORD_REACTION_REMOVE_ALL
#define REACTION_REMOVE_EMOJI DISCORD_REACTION_REMOVE_EMOJI

#define DCC_INVALID_CHANNEL DCC_Channel:0
#define DCC_INVALID_USER DCC_User:0
#define DCC_INVALID_ROLE DCC_Role:0
#define DCC_INVALID_GUILD DCC_Guild:0

#define DCC_ID_SIZE (20 + 1)
#define DCC_USERNAME_SIZE (32 + 1)
#define DCC_NICKNAME_SIZE (32 + 1)
#define DCC_EMOJI_NAME_SIZE (32 + 1)
#define DCC_COMMAND_SIZE (32 + 1)
#define DCC_COMMAND_DESCRIPTION_SIZE (32 + 1)

// natives
//  channels
native DCC_Channel:DCC_FindChannelByName(const channel_name[]) = DBR_FindChannelByName;
native DCC_Channel:DCC_FindChannelById(const channel_id[]) = DBR_FindChannelByID;

native DCC_GetChannelId(DCC_Channel:channel, dest[DCC_ID_SIZE], max_size = sizeof dest) = DBR_GetChannelID;
native DCC_GetChannelType(DCC_Channel:channel, &DCC_ChannelType:type) = DBR_GetChannelType;
native DCC_GetChannelGuild(DCC_Channel:channel, &DCC_Guild:guild) = DBR_GetChannelGuild;
native DCC_GetChannelName(DCC_Channel:channel, dest[], max_size = sizeof dest) = DBR_GetChannelName;
native DCC_GetChannelTopic(DCC_Channel:channel, dest[], max_size = sizeof dest) = DBR_GetChannelTopic;
native DCC_GetChannelPosition(DCC_Channel:channel, &position) = DBR_GetChannelPosition;
native DCC_IsChannelNsfw(DCC_Channel:channel, &bool:is_nsfw) = DBR_IsChannelNsfw;
native DCC_GetChannelParentCategory(DCC_Channel:channel, &DCC_Channel:category) = DBR_GetChannelParentCategory;

native DCC_SendChannelMessage(DCC_Channel:channel, const message[], const callback[] = "", const format[] = "", {Float, _}:...) = DBR_DCC_SendChannelMessage;
native DCC_SetChannelName(DCC_Channel:channel, const name[]) = DBR_SetChannelName;
native DCC_SetChannelTopic(DCC_Channel:channel, const topic[]) = DBR_SetChannelTopic;
native DCC_SetChannelPosition(DCC_Channel:channel, position) = DBR_SetChannelPosition;
native DCC_SetChannelNsfw(DCC_Channel:channel, bool:is_nsfw) = DBR_SetChannelNsfw;
native DCC_SetChannelParentCategory(DCC_Channel:channel, DCC_Channel:parent_category) = DBR_SetChannelParentCategory;
native DCC_DeleteChannel(DCC_Channel:channel) = DBR_DeleteChannel;


// messages
native DCC_GetMessageId(DCC_Message:message, dest[DCC_ID_SIZE], max_size = DCC_ID_SIZE) = DBR_GetMessageID;
native DCC_GetMessageChannel(DCC_Message:message, &DCC_Channel:channel) = DBR_GetMessageChannel;
native DCC_GetMessageAuthor(DCC_Message:message, &DCC_User:author) = DBR_GetMessageAuthor;
native DCC_GetMessageContent(DCC_Message:message, dest[], max_size = sizeof dest) = DBR_GetMessageContent;
native DCC_IsMessageTts(DCC_Message:message, &bool:is_tts) = DBR_IsMessageTTS;
native DCC_IsMessageMentioningEveryone(DCC_Message:message, &bool:mentions_everyone) = DBR_IsMessageMentioningEveryone;
native DCC_GetMessageUserMentionCount(DCC_Message:message, &mentioned_user_count) = DBR_GetMessageUserMentionCount;
native DCC_GetMessageUserMention(DCC_Message:message, offset, &DCC_User:mentioned_user) = DBR_GetMessageUserMention;
native DCC_GetMessageRoleMentionCount(DCC_Message:message, &mentioned_role_count) = DBR_GetMessageRoleMentionCount;
native DCC_GetMessageRoleMention(DCC_Message:message, offset, &DCC_Role:mentioned_role) = DBR_GetMessageRoleMention;

native DCC_DeleteMessage(DCC_Message:message) = DBR_DeleteMessage;

native DCC_Message:DCC_GetCreatedMessage() = DBR_DCC_GetCreatedMessage; // for use in DCC_SendChannelMessage result callback

native DCC_DeleteInternalMessage(DCC_Message:message) = DBR_ForgetMessage; // This deletes a stored message, this DOES NOT delete it on discord, this is for persistent messages.

native DCC_EditMessage(DCC_Message:message, const content[], DCC_Embed:embed = DCC_Embed:0) = DBR_EditMessage;

native DCC_SetMessagePersistent(DCC_Message:message, bool:persistent) = DBR_SetMessagePersistent;
native DCC_CacheChannelMessage(const channel_id[DCC_ID_SIZE], const message_id[DCC_ID_SIZE], const callback[] = "", const format[] = "", {Float, _}:...) = DBR_DCC_CacheChannelMessage;
//  users
native DCC_User:DCC_FindUserByName(const user_name[], const user_discriminator[]) = DBR_FindUserByName;
native DCC_User:DCC_FindUserById(const user_id[]) = DBR_FindUserByID;

native DCC_GetUserName(DCC_User:user, dest[DCC_USERNAME_SIZE], max_size = sizeof dest) = DBR_GetUserName;
native DCC_GetUserDiscriminator(DCC_User:user, dest[], max_size = sizeof dest) = DBR_GetUserDiscriminator;
native DCC_GetUserId(DCC_User:user, dest[DCC_ID_SIZE], max_size = DCC_ID_SIZE) = DBR_GetUserID;
native DCC_IsUserBot(DCC_User:user, &bool:is_bot) = DBR_IsUserBot;
native DCC_IsUserVerified(DCC_User:user, &bool:is_verified) = DBR_IsUserVerified;


//  roles
native DCC_Role:DCC_FindRoleByName(DCC_Guild:guild, const role_name[]) = DBR_FindRoleByName;
native DCC_Role:DCC_FindRoleById(const role_id[]) = DBR_FindRoleByID;

native DCC_GetRoleId(DCC_Role:role, dest[DCC_ID_SIZE], max_size = sizeof dest) = DBR_GetRoleID;
native DCC_GetRoleName(DCC_Role:role, dest[], max_size = sizeof dest) = DBR_GetRoleName;
native DCC_GetRoleColor(DCC_Role:role, &color) = DBR_GetRoleColour;
native DCC_GetRoleColour(DCC_Role:role, &colour) = DBR_GetRoleColour; // for our British mates
native DCC_GetRolePermissions(DCC_Role:role, &perm_high, &perm_low) = DBR_GetRolePermissions; // 64 bit integer
native DCC_IsRoleHoist(DCC_Role:role, &bool:is_hoist) = DBR_IsRoleHoist;
native DCC_GetRolePosition(DCC_Role:role, &position) = DBR_GetRolePosition;
native DCC_IsRoleMentionable(DCC_Role:role, &bool:is_mentionable) = DBR_IsRoleMentionable;


//  guilds
native DCC_Guild:DCC_FindGuildByName(const guild_name[]) = DBR_FindGuildByName;
native DCC_Guild:DCC_FindGuildById(const guild_id[]) = DBR_FindGuildByID;

native DCC_GetGuildId(DCC_Guild:guild, dest[DCC_ID_SIZE], max_size = sizeof dest) = DBR_GetGuildID;
native DCC_GetGuildName(DCC_Guild:guild, dest[], max_size = sizeof dest) = DBR_GetGuildName;
native DCC_GetGuildOwnerId(DCC_Guild:guild, dest[DCC_ID_SIZE], max_size = sizeof dest) = DBR_GetGuildOwnerID;
native DCC_GetGuildRole(DCC_Guild:guild, offset, &DCC_Role:role) = DBR_GetGuildRole;
native DCC_GetGuildRoleCount(DCC_Guild:guild, &count) = DBR_GetGuildRoleCount;
native DCC_GetGuildMember(DCC_Guild:guild, offset, &DCC_User:user) = DBR_GetGuildMember;
native DCC_GetGuildMemberCount(DCC_Guild:guild, &count) = DBR_GetGuildMemberCount;
native DCC_GetGuildMemberVoiceChannel(DCC_Guild:guild, DCC_User:user, &DCC_Channel:channel) = DBR_GetGuildMemberVoiceChannel;
native DCC_GetGuildMemberNickname(DCC_Guild:guild, DCC_User:user, dest[DCC_NICKNAME_SIZE], max_size = sizeof dest) = DBR_GetGuildMemberNickname;
native DCC_GetGuildMemberRole(DCC_Guild:guild, DCC_User:user, offset, &DCC_Role:role) = DBR_GetGuildMemberRole;
native DCC_GetGuildMemberRoleCount(DCC_Guild:guild, DCC_User:user, &count) = DBR_GetGuildMemberRoleCount;
native DCC_HasGuildMemberRole(DCC_Guild:guild, DCC_User:user, DCC_Role:role, &bool:has_role) = DBR_HasGuildMemberRole;
native DCC_GetGuildMemberStatus(DCC_Guild:guild, DCC_User:user, &DCC_UserPresenceStatus:status) = DBR_GetGuildMemberStatus;
native DCC_GetGuildChannel(DCC_Guild:guild, offset, &DCC_Channel:channel) = DBR_GetGuildChannel;
native DCC_GetGuildChannelCount(DCC_Guild:guild, &count) = DBR_GetGuildChannelCount;
native DCC_GetAllGuilds(DCC_Guild:dest[], max_size = sizeof dest) = DBR_GetAllGuilds;

native DCC_SetGuildName(DCC_Guild:guild, const name[]) = DBR_SetGuildName;
native DCC_CreateGuildChannel(DCC_Guild:guild, const name[], DCC_ChannelType:type, const callback[] = "", const format[] = "", {Float, _}:...) = DBR_DCC_CreateGuildChannel;
native DCC_Channel:DCC_GetCreatedGuildChannel() = DBR_DCC_GetCreatedGuildChannel;
native DCC_SetGuildMemberNickname(DCC_Guild:guild, DCC_User:user, const nickname[], const reason[] = "") = DBR_SetGuildMemberNickname;
native DCC_SetGuildMemberVoiceChannel(DCC_Guild:guild, DCC_User:user, DCC_Channel:channel, const reason[] = "") = DBR_SetGuildMemberVoiceChannel;
native DCC_AddGuildMemberRole(DCC_Guild:guild, DCC_User:user, DCC_Role:role, const reason[] = "") = DBR_AddGuildMemberRole;
native DCC_RemoveGuildMemberRole(DCC_Guild:guild, DCC_User:user, DCC_Role:role, const reason[] = "") = DBR_RemoveGuildMemberRole;
native DCC_RemoveGuildMember(DCC_Guild:guild, DCC_User:user, const reason[] = "") = DBR_KickGuildMember; // kicks the user from the server
native DCC_CreateGuildMemberBan(DCC_Guild:guild, DCC_User:user, const reason[] = "", delete_message_seconds = 0) = DBR_BanGuildMember;
native DCC_RemoveGuildMemberBan(DCC_Guild:guild, DCC_User:user, const reason[] = "") = DBR_UnbanGuildMember;
native DCC_SetGuildRolePosition(DCC_Guild:guild, DCC_Role:role, position) = DBR_SetGuildRolePosition;
native DCC_SetGuildRoleName(DCC_Guild:guild, DCC_Role:role, const name[]) = DBR_SetGuildRoleName;
native DCC_SetGuildRolePermissions(DCC_Guild:guild, DCC_Role:role, perm_high, perm_low) = DBR_SetGuildRolePermissions;
native DCC_SetGuildRoleColor(DCC_Guild:guild, DCC_Role:role, color) = DBR_SetGuildRoleColour;
native DCC_SetGuildRoleHoist(DCC_Guild:guild, DCC_Role:role, bool:hoist) = DBR_SetGuildRoleHoist;
native DCC_SetGuildRoleMentionable(DCC_Guild:guild, DCC_Role:role, bool:mentionable) = DBR_SetGuildRoleMentionable;
native DCC_CreateGuildRole(DCC_Guild:guild, const name[], const callback[] = "", const format[] = "", {Float, _}:...) = DBR_DCC_CreateGuildRole;
native DCC_Role:DCC_GetCreatedGuildRole() = DBR_DCC_GetCreatedGuildRole;
native DCC_DeleteGuildRole(DCC_Guild:guild, DCC_Role:role) = DBR_DeleteGuildRole;

// bot
native DCC_BotPresenceStatus:DCC_GetBotPresenceStatus() = DBR_GetBotPresenceStatus;

native DCC_TriggerBotTypingIndicator(DCC_Channel:channel) = DBR_TriggerBotTypingIndicator;
native DCC_SetBotNickname(DCC_Guild:guild, const nickname[]) = DBR_SetBotNickname;
stock DCC_ClearBotNickname(DCC_Guild:guild)
{
	return DCC_SetBotNickname(guild, "");
}
native DCC_CreatePrivateChannel(DCC_User:user, const callback[], const format[] = "", {Float, _}:...) = DBR_DCC_CreatePrivateChannel;
native DCC_Channel:DCC_GetCreatedPrivateChannel() = DBR_DCC_GetCreatedPrivateChannel;
native DCC_SetBotPresenceStatus(DCC_BotPresenceStatus:status) = DBR_SetBotPresenceStatus;
native DCC_SetBotActivity(const name[], activity_type = 0, const url[] = "") = DBR_SetBotActivity;
stock DCC_ClearBotActivity()
{
	return DCC_SetBotActivity("");
}


// misc
native DCC_EscapeMarkdown(const src[], dest[], max_size = sizeof dest) = DBR_EscapeMarkdown;

// embedded messages
native DCC_Embed:DCC_CreateEmbed(const title[] = "", const description[] = "", const url[] = "", const timestamp[] = "", color = 0, const footer_text[] = "", const footer_icon_url[] = "", const thumbnail_url[] = "", const image_url[] = "") = DBR_CreateEmbed;
native DCC_DeleteEmbed(DCC_Embed:embed) = DBR_DeleteEmbed;
native DCC_SendChannelEmbedMessage(DCC_Channel:channel, DCC_Embed:embed, const message[] = "", const callback[] = "", const format[] = "", {Float, _}:...) = DBR_DCC_SendChannelEmbedMessage;
native DCC_AddEmbedField(DCC_Embed:embed, const name[], const value[], bool:inline = false) = DBR_AddEmbedField;
native DCC_SetEmbedTitle(DCC_Embed:embed, const title[]) = DBR_SetEmbedTitle;
native DCC_SetEmbedDescription(DCC_Embed:embed, const description[]) = DBR_SetEmbedDescription;
native DCC_SetEmbedUrl(DCC_Embed:embed, const url[]) = DBR_SetEmbedURL;
native DCC_SetEmbedTimestamp(DCC_Embed:embed, const timestamp[]) = DBR_SetEmbedTimestamp;
native DCC_SetEmbedColor(DCC_Embed:embed, color) = DBR_SetEmbedColour;
native DCC_SetEmbedColour(DCC_Embed:embed, colour) = DBR_SetEmbedColour; // oi m8
native DCC_SetEmbedFooter(DCC_Embed:embed, const footer_text[], const footer_icon_url[] = "") = DBR_SetEmbedFooter;
native DCC_SetEmbedThumbnail(DCC_Embed:embed, const thumbnail_url[]) = DBR_SetEmbedThumbnail;
native DCC_SetEmbedImage(DCC_Embed:embed, const image_url[]) = DBR_SetEmbedImage;

// emoji
native DCC_Emoji:DCC_CreateEmoji(const name[DCC_EMOJI_NAME_SIZE], const snowflake[DCC_ID_SIZE] = "") = DBR_CreateEmoji;
native DCC_DeleteEmoji(DCC_Emoji:emoji) = DBR_DeleteEmoji;
native DCC_GetEmojiName(DCC_Emoji:emoji, dest[DCC_EMOJI_NAME_SIZE], maxlen = DCC_EMOJI_NAME_SIZE) = DBR_GetEmojiName;

// reaction
native DCC_CreateReaction(DCC_Message:message, DCC_Emoji:reaction_emoji) = DBR_CreateReaction;
native DCC_DeleteMessageReaction(DCC_Message:message, DCC_Emoji:reaction_emoji = DCC_Emoji:0) = DBR_DeleteMessageReaction; // if reaction_emoji is 0 (default value) this will delete ALL of the reactions on the message.

// commands
native DCC_DeleteCommand(DCC_Command:command) = DBR_DestroyCommand;

// interactions
native DCC_GetInteractionChannel(DCC_Interaction:interaction, &DCC_Channel:channel) = DBR_GetInteractionChannel;
native DCC_GetInteractionGuild(DCC_Interaction:interaction, &DCC_Guild:guild) = DBR_GetInteractionGuild;
native DCC_SendInteractionEmbed(DCC_Interaction:interaction, DCC_Embed:embed, const message[] = "", bool:ephemeral = false) = DBR_RespondInteractionEmbed;
native DCC_SendInteractionMessage(DCC_Interaction:interaction, const message[] = "", bool:ephemeral = false) = DBR_RespondInteraction;


// Gateway callbacks retain the DCC source spelling.
#define DCC_OnReady DBR_OnReady
#define DCC_OnDisconnected DBR_OnDisconnected
#define DCC_OnChannelCreate DBR_OnChannelCreate
#define DCC_OnChannelUpdate DBR_OnChannelUpdate
#define DCC_OnChannelDelete DBR_OnChannelDelete
#define DCC_OnMessageCreate DBR_OnMessageCreate
#define DCC_OnMessageDelete DBR_OnMessageDelete
#define DCC_OnMessageReaction DBR_OnMessageReaction
#define DCC_OnUserUpdate DBR_OnUserUpdate
#define DCC_OnGuildCreate DBR_OnGuildCreate
#define DCC_OnGuildUpdate DBR_OnGuildUpdate
#define DCC_OnGuildDelete DBR_OnGuildDelete
#define DCC_OnGuildMemberAdd DBR_OnGuildMemberAdd
#define DCC_OnGuildMemberUpdate DBR_OnGuildMemberUpdate
#define DCC_OnGuildMemberVoiceUpdate DBR_OnGuildMemberVoiceUpdate
#define DCC_OnGuildMemberRemove DBR_OnGuildMemberRemove
#define DCC_OnGuildRoleCreate DBR_OnGuildRoleCreate
#define DCC_OnGuildRoleUpdate DBR_OnGuildRoleUpdate
#define DCC_OnGuildRoleDelete DBR_OnGuildRoleDelete

// DCC slash commands expose a single optional text argument named "arguments".
stock DCC_Command:DCC_CreateCommand(const command_name[DCC_COMMAND_SIZE], const description[DCC_COMMAND_DESCRIPTION_SIZE], const callback[], bool:allow_everyone = true, DCC_Guild:guild = DCC_INVALID_GUILD)
{
	new DCC_Command:command = DBR_CreateCommand(command_name, description, guild, callback);
	if (command == DiscordCommand:0) return command;
	if (DBR_AddCommandOption(command, DISCORD_OPTION_STRING, "arguments", "just type") == DISCORD_INVALID_COMMAND_OPTION ||
		!DBR_SetCommandPermissions(command, allow_everyone ? "" : "0"))
	{
		DBR_DestroyCommand(command);
		return DiscordCommand:0;
	}
	return command;
}

// Text mentions in string command options; offsets are zero-based.
// Preserves encounter order and duplicates, including uncached users.
native DCC_GetInteractionMentionCount(DCC_Interaction:interaction, &mentioned_user_count) = DBR_GetInteractionMentionCount;
native DCC_GetInteractionMention(DCC_Interaction:interaction, offset, &DCC_User:mentioned_user) = DBR_GetInteractionMention;

stock DCC_GetInteractionContent(DCC_Interaction:interaction, dest[], max_size = sizeof dest)
{
	// The optional argument may be absent; legacy DCC returns an empty string.
	if (max_size <= 0) return 0;
	dest[0] = 0;
	new id[DISCORD_ID_SIZE];
	if (!DBR_GetInteractionID(interaction, id)) return 0;
	DBR_GetInteractionOptionString(interaction, "arguments", dest, max_size);
	return 1;
}
```
