# Connection and channels

Use the `Discord*` declarations below for new scripts. [DCC compatibility](DCC-Compatibility)
lists the names used by existing `samp-discord-connector` scripts.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Discord* API

```pawn
native bool:ConnectDiscordBot(const token[], intents = 131071);
native bool:IsDiscordConnected();

native DiscordChannel:FindDiscordChannelByID(const channel_id[]);
native DiscordChannel:FindDiscordChannelByName(const channel_name[]);
native DiscordChannel:FindDiscordConfiguredChannel();

native GetDiscordChannelID(DiscordChannel:channel, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native GetDiscordChannelType(DiscordChannel:channel, &DiscordChannelType:type);
native GetDiscordChannelGuild(DiscordChannel:channel, &DiscordGuild:guild);
native GetDiscordChannelName(DiscordChannel:channel, dest[], max_size = sizeof dest);
native GetDiscordChannelTopic(DiscordChannel:channel, dest[], max_size = sizeof dest);
native GetDiscordChannelPosition(DiscordChannel:channel, &position);
native IsDiscordChannelNsfw(DiscordChannel:channel, &bool:is_nsfw);
native GetDiscordChannelParentCategory(DiscordChannel:channel, &DiscordChannel:category);
native SendDiscordChannelMessage(DiscordChannel:channel, const message[], const callback[] = "", const format[] = "", {Float, _}:...);
native SetDiscordChannelName(DiscordChannel:channel, const name[]);
native SetDiscordChannelTopic(DiscordChannel:channel, const topic[]);
native SetDiscordChannelPosition(DiscordChannel:channel, position);
native SetDiscordChannelNsfw(DiscordChannel:channel, bool:is_nsfw);
native SetDiscordChannelParentCategory(DiscordChannel:channel, DiscordChannel:parent_category);
native DeleteDiscordChannel(DiscordChannel:channel);
```

`ConnectDiscordBot` starts the gateway connection with the supplied bot token
and intent mask. The default intent mask is `131071`. `IsDiscordConnected`
reports the current gateway state.

`FindDiscordChannelByID` validates a Discord snowflake and creates a stable
local handle. The gateway can hydrate the channel after the lookup returns.
`FindDiscordChannelByName` searches the gateway cache.

`FindDiscordConfiguredChannel` reads `discord.channel_id` or its
`DCC_CHANNEL_ID` environment override. It falls back to the configured channel
name. The lookup does not perform a REST request.

Channel mutation natives queue REST requests. A return value of `1` means the
bridge accepted the work. Discord can complete the request later.
`SendDiscordChannelMessage` accepts the same callback and format arguments as
its DCC compatibility name.

## Legacy DCC forms

These declarations are for existing DCC scripts. New scripts use the primary
declarations above.

```pawn
native DCC_Channel:DCC_FindChannelByName(const channel_name[]);
native DCC_Channel:DCC_FindChannelById(const channel_id[]);

native DCC_GetChannelId(DCC_Channel:channel, dest[DCC_ID_SIZE], max_size = sizeof dest);
native DCC_GetChannelType(DCC_Channel:channel, &DCC_ChannelType:type);
native DCC_GetChannelGuild(DCC_Channel:channel, &DCC_Guild:guild);
native DCC_GetChannelName(DCC_Channel:channel, dest[], max_size = sizeof dest);
native DCC_GetChannelTopic(DCC_Channel:channel, dest[], max_size = sizeof dest);
native DCC_GetChannelPosition(DCC_Channel:channel, &position);
native DCC_IsChannelNsfw(DCC_Channel:channel, &bool:is_nsfw);
native DCC_GetChannelParentCategory(DCC_Channel:channel, &DCC_Channel:category);

native DCC_SendChannelMessage(DCC_Channel:channel, const message[], const callback[] = "", const format[] = "", {Float, _}:...);
native DCC_SetChannelName(DCC_Channel:channel, const name[]);
native DCC_SetChannelTopic(DCC_Channel:channel, const topic[]);
native DCC_SetChannelPosition(DCC_Channel:channel, position);
native DCC_SetChannelNsfw(DCC_Channel:channel, bool:is_nsfw);
native DCC_SetChannelParentCategory(DCC_Channel:channel, DCC_Channel:parent_category);
native DCC_DeleteChannel(DCC_Channel:channel);
```

`DCC_CreateGuildChannel` accepts guild text, guild voice, and guild category
types. See [Users, guilds, and roles](Users-Guilds-Roles) for that native and
its completion handle.
