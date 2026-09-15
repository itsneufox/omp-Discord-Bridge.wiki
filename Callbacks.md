# Callbacks

Define these publics in your Pawn script. Gateway events and REST completions
are dispatched on the server thread. Keep callbacks short so they do not delay
server ticks or other events.

Primary asynchronous completion callbacks are named by the caller and receive
the result handle first. They are separate from the event forwards below.
## Callbacks

```pawn
forward DBR_OnReady();
forward DBR_OnDisconnected();
forward DBR_OnActionFail(const action[], http_status, error_code, const message[]);

forward DBR_OnInteraction(DiscordInteraction:interaction, DiscordUser:user, DiscordInteractionType:type);
forward DBR_OnCommand(DiscordInteraction:interaction, DiscordUser:user, const command[]);
forward DBR_OnButton(DiscordInteraction:interaction, DiscordUser:user, const custom_id[]);
forward DBR_OnSelectMenu(DiscordInteraction:interaction, DiscordUser:user, const custom_id[]);
forward DBR_OnModalSubmit(DiscordInteraction:interaction, DiscordUser:user, const custom_id[]);
forward DBR_OnAutocomplete(DiscordInteraction:interaction, DiscordUser:user, const command[], const option[]);

forward DBR_OnChannelCreate(DiscordChannel:channel);
forward DBR_OnChannelUpdate(DiscordChannel:channel);
forward DBR_OnChannelDelete(DiscordChannel:channel);
forward DBR_OnMessageCreate(DiscordMessage:message);
forward DBR_OnMessageUpdate(DiscordMessage:message);
forward DBR_OnMessageDelete(DiscordMessage:message);
forward DBR_OnMessageReaction(DiscordMessage:message, DiscordUser:reaction_user, DiscordEmoji:emoji, DiscordMessageReactionType:reaction_type);
forward DBR_OnUserUpdate(DiscordUser:user);
forward DBR_OnGuildCreate(DiscordGuild:guild);
forward DBR_OnGuildUpdate(DiscordGuild:guild);
forward DBR_OnGuildDelete(DiscordGuild:guild);
forward DBR_OnGuildMemberAdd(DiscordGuild:guild, DiscordUser:user);
forward DBR_OnGuildMemberUpdate(DiscordGuild:guild, DiscordUser:user);
forward DBR_OnGuildMemberVoiceUpdate(DiscordGuild:guild, DiscordUser:user, DiscordChannel:channel);
forward DBR_OnGuildMemberRemove(DiscordGuild:guild, DiscordUser:user);
forward DBR_OnGuildRoleCreate(DiscordGuild:guild, DiscordRole:role);
forward DBR_OnGuildRoleUpdate(DiscordGuild:guild, DiscordRole:role);
forward DBR_OnGuildRoleDelete(DiscordGuild:guild, DiscordRole:role);
```

## DCC event names

The compatibility include maps these names to the same primary publics.
Define either spelling for an event; defining both produces duplicate publics.

```pawn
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
```

DCC asynchronous result callbacks keep their original arguments. Retrieve the
result using the matching `DCC_GetCreated*` native during the callback. See
[DCC compatibility](DCC-Compatibility).
