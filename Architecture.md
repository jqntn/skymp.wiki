# Architecture

## Data flow

```mermaid
flowchart LR
  subgraph Leader client
    LQ[Quest scripts<br/>events on]
    LC[CoopService]
  end
  subgraph Member client
    MQ[Quest scripts<br/>events off]
    MC[CoopService]
  end
  subgraph Server
    S[Spawn system]
    C[Coop system]
    P[(private.questLog<br/>on each actor)]
  end
  LQ -- questStage / questStop --> LC
  LC -- custom packet --> C
  MC -- custom packet --> C
  C -- questApply --> MC
  C -- questApply --> LC
  C -- partyState / partyNotice --> LC
  C -- partyState / partyNotice --> MC
  C <--> P
  S -- seed at creation --> P
```

Every client sends its quest stage changes. The server stores them and sends them to the party members that share the quest. The leader client is the only client with quest events on. See [[Quest Sync]].

## Components

| File | Role |
|---|---|
| `skymp5-server/ts/systems/coop.ts` | The `Coop` server system. It handles party and quest packets, stores quest logs, and relays stages. |
| `skymp5-server/ts/systems/party.ts` | Party state: invites, members, leader, the quests that are out of sync. No I/O. |
| `skymp5-server/ts/systems/questLog.ts` | Quest log rules: add a stage, add a stop, prune a quest, compare two logs. No I/O. |
| `skymp5-server/ts/systems/spawn.ts` | Creates a new character at a start point, sets its respawn point and its first quest log. |
| `skymp5-server/ts/settings.ts` | Default start point (Helgen exit) and `partyMaxSize`. |
| `skymp5-client/src/services/services/coopService.ts` | Party controls (F7), HUD messages, quest reports, quest replay at login, the quest authority switch. |
| `skymp5-client/src/view/formView.ts` | Alias bridge: moves quest aliases from an original NPC to its server clone. |
| `skymp5-client/src/services/services/worldCleanerService.ts` | Pauses during the replay. Keeps NPCs that fill aliases of logged quests. |
| `skyrim-platform/.../FridaHooks.cpp` | Lets Papyrus events through to quest and alias scripts when the client allows it. |
| `skyrim-platform/.../DevApi.cpp` | New JS function `allowQuestPapyrusEvents(bool)`. |
| `skymp5-server/cpp/server_guest_lib/MpObjectReference.cpp` | Stops sending `private.*` properties to clients. |

## Packets

All packets are SkyMP custom packets (`MsgType.CustomPacket`). The `customPacketType` field gives the type.

| Type | Direction | Fields |
|---|---|---|
| `partyInvite` | client to server | `target`: actor form ID |
| `partyAccept` | client to server | `inviter`: actor form ID |
| `partyDecline` | client to server | `inviter`: actor form ID |
| `partyLeave` | client to server | none |
| `partyKick` | client to server | `target`: actor form ID |
| `partyPromote` | client to server | `target`: actor form ID |
| `questLogRequest` | client to server | none. The server answers one time for each 2 s. |
| `questStage` | client to server | `quest`: form ID, `stage`: number. The server ignores quests of type "None". |
| `questStop` | client to server | `quest`: form ID, `completed`: boolean |
| `partyState` | server to client | `you`, `party` (`leader`, `members[]`) or `null`, `invites[]` |
| `partyNotice` | server to client | `text`: a message for the HUD |
| `questApply` | server to client | `entries`: list of `[quest, stage]`, `replay`: boolean |

The server sends a full `partyState` after each party change. The client keeps no other party state.

## Stored data

| Data | Where | Format |
|---|---|---|
| Quest log | `private.questLog` on the player actor (change form, saved by the server database) | `[[questFormId, stage], ...]`. Stage `-1` marks a stop. |
| Respawn point | `spawnPoint` on the player actor | Set to the start point at character creation. |
| Parties | Server memory only | A server restart removes all parties. |

`private.*` properties stay on the server. Before this branch, the server sent them to every client near the actor.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `startPoints[].questStages` | `[[0x2610a, 0], [0x2610a, 30]]` on the default point | Quest stages that a new character gets at this start point. |
| `partyMaxSize` | `4` | Maximum number of players in a party. |

The default `startPoints` entry is the Helgen exit. A server that sets its own `startPoints` replaces it.

## Scale

- The server keeps all party and quest work in the `Coop` system. The cost of a packet is one log scan for each member of the party.
- The quest log grows with the number of quest stages that the player completes. The cap is 20000 entries for each player.
- Radiant quests do not grow the log. A quest that stops without completion is removed from the log.
- The server caches the quest data from the ESM (stages, flags) for each quest.
