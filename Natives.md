# Native API

The bridge exposes two naming layers over the same API:

- `Discord*` is the primary API for new scripts.
- `DCC_*` keeps the old `samp-discord-connector` source compatible.

`Discord*` is the project-facing naming layer. `DCC_*` preserves the
`samp-discord-connector` API. A script can use both layers when it needs a
primary-only feature.

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Includes

Project-facing include:

```pawn
#include <discord-bridge>
```

Legacy compatibility includes:

```pawn
#include <discord-connector>
// or
#include <discord-dcc-compat>
```

A script that combines existing DCC calls with a primary-only native or
callback can include both headers:

```pawn
#include <discord-connector>
#include <discord-bridge>
```

The script can retain its `DCC_*` calls and add the `Discord*` name for a
feature that has no DCC equivalent.

The build also emits `discord-connector.inc` under the old filename. Existing
scripts can keep their include and `DCC_*` names while using the bridge
binary.

## Reference pages

Each topic page starts with the project-facing `Discord*` declarations. Legacy
DCC declarations appear in sections labeled for the compatibility API. The
complete name map is on [DCC compatibility](DCC-Compatibility).

- [Connection and channels](Connection-and-Channels)
- [Messages](Messages)
- [Users, guilds, and roles](Users-Guilds-Roles)
- [Embeds, emoji, reactions, and bot controls](Embeds-Reactions)
- [Commands and interactions](Commands-Interactions)
- [Callbacks](Callbacks)

## Handles

Channel, user, guild, role, message, emoji, command, and interaction handles
are process-local cells. They are not Discord snowflakes. Use the relevant
`GetDiscord*ID` native when you need an external Discord ID.

Lookup natives return local handles. A handle can become invalid when the
bridge removes its cached object, so scripts should not persist handles across
process restarts.

## Asynchronous work

REST natives queue work and return before Discord completes the request.
Callbacks run later in the Pawn script that submitted the work.

Completion handles such as `GetDiscordCreatedMessage` are valid only while
their completion callback runs. Call `SetDiscordMessagePersistent` when a
script needs to keep a cached message after that callback. The DCC spellings
follow the same lifetime rules.

## Types and constants

The primary include defines `DiscordChannelType`,
`DiscordUserPresenceStatus`, `DiscordBotPresenceStatus`, and
`DiscordMessageReactionType`. It also defines invalid handles and buffer sizes
such as `DISCORD_INVALID_CHANNEL`, `DISCORD_INVALID_GUILD`, and
`DISCORD_ID_SIZE`.

The compatibility include defines the matching `DCC_*` enums and constants
with the same numeric values and handle semantics.

## British spelling

The primary API uses `Colour` in `GetDiscordRoleColour`,
`SetDiscordGuildRoleColour`, and `SetDiscordEmbedColour`. The American
`Color` spellings also work as source aliases. The DCC layer keeps the older
`Color` names and exposes the corresponding `Colour` aliases too.

## Primary-only features

These features have no old DCC counterpart:

- `ConnectDiscordBot`
- `IsDiscordConnected`
- `FindDiscordConfiguredChannel`
- `OnDiscordMessageUpdate`

Use their primary names. The compatibility layer does not add aliases for
these features.
