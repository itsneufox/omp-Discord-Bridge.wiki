# Users, guilds, and roles

Use the `Discord*` declarations below for new scripts. [DCC compatibility](DCC-Compatibility)
lists the names used by existing DCC scripts.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Discord* API

```pawn
native DiscordUser:FindDiscordUserByID(const user_id[]);
native DiscordUser:FindDiscordUserByName(const user_name[], const user_discriminator[] = "");
native GetDiscordUserID(DiscordUser:user, dest[DISCORD_ID_SIZE], max_size = DISCORD_ID_SIZE);
native GetDiscordUserName(DiscordUser:user, dest[DISCORD_USERNAME_SIZE], max_size = sizeof dest);
native GetDiscordUserDiscriminator(DiscordUser:user, dest[], max_size = sizeof dest);
native IsDiscordUserBot(DiscordUser:user, &bool:is_bot);
native IsDiscordUserVerified(DiscordUser:user, &bool:is_verified);

native DiscordGuild:FindDiscordGuildByID(const guild_id[]);
native DiscordGuild:FindDiscordGuildByName(const guild_name[]);
native GetDiscordGuildID(DiscordGuild:guild, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native GetDiscordGuildName(DiscordGuild:guild, dest[], max_size = sizeof dest);
native GetDiscordGuildOwnerID(DiscordGuild:guild, dest[DISCORD_ID_SIZE], max_size = sizeof dest);

native DiscordRole:FindDiscordRoleByID(const role_id[]);
native DiscordRole:FindDiscordRoleByName(DiscordGuild:guild, const role_name[]);
native GetDiscordRoleID(DiscordRole:role, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native GetDiscordRoleName(DiscordRole:role, dest[], max_size = sizeof dest);
native GetDiscordRoleColour(DiscordRole:role, &colour);
native GetDiscordRoleColor(DiscordRole:role, &color) = GetDiscordRoleColour; // American spelling
native GetDiscordRolePermissions(DiscordRole:role, &perm_high, &perm_low);
native IsDiscordRoleHoist(DiscordRole:role, &bool:is_hoist);
native GetDiscordRolePosition(DiscordRole:role, &position);
native IsDiscordRoleMentionable(DiscordRole:role, &bool:is_mentionable);

native AddDiscordGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role);
native RemoveDiscordGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role);
native SetDiscordGuildMemberNickname(DiscordGuild:guild, DiscordUser:user, const nickname[]);
native SetDiscordGuildMemberVoiceChannel(DiscordGuild:guild, DiscordUser:user, DiscordChannel:channel);
native RemoveDiscordGuildMember(DiscordGuild:guild, DiscordUser:user);
native CreateDiscordGuildMemberBan(DiscordGuild:guild, DiscordUser:user, const reason[] = "");
native RemoveDiscordGuildMemberBan(DiscordGuild:guild, DiscordUser:user);
```

ID lookups create stable local handles when the ID is a valid Discord
snowflake. Name lookups read the gateway cache. The discriminator argument on
`FindDiscordUserByName` remains for source compatibility.

Role permissions use two cells. `perm_high` contains the high 32 bits and
`perm_low` contains the low 32 bits.

## Guild channels and enumeration

The primary API also exposes guild and member enumeration, channel creation,
and role creation. The DCC signatures below are the compatibility forms for
the older connector.

