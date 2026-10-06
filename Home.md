# SkyMP coop

This fork adds a coop mode to SkyMP. Players start the main quest together after Helgen, make a party, and play the vanilla quests of the party leader.

Branch: `feat/coop-party`.

## What a player sees

1. A new character spawns at the exit of the Helgen cave.
2. The journal shows "Unbound" as complete and "Before the Storm" with the objective to go to Riverwood.
3. The player looks at another player and pushes F7. The other player gets an invite.
4. The other player pushes F7 to accept. The two players are now a party.
5. The party plays the quests of the leader. Quest progress of one member goes to the other members.

## Pages

| Page | Content |
|---|---|
| [[Architecture]] | Components, data flow, packets, settings |
| [[Parties]] | Party rules and controls |
| [[Quest Sync]] | The quest log, the quest authority, replay at login, quest NPCs |
| [[Start After Helgen]] | The start point and the quest seed |
| [[Testing and Limits]] | Automated checks, playtest steps, known limits, next steps |
| [[Rolling Release]] | Automatic client updates for testers through the game server |

## Status

| Part | State |
|---|---|
| Party system on the server | Done. Unit tests and an integration test pass. |
| Quest log on the server | Done. Unit tests and an integration test pass. The log persists across a server restart. |
| Start point and quest seed | Done on the server. The client part needs a playtest. |
| Client: controls, quest reports, replay | Builds. Needs a playtest. |
| Quest events on the leader client (SkyrimPlatform) | Builds. Needs a playtest. |
| Quest NPCs (alias bridge, world cleaner rules) | Builds. Needs a playtest. |

## Design in one paragraph

The server keeps one quest log for each player. The log is a list of quest stages. Each client sends its stage changes to the server. The server checks each stage against `Skyrim.esm` and gives it to the party members that share the quest. At login, the client gets its log and sets each stage again. Only the leader client runs quest events, so automatic progress comes from one client. Stage fragments run on every client that sets a stage, so each member has a full journal.

## Changes from the first plan

The first plan used phasing (a copy of each quest object for each party). This milestone has no phasing. All parties share one world. The plan keeps phasing as a later step, see [[Testing and Limits]].
