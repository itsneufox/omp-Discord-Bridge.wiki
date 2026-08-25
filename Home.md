# omp-Discord-Bridge

This wiki documents the open.mp Discord bridge.

The project-facing API uses `Discord*` names and `#include <discord-bridge>`.
The compatibility API preserves the `DCC_*` names from
`samp-discord-connector`; see [DCC compatibility](DCC-Compatibility).

> **Documentation note:** This documentation was prepared with assistance from an LLM and manually reviewed. Native signatures and compatibility behavior are generated from the bridge source and legacy include; mistakes can still happen. If you find an error, please open an issue in the repository with the relevant page and suggested correction.

## Discord* API

[Native API](Natives) covers shared handles, constants, includes, and the
reference-page map.

| Need | Page |
| --- | --- |
| Connect, find, inspect, or edit channels | [Connection and channels](Connection-and-Channels) |
| Cache, inspect, edit, or delete messages | [Messages](Messages) |
| Work with users, guilds, members, and roles | [Users, guilds, and roles](Users-Guilds-Roles) |
| Create embeds, emoji, and reactions | [Embeds, emoji, reactions, and bot controls](Embeds-Reactions) |
| Register commands and answer interactions | [Commands and interactions](Commands-Interactions) |
| Handle gateway events | [Callbacks](Callbacks) |

## Compatibility

[DCC compatibility](DCC-Compatibility) lists each project-facing native beside
its matching legacy name. A script can include both headers when it needs a
primary-only feature alongside existing DCC calls.
