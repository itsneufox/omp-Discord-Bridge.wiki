# Connection and channels

A configured token connects the bot automatically. Token priority is
`DISCORD_BOT_TOKEN` in the environment, then `discord_bot_token` in configuration,
then the token passed to `DBR_ConnectBot`. A configured token takes precedence
over a script's connection request.

Gateway intents select events to receive. Privileged intents also need to be
enabled in the Discord Developer Portal. Channel slowmode is a Discord channel
setting; it is separate from the bridge's [REST queue](Queues-and-Rate-Limits).

Channel mutation natives enqueue requests. Use callbacks and server logs to
check completion or failure.
## Connection

```pawn
// Gateway intents choose which events Discord sends to the bot.  Combine them
// with |, for example DISCORD_INTENT_GUILDS | DISCORD_INTENT_GUILD_MESSAGES.
// Intents marked [privileged] must also be enabled in the Discord Developer
// Portal (Bot tab > Privileged Gateway Intents), otherwise Discord refuses the
// connection.
enum DiscordIntent (<<= 1)
{
	DISCORD_INTENT_GUILDS = 1,                  // servers, channels and roles (needed by almost everything)
	DISCORD_INTENT_GUILD_MEMBERS,               // [privileged] member list, joins, leaves and updates
	DISCORD_INTENT_GUILD_MODERATION,            // bans and audit log entries
	DISCORD_INTENT_GUILD_EXPRESSIONS,           // emojis, stickers and soundboard sounds
	DISCORD_INTENT_GUILD_INTEGRATIONS,          // integration updates
	DISCORD_INTENT_GUILD_WEBHOOKS,              // webhook updates
	DISCORD_INTENT_GUILD_INVITES,               // invite creation and deletion
	DISCORD_INTENT_GUILD_VOICE_STATES,          // voice channel joins, leaves and moves
	DISCORD_INTENT_GUILD_PRESENCES,             // [privileged] online status and activities
	DISCORD_INTENT_GUILD_MESSAGES,              // messages sent in servers
	DISCORD_INTENT_GUILD_MESSAGE_REACTIONS,     // reactions in servers
	DISCORD_INTENT_GUILD_MESSAGE_TYPING,        // typing indicators in servers
	DISCORD_INTENT_DIRECT_MESSAGES,             // direct messages to the bot
	DISCORD_INTENT_DIRECT_MESSAGE_REACTIONS,    // reactions in direct messages
	DISCORD_INTENT_DIRECT_MESSAGE_TYPING,       // typing indicators in direct messages
	DISCORD_INTENT_MESSAGE_CONTENT,             // [privileged] text, embeds and attachments of messages
	DISCORD_INTENT_GUILD_SCHEDULED_EVENTS,      // scheduled events
	DISCORD_INTENT_AUTOMOD_CONFIG = 1048576,    // AutoMod rule changes
	DISCORD_INTENT_AUTOMOD_EXECUTION,           // AutoMod actions
	DISCORD_INTENT_GUILD_MESSAGE_POLLS = 16777216, // poll votes in servers
	DISCORD_INTENT_DIRECT_MESSAGE_POLLS         // poll votes in direct messages
};

// No events at all.  Slash commands, buttons and modals still work.
#define DISCORD_INTENTS_NONE (DiscordIntent:0)
// The three intents that must be enabled in the Developer Portal.
#define DISCORD_INTENTS_PRIVILEGED (DISCORD_INTENT_GUILD_MEMBERS | DISCORD_INTENT_GUILD_PRESENCES | DISCORD_INTENT_MESSAGE_CONTENT)
// Every intent.  Requires the three privileged intents in the Developer Portal.
#define DISCORD_INTENTS_ALL (DiscordIntent:53608447)
// Every intent that works without touching the Developer Portal.
#define DISCORD_INTENTS_DEFAULT (DiscordIntent:53575421)

// Connects the bot from the gamemode.  A token set outside the script (the
// DISCORD_BOT_TOKEN environment variable or discord_bot_token in config.json /
// server.cfg) takes priority: the bot then connects by itself and this call is
// ignored with a warning.  Priority: environment variable > config > gamemode.
native bool:DBR_ConnectBot(const token[], DiscordIntent:intents = DISCORD_INTENTS_ALL);
native bool:DBR_IsConnected();
// Shuts the bot down: it goes offline on Discord right away and
// DBR_OnDisconnected is called if it was connected.  Safe in OnGameModeExit.
// Called inside a Discord callback (DBR_OnCommand, DBR_OnButton...), it
// happens when that callback returns.  Commands, handlers and handles are
// kept; DBR_ConnectBot reconnects and publishes the commands again.
// Returns 0 when no bot is running.
native DBR_DisconnectBot();

// Debug mode prints informational messages, such as application commands being
// published.  It is off by default; warnings and errors are always printed.
native DBR_SetDebugMode(bool:enabled);
native bool:DBR_IsDebugMode();

// How the script's strings are encoded.  ANSI (Windows-1252, the default)
// suits SA-MP and open.mp gamemodes with accents: text sent to Discord is
// converted to UTF-8, and text received from Discord is converted back, with
// characters Windows-1252 lacks (such as emojis) becoming '?'.  Choose UTF-8
// when the script's strings are UTF-8.
enum DiscordTextEncoding
{
	DISCORD_ENCODING_ANSI = 0,
	DISCORD_ENCODING_UTF8 = 1
};

native DBR_SetTextEncoding(DiscordTextEncoding:encoding);
native DiscordTextEncoding:DBR_GetTextEncoding();
```

## Channels

```pawn
native DiscordChannel:DBR_FindChannelByID(const channel_id[]);
native DiscordChannel:DBR_FindChannelByName(const channel_name[]);
native DiscordChannel:DBR_FindConfiguredChannel();
native DBR_FetchChannel(DiscordChannel:channel, const callback[], const format[] = "", {Float, _}:...);
native DBR_GetChannelID(DiscordChannel:channel, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetChannelType(DiscordChannel:channel, &DiscordChannelType:type);
native DBR_GetChannelGuild(DiscordChannel:channel, &DiscordGuild:guild);
native DBR_GetChannelName(DiscordChannel:channel, dest[], max_size = sizeof dest);
native DBR_GetChannelTopic(DiscordChannel:channel, dest[], max_size = sizeof dest);
native DBR_GetChannelPosition(DiscordChannel:channel, &position);
native DBR_IsChannelNsfw(DiscordChannel:channel, &bool:is_nsfw);
native DBR_GetChannelParentCategory(DiscordChannel:channel, &DiscordChannel:category);
native DBR_GetChannelSlowmode(DiscordChannel:channel, &seconds);
native DBR_SendChannelMessage(DiscordChannel:channel, const message[], const callback[] = "", const format[] = "", {Float, _}:...);
native DBR_SetChannelName(DiscordChannel:channel, const name[]);
native DBR_SetChannelTopic(DiscordChannel:channel, const topic[]);
native DBR_SetChannelPosition(DiscordChannel:channel, position);
native DBR_SetChannelNsfw(DiscordChannel:channel, bool:is_nsfw);
native DBR_SetChannelParentCategory(DiscordChannel:channel, DiscordChannel:parent_category);
native DBR_SetChannelSlowmode(DiscordChannel:channel, seconds);
native DBR_DeleteChannel(DiscordChannel:channel);
native DBR_TriggerBotTypingIndicator(DiscordChannel:channel);
```
