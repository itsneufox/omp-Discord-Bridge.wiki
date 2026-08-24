# Native API

The primary API is the `Discord*` surface. The `DCC_*` surface is retained as
drop-in compatibility for the older `samp-discord-connector` plugin. This page
is the index; use the focused pages below for declarations and behavior.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Reference

- [Connection and channels](Connection-and-Channels)
- [Messages](Messages)
- [Users, guilds, and roles](Users-Guilds-Roles)
- [Embeds, emoji, reactions, and bot controls](Embeds-Reactions)
- [Commands and interactions](Commands-Interactions)
- [Callbacks](Callbacks)
- [DCC compatibility](DCC-Compatibility)

## Includes

Use the primary include for new code:

```pawn
#include <discord-bridge>
```

Existing scripts can keep the old include name, or use the explicit bridge
compatibility include:

```pawn
#include <discord-connector>
// or
#include <discord-dcc-compat>
```

The build emits `discord-connector.inc` under the old filename. Its `DCC_*`
natives and callbacks are the compatibility layer; primary-only features do
not receive invented DCC spellings.

## Handles and asynchronous work

Channel, user, guild, role, message, emoji, command, and interaction handles
are process-local cells. They are not Discord snowflakes and must not be
persisted as IDs. Use the relevant `GetDiscord*ID` native when an external
Discord ID is needed.

Lookup natives validate or search cached Discord objects and return a local
handle. REST mutations return after the request is accepted by the bridge;
completion callbacks run later in the Pawn script that submitted the request.

Callback-created handles such as `GetDiscordCreatedMessage` are temporary and
are valid only while their completion callback runs. Use
`SetDiscordMessagePersistent` when the script needs to retain a cached message.
The DCC spellings have the same lifetime rules.

## Types and constants

The primary include defines `DiscordChannelType`,
`DiscordUserPresenceStatus`, `DiscordBotPresenceStatus`, and
`DiscordMessageReactionType`, along with invalid handles and buffer-size
constants such as `DISCORD_INVALID_CHANNEL`, `DISCORD_INVALID_GUILD`, and
`DISCORD_ID_SIZE`.

The compatibility include defines the corresponding `DCC_*` enums and
constants. Their numeric values and handle semantics match the primary API.

## Primary-only features

Some bridge features have no old DCC counterpart and remain primary-only:

- `ConnectDiscordBot`
- `IsDiscordConnected`
- `FindDiscordConfiguredChannel`
- `OnDiscordMessageUpdate`

They are documented in the relevant focused pages and are not assigned
invented `DCC_*` aliases.
