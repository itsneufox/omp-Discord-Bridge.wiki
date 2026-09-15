# Users, guilds and roles

Find-by-ID functions resolve local handles; getters need cached data. Fetch
functions load missing data asynchronously. Creation and fetch callbacks receive
the result handle before the caller's additional arguments.

Permission and hierarchy failures are reported through action callbacks or the
server log. Use the supplied DCC include when compiling legacy calls.
## Users

```pawn
native DiscordUser:DBR_FindUserByID(const user_id[]);
native DiscordUser:DBR_FindUserByName(const user_name[]);
native DBR_FetchUser(DiscordUser:user, const callback[], const format[] = "", {Float, _}:...);
native DBR_GetUserID(DiscordUser:user, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetUserName(DiscordUser:user, dest[], max_size = sizeof dest);
// Returns the cached discriminator unchanged, including "0" when supplied.
native DBR_GetUserDiscriminator(DiscordUser:user, dest[], max_size = sizeof dest);
native DBR_GetUserGlobalName(DiscordUser:user, dest[], max_size = sizeof dest);
native DBR_GetUserAvatarURL(DiscordUser:user, dest[], max_size = sizeof dest, size = 256);
native DBR_GetUserBannerURL(DiscordUser:user, dest[], max_size = sizeof dest, size = 256);
native DBR_IsUserBot(DiscordUser:user, &bool:is_bot);
native DBR_IsUserVerified(DiscordUser:user, &bool:is_verified);
native DBR_IsUserSystem(DiscordUser:user, &bool:is_system);
// callback(DiscordChannel:channel, ...)
native DBR_CreatePrivateChannel(DiscordUser:user, const callback[], const format[] = "", {Float, _}:...);
```

## Guilds

```pawn
native DiscordGuild:DBR_FindGuildByID(const guild_id[]);
native DiscordGuild:DBR_FindGuildByName(const guild_name[]);
native DBR_FetchGuild(DiscordGuild:guild, const callback[], const format[] = "", {Float, _}:...);
native DBR_GetGuildID(DiscordGuild:guild, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetGuildName(DiscordGuild:guild, dest[], max_size = sizeof dest);
native DBR_GetGuildOwnerID(DiscordGuild:guild, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetGuildDescription(DiscordGuild:guild, dest[], max_size = sizeof dest);
native DBR_GetGuildIcon(DiscordGuild:guild, dest[], max_size = sizeof dest);
native DBR_GetGuildIconURL(DiscordGuild:guild, dest[], max_size = sizeof dest, size = 256);
native DBR_GetGuildBannerURL(DiscordGuild:guild, dest[], max_size = sizeof dest, size = 256);
native DBR_GetGuildTotalMembers(DiscordGuild:guild, &count);
native DBR_GetGuildRole(DiscordGuild:guild, offset, &DiscordRole:role);
native DBR_GetGuildRoleCount(DiscordGuild:guild, &count);
native DBR_GetGuildMember(DiscordGuild:guild, offset, &DiscordUser:user);
// Number of members currently cached, see DBR_GetGuildTotalMembers.
native DBR_GetGuildMemberCount(DiscordGuild:guild, &count);
native DBR_GetGuildChannel(DiscordGuild:guild, offset, &DiscordChannel:channel);
native DBR_GetGuildChannelCount(DiscordGuild:guild, &count);
native DBR_GetAllGuilds(DiscordGuild:dest[], max_size = sizeof dest);
native DBR_SetGuildName(DiscordGuild:guild, const name[]);
// callback(DiscordChannel:channel, ...)
native DBR_CreateGuildChannel(DiscordGuild:guild, const name[], DiscordChannelType:type, const callback[] = "", const format[] = "", {Float, _}:...);
```

## Guild members

