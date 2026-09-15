# Commands and interactions

Commands are published automatically after changes once the bot is ready.
Publishing replaces the complete command list for its scope (global or a guild),
including commands created outside the bridge in that scope.

Dispatch starts with `DBR_OnInteraction`; return `0` to stop dispatch. The bridge
then calls a command callback or registered handler, falling back to the typed
`DBR_OnCommand`, `DBR_OnButton`, `DBR_OnSelectMenu`, `DBR_OnModalSubmit` or
`DBR_OnAutocomplete` callback. Unanswered interactions are deferred automatically
after callbacks return. Interaction handles remain valid for 15 minutes.

Sending consumes builders and modals. Attached components belong to their parent.
## Message builders

```pawn
native DiscordMessageBuilder:DBR_CreateMessageBuilder(const content[] = "");
native DBR_DestroyMessageBuilder(DiscordMessageBuilder:builder);
native DBR_SetBuilderContent(DiscordMessageBuilder:builder, const content[]);
// Consumes the embed.
native DBR_AddBuilderEmbed(DiscordMessageBuilder:builder, DiscordEmbed:embed);
// Top-level components are action rows or Components V2 layout components.
native DBR_AddBuilderComponent(DiscordMessageBuilder:builder, DiscordComponent:component);
native DBR_SetBuilderTTS(DiscordMessageBuilder:builder, bool:tts);
native DBR_SetBuilderSilent(DiscordMessageBuilder:builder, bool:silent);
native DBR_SetBuilderSuppressEmbeds(DiscordMessageBuilder:builder, bool:suppress);
native DBR_SetBuilderReply(DiscordMessageBuilder:builder, DiscordMessage:message, bool:mention_author = true);
native DBR_SetBuilderMentions(DiscordMessageBuilder:builder, bool:users = true, bool:roles = true, bool:everyone = false);
// Consumes the builder.  callback(DiscordMessage:message, ...)
native DBR_SendMessage(DiscordChannel:channel, DiscordMessageBuilder:builder, const callback[] = "", const format[] = "", {Float, _}:...);
native DBR_SendDirectMessage(DiscordUser:user, DiscordMessageBuilder:builder, const callback[] = "", const format[] = "", {Float, _}:...);
```

## Components

```pawn
native DiscordComponent:DBR_CreateActionRow();
// Link buttons take a URL and premium buttons a SKU id instead of a custom id.
// Emoji: "🔥", "<:name:id>", "<a:name:id>" or "name:id".
native DiscordComponent:DBR_CreateButton(DiscordButtonStyle:style, const label[], const custom_id_or_url[] = "", const emoji[] = "", bool:disabled = false);
native DiscordComponent:DBR_CreateSelectMenu(DiscordSelectMenuType:type, const custom_id[], const placeholder[] = "", min_values = 1, max_values = 1, bool:disabled = false);
native DBR_AddSelectMenuOption(DiscordComponent:menu, const label[], const value[], const description[] = "", const emoji[] = "", bool:is_default = false);
native DBR_AddSelectMenuDefault(DiscordComponent:menu, const id[], DiscordSelectDefaultType:type);
native DBR_AddSelectMenuChannelType(DiscordComponent:menu, DiscordChannelType:type);
native DBR_SetSelectMenuRequired(DiscordComponent:menu, bool:required);
native DiscordComponent:DBR_CreateTextInput(const custom_id[], DiscordTextInputStyle:style = DISCORD_TEXT_INPUT_SHORT, const placeholder[] = "", const value[] = "", min_length = 0, max_length = 4000, bool:required = true);
native DiscordComponent:DBR_CreateFileUpload(const custom_id[], min_files = 1, max_files = 1, bool:required = true);
native DiscordComponent:DBR_CreateTextDisplay(const content[]);
native DiscordComponent:DBR_CreateSeparator(bool:divider = true, DiscordSeparatorSpacing:spacing = DISCORD_SPACING_SMALL);
// An accent colour of -1 leaves the container without an accent bar.
native DiscordComponent:DBR_CreateContainer(accent_colour = -1, bool:spoiler = false);
native DiscordComponent:DBR_CreateSection();
native DiscordComponent:DBR_CreateThumbnail(const url[], const description[] = "", bool:spoiler = false);
native DiscordComponent:DBR_CreateMediaGallery();
native DBR_AddMediaGalleryItem(DiscordComponent:gallery, const url[], const description[] = "", bool:spoiler = false);
// Wraps a text input, select menu or file upload with a label for modals.
native DiscordComponent:DBR_CreateLabel(const label[], DiscordComponent:component, const description[] = "");
native DBR_AddComponent(DiscordComponent:parent, DiscordComponent:child);
// The accessory of a section is a button or a thumbnail.
native DBR_SetSectionAccessory(DiscordComponent:section, DiscordComponent:accessory);
native DBR_SetComponentID(DiscordComponent:component, id);
native DBR_SetComponentDisabled(DiscordComponent:component, bool:disabled);
// Only components that are not attached to a parent can be destroyed.
native DBR_DestroyComponent(DiscordComponent:component);
```

