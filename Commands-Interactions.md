# Commands and interactions

Use the `Discord*` declarations below for new scripts. [DCC compatibility](DCC-Compatibility)
lists the names used by existing Discord Connector scripts.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Discord* API

```pawn
native DiscordCommand:CreateDiscordCommand(const command_name[DISCORD_COMMAND_SIZE], const description[DISCORD_COMMAND_DESCRIPTION_SIZE], const callback[], bool:allow_everyone = true, DiscordGuild:guild = DISCORD_INVALID_GUILD);
native DeleteDiscordCommand(DiscordCommand:command);

native GetDiscordInteractionMentionCount(DiscordInteraction:interaction, &mentioned_user_count);
native GetDiscordInteractionMention(DiscordInteraction:interaction, offset, &DiscordUser:mentioned_user);
native GetDiscordInteractionContent(DiscordInteraction:interaction, dest[], max_size = sizeof dest);
native GetDiscordInteractionChannel(DiscordInteraction:interaction, &DiscordChannel:channel);
native GetDiscordInteractionGuild(DiscordInteraction:interaction, &DiscordGuild:guild);
native SendDiscordInteractionEmbed(DiscordInteraction:interaction, DiscordEmbed:embed, const message[] = "");
native SendDiscordInteractionMessage(DiscordInteraction:interaction, const message[] = "");
```

`CreateDiscordCommand` stores the Pawn callback and creates a slash command.
The callback receives the interaction handle and invoking user handle:

```pawn
forward MyCommand(DiscordInteraction:interaction, DiscordUser:user);
```

The bridge accepts a guild handle for a guild command. Use the invalid guild
handle for a global command.

## Legacy DCC forms

These names are for existing DCC scripts. New scripts use the primary
declarations above.

```pawn
native DCC_Command:DCC_CreateCommand(const command_name[DCC_COMMAND_SIZE], const description[DCC_COMMAND_DESCRIPTION_SIZE], const callback[], bool:allow_everyone = true, DCC_Guild:guild = DCC_INVALID_GUILD);
native DCC_DeleteCommand(DCC_Command:command);

native DCC_GetInteractionMentionCount(DCC_Interaction:interaction, &mentioned_user_count);
native DCC_GetInteractionMention(DCC_Interaction:interaction, offset, &DCC_User:mentioned_user);
native DCC_GetInteractionContent(DCC_Interaction:interaction, dest[], max_size = sizeof dest);
native DCC_GetInteractionChannel(DCC_Interaction:interaction, &DCC_Channel:channel);
native DCC_GetInteractionGuild(DCC_Interaction:interaction, &DCC_Guild:guild);
native DCC_SendInteractionEmbed(DCC_Interaction:interaction, DCC_Embed:embed, const message[] = "");
native DCC_SendInteractionMessage(DCC_Interaction:interaction, const message[] = "");
```

`DCC_CreateCommand` stores the Pawn callback and creates a slash command. The
callback receives the interaction handle and invoking user handle:

```pawn
forward MyCommand(DCC_Interaction:interaction, DCC_User:user);
```

The bridge accepts a guild handle for a guild command. Use the invalid guild
handle for a global command.

Interaction handles and mention lists remain valid while the command callback
runs. The first response creates the interaction response. Later send calls
edit the original response.
