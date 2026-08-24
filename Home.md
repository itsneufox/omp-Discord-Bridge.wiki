# omp-Discord-Bridge

This wiki documents the open.mp Discord bridge.

Choose the API layer first:

- New scripts use the primary `Discord*` API and `#include <discord-bridge>`.
- Existing `samp-discord-connector` scripts keep their `DCC_*` names and use
  [DCC compatibility](DCC-Compatibility).

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Primary API

Read [Native API](Natives) for shared handles, constants, includes, and the
map of the reference pages.

| Need | Page |
| --- | --- |
| Connect, find, inspect, or edit channels | [Connection and channels](Connection-and-Channels) |
| Cache, inspect, edit, or delete messages | [Messages](Messages) |
| Work with users, guilds, members, and roles | [Users, guilds, and roles](Users-Guilds-Roles) |
| Create embeds, emoji, and reactions | [Embeds, emoji, reactions, and bot controls](Embeds-Reactions) |
| Register commands and answer interactions | [Commands and interactions](Commands-Interactions) |
| Handle gateway events | [Callbacks](Callbacks) |

## Compatibility

[DCC compatibility](DCC-Compatibility) lists each primary native beside its
matching legacy name. If an old script needs a primary-only feature, include
`<discord-bridge>` alongside its existing compatibility include.