## Modals

```pawn
native DiscordModal:DBR_CreateModal(const custom_id[], const title[]);
native DBR_DestroyModal(DiscordModal:modal);
// Labels, text displays or action rows holding a text input; up to 5.
native DBR_AddModalComponent(DiscordModal:modal, DiscordComponent:component);
native DBR_AddModalTextInput(DiscordModal:modal, const custom_id[], const label[], DiscordTextInputStyle:style = DISCORD_TEXT_INPUT_SHORT, const placeholder[] = "", const value[] = "", min_length = 0, max_length = 4000, bool:required = true, const description[] = "");
```

## Application commands

```pawn
// callback(DiscordInteraction:interaction, DiscordUser:user)
native DiscordCommand:DBR_CreateCommand(const name[], const description[] = "", DiscordGuild:guild = DISCORD_INVALID_GUILD, const callback[] = "", DiscordCommandType:type = DISCORD_COMMAND_SLASH);
native DBR_DestroyCommand(DiscordCommand:command);
native DiscordCommandOption:DBR_AddCommandOption(DiscordCommand:command, DiscordCommandOptionType:type, const name[], const description[], bool:required = false, DiscordCommandOption:parent = DISCORD_INVALID_COMMAND_OPTION);
native DBR_AddOptionChoice(DiscordCommandOption:option, const name[], const value[]);
native DBR_AddOptionChoiceInt(DiscordCommandOption:option, const name[], value);
native DBR_AddOptionChoiceFloat(DiscordCommandOption:option, const name[], Float:value);
native DBR_SetOptionAutocomplete(DiscordCommandOption:option, bool:enabled = true);
native DBR_SetOptionRange(DiscordCommandOption:option, Float:min_value, Float:max_value);
native DBR_SetOptionLength(DiscordCommandOption:option, min_length, max_length);
native DBR_AddOptionChannelType(DiscordCommandOption:option, DiscordChannelType:type);
// DISCORD_COMMAND_EVERYONE, DISCORD_COMMAND_ADMINISTRATORS or a permission bitfield as a decimal string.
native DBR_SetCommandPermissions(DiscordCommand:command, const permissions[]);
native DBR_SetCommandNSFW(DiscordCommand:command, bool:nsfw);
native DBR_SetCommandContexts(DiscordCommand:command, bool:guild = true, bool:bot_dm = false, bool:private_channel = false);
native DBR_DeployCommands();
native DBR_SetCommandAutoDeploy(bool:enabled);
```

## Interactions