```pawn
native GetDiscordGuildRole(DiscordGuild:guild, offset, &DiscordRole:role);
native GetDiscordGuildRoleCount(DiscordGuild:guild, &count);
native GetDiscordGuildMember(DiscordGuild:guild, offset, &DiscordUser:user);
native GetDiscordGuildMemberCount(DiscordGuild:guild, &count);
native GetDiscordGuildMemberVoiceChannel(DiscordGuild:guild, DiscordUser:user, &DiscordChannel:channel);
native GetDiscordGuildMemberNickname(DiscordGuild:guild, DiscordUser:user, dest[DISCORD_NICKNAME_SIZE], max_size = sizeof dest);
native GetDiscordGuildMemberRole(DiscordGuild:guild, DiscordUser:user, offset, &DiscordRole:role);
native GetDiscordGuildMemberRoleCount(DiscordGuild:guild, DiscordUser:user, &count);
native HasDiscordGuildMemberRole(DiscordGuild:guild, DiscordUser:user, DiscordRole:role, &bool:has_role);
native GetDiscordGuildMemberStatus(DiscordGuild:guild, DiscordUser:user, &DiscordUserPresenceStatus:status);
native GetDiscordGuildChannel(DiscordGuild:guild, offset, &DiscordChannel:channel);
native GetDiscordGuildChannelCount(DiscordGuild:guild, &count);
native GetDiscordAllGuilds(DiscordGuild:dest[], max_size = sizeof dest);

native SetDiscordGuildName(DiscordGuild:guild, const name[]);
native CreateDiscordGuildChannel(DiscordGuild:guild, const name[], DiscordChannelType:type, const callback[] = "", const format[] = "", {Float, _}:...);
native DiscordChannel:GetDiscordCreatedGuildChannel();
native SetDiscordGuildRolePosition(DiscordGuild:guild, DiscordRole:role, position);
native SetDiscordGuildRoleName(DiscordGuild:guild, DiscordRole:role, const name[]);
native SetDiscordGuildRolePermissions(DiscordGuild:guild, DiscordRole:role, perm_high, perm_low);
native SetDiscordGuildRoleColour(DiscordGuild:guild, DiscordRole:role, colour);
native SetDiscordGuildRoleColor(DiscordGuild:guild, DiscordRole:role, color) = SetDiscordGuildRoleColour; // American spelling
native SetDiscordGuildRoleHoist(DiscordGuild:guild, DiscordRole:role, bool:hoist);
native SetDiscordGuildRoleMentionable(DiscordGuild:guild, DiscordRole:role, bool:mentionable);
native CreateDiscordGuildRole(DiscordGuild:guild, const name[], const callback[] = "", const format[] = "", {Float, _}:...);
native DiscordRole:GetDiscordCreatedGuildRole();
native DeleteDiscordGuildRole(DiscordGuild:guild, DiscordRole:role);
```

## Legacy DCC forms

These names are for existing DCC scripts. New scripts use the primary
declarations above.

```pawn
native DCC_GetGuildRole(DCC_Guild:guild, offset, &DCC_Role:role);
native DCC_GetGuildRoleCount(DCC_Guild:guild, &count);
native DCC_GetGuildMember(DCC_Guild:guild, offset, &DCC_User:user);
native DCC_GetGuildMemberCount(DCC_Guild:guild, &count);
native DCC_GetGuildMemberVoiceChannel(DCC_Guild:guild, DCC_User:user, &DCC_Channel:channel);
native DCC_GetGuildMemberNickname(DCC_Guild:guild, DCC_User:user, dest[DCC_NICKNAME_SIZE], max_size = sizeof dest);
native DCC_GetGuildMemberRole(DCC_Guild:guild, DCC_User:user, offset, &DCC_Role:role);
native DCC_GetGuildMemberRoleCount(DCC_Guild:guild, DCC_User:user, &count);
native DCC_HasGuildMemberRole(DCC_Guild:guild, DCC_User:user, DCC_Role:role, &bool:has_role);
native DCC_GetGuildMemberStatus(DCC_Guild:guild, DCC_User:user, &DCC_UserPresenceStatus:status);
native DCC_GetGuildChannel(DCC_Guild:guild, offset, &DCC_Channel:channel);
native DCC_GetGuildChannelCount(DCC_Guild:guild, &count);
native DCC_GetAllGuilds(DCC_Guild:dest[], max_size = sizeof dest);

native DCC_SetGuildName(DCC_Guild:guild, const name[]);
native DCC_CreateGuildChannel(DCC_Guild:guild, const name[], DCC_ChannelType:type, const callback[] = "", const format[] = "", {Float, _}:...);
native DCC_Channel:DCC_GetCreatedGuildChannel();
native DCC_SetGuildRolePosition(DCC_Guild:guild, DCC_Role:role, position);
native DCC_SetGuildRoleName(DCC_Guild:guild, DCC_Role:role, const name[]);
native DCC_SetGuildRolePermissions(DCC_Guild:guild, DCC_Role:role, perm_high, perm_low);
native DCC_SetGuildRoleColor(DCC_Guild:guild, DCC_Role:role, color);
native DCC_SetGuildRoleHoist(DCC_Guild:guild, DCC_Role:role, bool:hoist);
native DCC_SetGuildRoleMentionable(DCC_Guild:guild, DCC_Role:role, bool:mentionable);
native DCC_CreateGuildRole(DCC_Guild:guild, const name[], const callback[] = "", const format[] = "", {Float, _}:...);
native DCC_Role:DCC_GetCreatedGuildRole();
native DCC_DeleteGuildRole(DCC_Guild:guild, DCC_Role:role);
```

Guild and member offsets start at `0`. `DCC_GetAllGuilds` writes up to
`max_size` handles and returns the number written. Member enumeration depends
on the gateway member cache and can continue after `DCC_OnReady`.

`DCC_CreateGuildChannel` currently accepts `GUILD_TEXT`, `GUILD_VOICE`, and
`GUILD_CATEGORY`. `DCC_GetCreatedGuildChannel` and
`DCC_GetCreatedGuildRole` return temporary handles while their completion
callbacks run.
