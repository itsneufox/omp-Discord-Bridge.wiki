# Callbacks

The primary callback names use `OnDiscord*`. The bridge also calls the
`DCC_*` compatibility callbacks used by the older plugin.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Primary callbacks

```pawn
forward OnDiscordReady();
forward OnDiscordDisconnected();

forward OnDiscordChannelCreate(DiscordChannel:channel);
forward OnDiscordChannelUpdate(DiscordChannel:channel);
forward OnDiscordChannelDelete(DiscordChannel:channel);

forward OnDiscordMessageCreate(DiscordMessage:message);
forward OnDiscordMessageUpdate(DiscordMessage:message);
forward OnDiscordMessageDelete(DiscordMessage:message);
forward OnDiscordMessageReaction(DiscordMessage:message, DiscordUser:reaction_user, DiscordEmoji:emoji, DiscordMessageReactionType:reaction_type);

forward OnDiscordUserUpdate(DiscordUser:user);

forward OnDiscordGuildCreate(DiscordGuild:guild);
forward OnDiscordGuildUpdate(DiscordGuild:guild);
forward OnDiscordGuildDelete(DiscordGuild:guild);
forward OnDiscordGuildMemberAdd(DiscordGuild:guild, DiscordUser:user);
forward OnDiscordGuildMemberUpdate(DiscordGuild:guild, DiscordUser:user);
forward OnDiscordGuildMemberVoiceUpdate(DiscordGuild:guild, DiscordUser:user, DiscordChannel:channel);
forward OnDiscordGuildMemberRemove(DiscordGuild:guild, DiscordUser:user);
forward OnDiscordGuildRoleCreate(DiscordGuild:guild, DiscordRole:role);
forward OnDiscordGuildRoleUpdate(DiscordGuild:guild, DiscordRole:role);
forward OnDiscordGuildRoleDelete(DiscordGuild:guild, DiscordRole:role);
```

## DCC compatibility callbacks

Each DCC callback uses the same arguments as the primary callback in the same
row.

| Primary callback | DCC compatibility callback |
| --- | --- |
| `OnDiscordReady` | `DCC_OnReady` |
| `OnDiscordDisconnected` | `DCC_OnDisconnected` |
| `OnDiscordChannelCreate` | `DCC_OnChannelCreate` |
| `OnDiscordChannelUpdate` | `DCC_OnChannelUpdate` |
| `OnDiscordChannelDelete` | `DCC_OnChannelDelete` |
| `OnDiscordMessageCreate` | `DCC_OnMessageCreate` |
| `OnDiscordMessageDelete` | `DCC_OnMessageDelete` |
| `OnDiscordMessageReaction` | `DCC_OnMessageReaction` |
| `OnDiscordUserUpdate` | `DCC_OnUserUpdate` |
| `OnDiscordGuildCreate` | `DCC_OnGuildCreate` |
| `OnDiscordGuildUpdate` | `DCC_OnGuildUpdate` |
| `OnDiscordGuildDelete` | `DCC_OnGuildDelete` |
| `OnDiscordGuildMemberAdd` | `DCC_OnGuildMemberAdd` |
| `OnDiscordGuildMemberUpdate` | `DCC_OnGuildMemberUpdate` |
| `OnDiscordGuildMemberVoiceUpdate` | `DCC_OnGuildMemberVoiceUpdate` |
| `OnDiscordGuildMemberRemove` | `DCC_OnGuildMemberRemove` |
| `OnDiscordGuildRoleCreate` | `DCC_OnGuildRoleCreate` |
| `OnDiscordGuildRoleUpdate` | `DCC_OnGuildRoleUpdate` |
| `OnDiscordGuildRoleDelete` | `DCC_OnGuildRoleDelete` |

`OnDiscordMessageUpdate` has no DCC equivalent. The older contract exposes
message create and delete callbacks but no message update callback.

`OnDiscordReady` means the initial guild objects have arrived. Large guild
member enumeration can continue after that callback.