```pawn
native DiscordInteractionType:DBR_GetInteractionType(DiscordInteraction:interaction);
native DBR_GetInteractionID(DiscordInteraction:interaction, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native DBR_GetInteractionUser(DiscordInteraction:interaction, &DiscordUser:user);
native DBR_GetInteractionChannel(DiscordInteraction:interaction, &DiscordChannel:channel);
native DBR_GetInteractionGuild(DiscordInteraction:interaction, &DiscordGuild:guild);
native DBR_GetInteractionMessage(DiscordInteraction:interaction, &DiscordMessage:message);
native DBR_GetInteractionLocale(DiscordInteraction:interaction, dest[], max_size = sizeof dest);
native bool:DBR_HasInteractionPermission(DiscordInteraction:interaction, DiscordPermission:permission);
native DBR_GetInteractionData(DiscordInteraction:interaction, dest[], max_size = sizeof dest);
native bool:DBR_IsInteractionResponded(DiscordInteraction:interaction);

native DBR_GetInteractionCommandName(DiscordInteraction:interaction, dest[DISCORD_COMMAND_NAME_SIZE], max_size = sizeof dest);
native DiscordCommandType:DBR_GetInteractionCommandType(DiscordInteraction:interaction);
native DBR_GetInteractionSubcommand(DiscordInteraction:interaction, dest[DISCORD_COMMAND_NAME_SIZE], max_size = sizeof dest);
native DBR_GetInteractionSubGroup(DiscordInteraction:interaction, dest[DISCORD_COMMAND_NAME_SIZE], max_size = sizeof dest);
// User or message targeted by a context menu command.
native DBR_GetInteractionTargetID(DiscordInteraction:interaction, dest[DISCORD_ID_SIZE], max_size = sizeof dest);
native bool:DBR_HasInteractionOption(DiscordInteraction:interaction, const name[]);
native DiscordCommandOptionType:DBR_GetInteractionOptionType(DiscordInteraction:interaction, const name[]);
// Text user mentions in string options, including nested subcommands.
// Accepts <@id> and <@!id>; preserves order and duplicates.
// Excludes role/channel mentions and typed user options.
native DBR_GetInteractionMentionCount(DiscordInteraction:interaction, &mentioned_user_count);
// Zero-based offset; may return an uncached user handle.
// Invalid/expired interactions, offsets or output references return 0.
native DBR_GetInteractionMention(DiscordInteraction:interaction, offset, &DiscordUser:mentioned_user);
native DBR_GetInteractionOptionString(DiscordInteraction:interaction, const name[], dest[], max_size = sizeof dest);
native DBR_GetInteractionOptionInt(DiscordInteraction:interaction, const name[], &value);
native DBR_GetInteractionOptionFloat(DiscordInteraction:interaction, const name[], &Float:value);
native DBR_GetInteractionOptionBool(DiscordInteraction:interaction, const name[], &bool:value);
native DBR_GetInteractionOptionUser(DiscordInteraction:interaction, const name[], &DiscordUser:user);
native DBR_GetInteractionOptionChannel(DiscordInteraction:interaction, const name[], &DiscordChannel:channel);
native DBR_GetInteractionOptionRole(DiscordInteraction:interaction, const name[], &DiscordRole:role);
native DBR_GetInteractionFocusedOption(DiscordInteraction:interaction, dest[DISCORD_COMMAND_NAME_SIZE], max_size = sizeof dest);
native DBR_GetInteractionAttachmentURL(DiscordInteraction:interaction, const attachment_id[], dest[], max_size = sizeof dest);

native DBR_GetInteractionCustomID(DiscordInteraction:interaction, dest[DISCORD_CUSTOM_ID_SIZE], max_size = sizeof dest);
native DiscordComponentType:DBR_GetInteractionComponentType(DiscordInteraction:interaction);
// Select menus: leave custom_id empty.  Modals: pass the input's custom id.
native DBR_GetInteractionValueCount(DiscordInteraction:interaction, const custom_id[] = "");
native DBR_GetInteractionValue(DiscordInteraction:interaction, const custom_id[], dest[], max_size = sizeof dest, index = 0);

native DBR_DeferInteraction(DiscordInteraction:interaction, bool:ephemeral = false);
// Component and modal interactions: acknowledge without a visible reply.
native DBR_DeferInteractionUpdate(DiscordInteraction:interaction);
// Replies, edits the deferred reply or sends a follow-up, whichever fits.
native DBR_RespondInteraction(DiscordInteraction:interaction, const content[], bool:ephemeral = false);
native DBR_RespondInteractionEmbed(DiscordInteraction:interaction, DiscordEmbed:embed, const content[] = "", bool:ephemeral = false);
native DBR_RespondInteractionMessage(DiscordInteraction:interaction, DiscordMessageBuilder:builder, bool:ephemeral = false);
// Component and modal interactions: edit the message the component belongs to.
native DBR_UpdateInteractionMessage(DiscordInteraction:interaction, DiscordMessageBuilder:builder);
native DBR_EditInteractionResponse(DiscordInteraction:interaction, DiscordMessageBuilder:builder);
native DBR_DeleteInteractionResponse(DiscordInteraction:interaction);
native DBR_SendInteractionFollowup(DiscordInteraction:interaction, DiscordMessageBuilder:builder, bool:ephemeral = false);
// Command and component interactions only, as the first response.
native DBR_ShowModal(DiscordInteraction:interaction, DiscordModal:modal);
// Autocomplete choices are sent when the callback returns, or with DBR_SendAutocomplete.
native DBR_AddAutocompleteChoice(DiscordInteraction:interaction, const name[], const value[]);
native DBR_AddAutocompleteChoiceInt(DiscordInteraction:interaction, const name[], value);
native DBR_AddAutocompleteChoiceFloat(DiscordInteraction:interaction, const name[], Float:value);
native DBR_SendAutocomplete(DiscordInteraction:interaction);
native DBR_SetInteractionAutoDefer(bool:enabled);

// callback(DiscordInteraction:interaction, DiscordUser:user, const key[])
// `key` is the command name for commands and autocomplete, the custom id otherwise.
native DBR_RegisterHandler(DiscordInteractionType:type, const key[], const callback[], bool:match_prefix = false);
native DBR_UnregisterHandler(DiscordInteractionType:type, const key[]);
```

## Reading text mentions

`DBR_GetInteractionMentionCount` returns `1` when it writes the count, including
when that count is zero. `DBR_GetInteractionMention` writes one user handle at a
zero-based offset and returns `1` on success. Both return `0` for an invalid or
expired interaction or an invalid output reference; an out-of-range offset also
returns `0`.

Returned user handles do not guarantee cached profile data. Use `DBR_FetchUser`
when needed. Mention order follows the string options and text, and repeated
mentions produce repeated entries. These getters do not enumerate typed user
options or users selected in menus; use the existing option/value getters for those.