```pawn
// callback(DiscordGuild:guild, DiscordUser:user, ...)
native DBR_FetchGuildMember(DiscordGuild:guild, DiscordUser:user, const callback[], const format[] = "", {Float, _}:...);
native DBR_GetGuildMemberNickname(DiscordGuild:guild, DiscordUser:user, dest[DISCORD_NICKNAME_SIZE], max_size = sizeof dest);
native DBR_GetGuildMemberDisplayName(DiscordGuild:guild, DiscordUser:user, dest[], max_size = sizeof dest);
native DBR_GetGuildMemberAvatarURL(DiscordGuild:guild, DiscordUser:user, dest[], max_size = sizeof dest, size = 256);
native DBR_GetGuildMemberJoinedAt(DiscordGuild:guild, DiscordUser:user, dest[DISCORD_TIMESTAMP_SIZE], max_size = sizeof dest);
native DBR_GetGuildMemberPremiumSince(DiscordGuild:guild, DiscordUser:user, dest[DISCORD_TIMESTAMP_SIZE], max_size = sizeof dest);
// Seconds left in the member's timeout, 0 when not timed out.
native DBR_GetGuildMemberTimeout(DiscordGuild:guild, DiscordUser:user, &seconds_left);
native DBR_IsGuildMemberPending(DiscordGuild:guild, DiscordUser:user, &bool:is_pending);
native DBR_IsGuildMemberMuted(DiscordGuild:guild, DiscordUser:user, &bool:is_muted);
native DBR_IsGuildMemberDeafened(DiscordGuild:guild, DiscordUser:user, &bool:is_deafened);
native DBR_GetGuildMemberVoiceChannel(DiscordGuild:guild, DiscordUser:user, &DiscordChannel:channel);
native DBR_GetGuildMemberRole(DiscordGuild:guild, DiscordUser:user, offset, &DiscordRole:role);
native DBR_GetGuildMemberRoleCount(DiscordGuild:guild, DiscordUser:user, &count);
native DBR_HasGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role, &bool:has_role);
native DBR_GetGuildMemberStatus(DiscordGuild:guild, DiscordUser:user, &DiscordUserPresenceStatus:status);

native DBR_KickGuildMember(DiscordGuild:guild, DiscordUser:user, const reason[] = "");
native DBR_BanGuildMember(DiscordGuild:guild, DiscordUser:user, const reason[] = "", delete_message_seconds = 0);
native DBR_UnbanGuildMember(DiscordGuild:guild, DiscordUser:user, const reason[] = "");
// An empty nickname resets it.
native DBR_SetGuildMemberNickname(DiscordGuild:guild, DiscordUser:user, const nickname[], const reason[] = "");
// Up to 28 days; 0 removes the timeout.
native DBR_SetGuildMemberTimeout(DiscordGuild:guild, DiscordUser:user, seconds, const reason[] = "");
native DBR_SetGuildMemberMute(DiscordGuild:guild, DiscordUser:user, bool:mute, const reason[] = "");
native DBR_SetGuildMemberDeaf(DiscordGuild:guild, DiscordUser:user, bool:deaf, const reason[] = "");
// DISCORD_INVALID_CHANNEL disconnects the member from voice.
native DBR_SetGuildMemberVoiceChannel(DiscordGuild:guild, DiscordUser:user, DiscordChannel:channel, const reason[] = "");
native DBR_AddGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role, const reason[] = "");
native DBR_RemoveGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role, const reason[] = "");

stock DBR_ClearGuildMemberNickname(DiscordGuild:guild, DiscordUser:user, const reason[] = "")
{
	return DBR_SetGuildMemberNickname(guild, user, "", reason);
}

stock DBR_RemoveGuildMemberTimeout(DiscordGuild:guild, DiscordUser:user, const reason[] = "")
{
	return DBR_SetGuildMemberTimeout(guild, user, 0, reason);
}

stock DBR_DisconnectGuildMemberVoice(DiscordGuild:guild, DiscordUser:user, const reason[] = "")
{
	return DBR_SetGuildMemberVoiceChannel(guild, user, DISCORD_INVALID_CHANNEL, reason);
}
```

## Roles

```pawn
native DiscordRole:DBR_FindRoleByID(const role_id[]);
native DiscordRole:DBR_FindRoleByName(DiscordGuild:guild, const role_name[]);
// callback(DiscordRole:role, ...)
native DBR_FetchRole(DiscordGuild:guild, DiscordRole:role, const callback[], const format[] = "", {Float, _}:...);
native DBR_GetRoleID(DiscordRole:role, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetRoleName(DiscordRole:role, dest[], max_size = sizeof dest);
native DBR_GetRoleColour(DiscordRole:role, &colour);
native DBR_GetRoleColor(DiscordRole:role, &color) = DBR_GetRoleColour;
native DBR_GetRolePermissions(DiscordRole:role, &perm_high, &perm_low);
native DBR_IsRoleHoist(DiscordRole:role, &bool:is_hoist);
native DBR_GetRolePosition(DiscordRole:role, &position);
native DBR_IsRoleMentionable(DiscordRole:role, &bool:is_mentionable);
native DBR_IsRoleManaged(DiscordRole:role, &bool:is_managed);
native DBR_SetGuildRolePosition(DiscordGuild:guild, DiscordRole:role, position);
native DBR_SetGuildRoleName(DiscordGuild:guild, DiscordRole:role, const name[]);
native DBR_SetGuildRolePermissions(DiscordGuild:guild, DiscordRole:role, perm_high, perm_low);
native DBR_SetGuildRoleColour(DiscordGuild:guild, DiscordRole:role, colour);
native DBR_SetGuildRoleColor(DiscordGuild:guild, DiscordRole:role, color) = DBR_SetGuildRoleColour;
native DBR_SetGuildRoleHoist(DiscordGuild:guild, DiscordRole:role, bool:hoist);
native DBR_SetGuildRoleMentionable(DiscordGuild:guild, DiscordRole:role, bool:mentionable);
// callback(DiscordRole:role, ...)
native DBR_CreateGuildRole(DiscordGuild:guild, const name[], const callback[] = "", const format[] = "", {Float, _}:...);
native DBR_DeleteGuildRole(DiscordGuild:guild, DiscordRole:role);
```
