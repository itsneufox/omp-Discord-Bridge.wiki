# Native API

## Includes and naming

New scripts use:
```pawn
#include <discord-bridge>
```

Natives and callbacks use `DBR_*`, tags use `Discord*`, and constants use
`DISCORD_*`. The old `Discord*` native names shown in earlier wiki revisions
are not the current primary API.

Legacy scripts can use `discord-connector.inc` or `discord-dcc-compat.inc` from
[omp-Discord-Bridge-compat](https://github.com/itsneufox/omp-Discord-Bridge-compat).
These adapters are distributed separately from the bridge and both load the primary include. See
[DCC compatibility](DCC-Compatibility) for supported functions and callback differences.

## Handles and cache

Handles are local Pawn cells backed by Discord IDs; they are not the snowflake
strings themselves. Use `DBR_Get*ID` to retrieve a Discord ID. Save IDs rather
than handles across server restarts.

`DBR_Find*ByID` can resolve a handle before the gateway cache knows the entity.
Getters read the cache and return `0` when the data is unavailable. Use the
appropriate `DBR_Fetch*` native to load data through REST.

## Asynchronous results

REST natives enqueue work. An accepted request is not confirmation that Discord
has completed it. Completion callbacks run later on the server thread.

For primary natives with `callback[], format[], {Float, _}:...`, the result
entity is the first callback argument, followed by your supplied arguments.
A failed request passes `0`. Format letters: `d/i/f/b` for cells, `s` for strings,
`a` for an array followed by its size, and `r` for a reference to global data.
DCC callbacks preserve their legacy contract; see [DCC compatibility](DCC-Compatibility).

Failed REST actions routed through the action API report
`DBR_OnActionFail(action[], http_status, error_code, message[])`. Network or TLS
failures may have HTTP status `0`. Check the server log for failures from other requests.
See [Queues and rate limits](Queues-and-Rate-Limits) for scheduling and capacity.

## Ownership

Sending consumes embeds, message builders and modals, including when the send
call fails. Components attached to a parent, builder or modal belong to it.
Only unattached components can be destroyed separately. Make a fresh builder
or embed for another send.

Use `DBR_SetMessagePersistent` to retain a cached message and `DBR_ForgetMessage`
to release its local cache entry. `DBR_DeleteMessage` deletes the Discord message.

## Types and constants

The following definitions come from the current include:

```pawn
#define DISCORD_INVALID_CHANNEL DiscordChannel:0
#define DISCORD_INVALID_USER DiscordUser:0
#define DISCORD_INVALID_ROLE DiscordRole:0
#define DISCORD_INVALID_GUILD DiscordGuild:0
#define DISCORD_INVALID_MESSAGE DiscordMessage:0
#define DISCORD_INVALID_INTERACTION DiscordInteraction:0
#define DISCORD_INVALID_COMMAND DiscordCommand:0
#define DISCORD_INVALID_COMMAND_OPTION DiscordCommandOption:0
#define DISCORD_INVALID_COMPONENT DiscordComponent:0
#define DISCORD_INVALID_MESSAGE_BUILDER DiscordMessageBuilder:0
#define DISCORD_INVALID_MODAL DiscordModal:0
#define DISCORD_INVALID_EMBED DiscordEmbed:0

#define DISCORD_ID_SIZE (20 + 1)
#define DISCORD_USERNAME_SIZE (32 + 1)
#define DISCORD_NICKNAME_SIZE (32 + 1)
#define DISCORD_EMOJI_NAME_SIZE (32 + 1)
#define DISCORD_COMMAND_NAME_SIZE (32 + 1)
#define DISCORD_CUSTOM_ID_SIZE (100 + 1)
#define DISCORD_MESSAGE_SIZE (2000 + 1)
#define DISCORD_URL_SIZE (512 + 1)
#define DISCORD_TIMESTAMP_SIZE (32 + 1)
```
## Enumerations

```pawn
enum DiscordChannelType
{
	DISCORD_GUILD_TEXT = 0,
	DISCORD_DM = 1,
	DISCORD_GUILD_VOICE = 2,
	DISCORD_GROUP_DM = 3,
	DISCORD_GUILD_CATEGORY = 4,
	DISCORD_GUILD_NEWS = 5,
	DISCORD_GUILD_STORE = 6,
	DISCORD_GUILD_NEWS_THREAD = 10,
	DISCORD_GUILD_PUBLIC_THREAD = 11,
	DISCORD_GUILD_PRIVATE_THREAD = 12,
	DISCORD_GUILD_STAGE_VOICE = 13,
	DISCORD_GUILD_DIRECTORY = 14,
	DISCORD_GUILD_FORUM = 15,
	DISCORD_GUILD_MEDIA = 16
};

enum DiscordUserPresenceStatus
{
	DISCORD_PRESENCE_INVALID = 0,
	DISCORD_PRESENCE_ONLINE = 1,
	DISCORD_PRESENCE_IDLE = 2,
	DISCORD_PRESENCE_DO_NOT_DISTURB = 3,
	DISCORD_PRESENCE_OFFLINE = 4
};

enum DiscordBotPresenceStatus
{
	DISCORD_BOT_PRESENCE_INVALID = 0,
	DISCORD_BOT_PRESENCE_ONLINE,
	DISCORD_BOT_PRESENCE_IDLE,
	DISCORD_BOT_PRESENCE_DO_NOT_DISTURB,
	DISCORD_BOT_PRESENCE_INVISIBLE,
	DISCORD_BOT_PRESENCE_OFFLINE
};

enum DiscordActivityType
{
	DISCORD_ACTIVITY_PLAYING = 0,
	DISCORD_ACTIVITY_STREAMING = 1,
	DISCORD_ACTIVITY_LISTENING = 2,
	DISCORD_ACTIVITY_WATCHING = 3,
	DISCORD_ACTIVITY_CUSTOM = 4,
	DISCORD_ACTIVITY_COMPETING = 5
};

enum DiscordMessageReactionType
{
	DISCORD_REACTION_ADD = 0,
	DISCORD_REACTION_REMOVE,
	DISCORD_REACTION_REMOVE_ALL,
	DISCORD_REACTION_REMOVE_EMOJI
};

enum DiscordInteractionType
{
	DISCORD_INTERACTION_PING = 1,
	DISCORD_INTERACTION_COMMAND = 2,
	DISCORD_INTERACTION_COMPONENT = 3,
	DISCORD_INTERACTION_AUTOCOMPLETE = 4,
	DISCORD_INTERACTION_MODAL_SUBMIT = 5
};

enum DiscordCommandType
{
	DISCORD_COMMAND_SLASH = 1,
	DISCORD_COMMAND_USER = 2,
	DISCORD_COMMAND_MESSAGE = 3
};

enum DiscordCommandOptionType
{
	DISCORD_OPTION_SUBCOMMAND = 1,
	DISCORD_OPTION_SUBCOMMAND_GROUP = 2,
	DISCORD_OPTION_STRING = 3,
	DISCORD_OPTION_INTEGER = 4,
	DISCORD_OPTION_BOOLEAN = 5,
	DISCORD_OPTION_USER = 6,
	DISCORD_OPTION_CHANNEL = 7,
	DISCORD_OPTION_ROLE = 8,
	DISCORD_OPTION_MENTIONABLE = 9,
	DISCORD_OPTION_NUMBER = 10,
	DISCORD_OPTION_ATTACHMENT = 11
};

enum DiscordComponentType
{
	DISCORD_COMPONENT_ACTION_ROW = 1,
	DISCORD_COMPONENT_BUTTON = 2,
	DISCORD_COMPONENT_STRING_SELECT = 3,
	DISCORD_COMPONENT_TEXT_INPUT = 4,
	DISCORD_COMPONENT_USER_SELECT = 5,
	DISCORD_COMPONENT_ROLE_SELECT = 6,
	DISCORD_COMPONENT_MENTIONABLE_SELECT = 7,
	DISCORD_COMPONENT_CHANNEL_SELECT = 8,
	DISCORD_COMPONENT_SECTION = 9,
	DISCORD_COMPONENT_TEXT_DISPLAY = 10,
	DISCORD_COMPONENT_THUMBNAIL = 11,
	DISCORD_COMPONENT_MEDIA_GALLERY = 12,
	DISCORD_COMPONENT_FILE = 13,
	DISCORD_COMPONENT_SEPARATOR = 14,
	DISCORD_COMPONENT_CONTAINER = 17,
	DISCORD_COMPONENT_LABEL = 18,
	DISCORD_COMPONENT_FILE_UPLOAD = 19
};

enum DiscordButtonStyle
{
	DISCORD_BUTTON_PRIMARY = 1,
	DISCORD_BUTTON_SECONDARY = 2,
	DISCORD_BUTTON_SUCCESS = 3,
	DISCORD_BUTTON_DANGER = 4,
	DISCORD_BUTTON_LINK = 5,
	DISCORD_BUTTON_PREMIUM = 6
};

enum DiscordSelectMenuType
{
	DISCORD_SELECT_STRING = 3,
	DISCORD_SELECT_USER = 5,
	DISCORD_SELECT_ROLE = 6,
	DISCORD_SELECT_MENTIONABLE = 7,
	DISCORD_SELECT_CHANNEL = 8
};

enum DiscordSelectDefaultType
{
	DISCORD_SELECT_DEFAULT_USER = 1,
	DISCORD_SELECT_DEFAULT_ROLE = 2,
	DISCORD_SELECT_DEFAULT_CHANNEL = 3
};

enum DiscordTextInputStyle
{
	DISCORD_TEXT_INPUT_SHORT = 1,
	DISCORD_TEXT_INPUT_PARAGRAPH = 2
};

enum DiscordSeparatorSpacing
{
	DISCORD_SPACING_SMALL = 1,
	DISCORD_SPACING_LARGE = 2
};

// Permission bit indexes, used by DBR_HasInteractionPermission.
enum DiscordPermission
{
	DISCORD_PERMISSION_CREATE_INVITE = 0,
	DISCORD_PERMISSION_KICK_MEMBERS = 1,
	DISCORD_PERMISSION_BAN_MEMBERS = 2,
	DISCORD_PERMISSION_ADMINISTRATOR = 3,
	DISCORD_PERMISSION_MANAGE_CHANNELS = 4,
	DISCORD_PERMISSION_MANAGE_GUILD = 5,
	DISCORD_PERMISSION_ADD_REACTIONS = 6,
	DISCORD_PERMISSION_VIEW_AUDIT_LOG = 7,
	DISCORD_PERMISSION_VIEW_CHANNEL = 10,
	DISCORD_PERMISSION_SEND_MESSAGES = 11,
	DISCORD_PERMISSION_MANAGE_MESSAGES = 13,
	DISCORD_PERMISSION_EMBED_LINKS = 14,
	DISCORD_PERMISSION_ATTACH_FILES = 15,
	DISCORD_PERMISSION_READ_HISTORY = 16,
	DISCORD_PERMISSION_MENTION_EVERYONE = 17,
	DISCORD_PERMISSION_CONNECT = 20,
	DISCORD_PERMISSION_SPEAK = 21,
	DISCORD_PERMISSION_MUTE_MEMBERS = 22,
	DISCORD_PERMISSION_DEAFEN_MEMBERS = 23,
	DISCORD_PERMISSION_MOVE_MEMBERS = 24,
	DISCORD_PERMISSION_CHANGE_NICKNAME = 26,
	DISCORD_PERMISSION_MANAGE_NICKNAMES = 27,
	DISCORD_PERMISSION_MANAGE_ROLES = 28,
	DISCORD_PERMISSION_MANAGE_WEBHOOKS = 29,
	DISCORD_PERMISSION_MODERATE_MEMBERS = 40
};

// Values for DBR_SetCommandPermissions.
#define DISCORD_COMMAND_EVERYONE ""
#define DISCORD_COMMAND_ADMINISTRATORS "8"
#define DISCORD_COMMAND_MODERATORS "1099511627776"
```
