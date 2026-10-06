# Quest Sync

## The problem

The SkyMP client loads the same template save at each login. The save has no quest progress. Thus the server must keep the quest state, and the client must build it again at each login.

Skyrim has no API to write a quest state directly. The client can only set stages with `Quest.setCurrentStageID`. A stage set runs the stage fragment, as in vanilla.

## The quest log

The server keeps one quest log for each player in `private.questLog`. The log is the list of quest stages in the order the player got them.

```
[[0x2610a, 0], [0x2610a, 30], [0x2610a, 10], [0x2610a, 20], [0x4e50d, 10], [0x3372b, 900], [0x3372b, -1]]
```

Stage `-1` is a stop marker. It records that a quest stopped and must stay stopped.

The rules (`questLog.ts`):

| Event | Rule |
|---|---|
| Stage of a normal quest | Add it, but only one time for each quest run. |
| Stage of a quest with "Allow repeated stages" | Add it if it is not the last stage of this quest. This quest stays with the reporter only. |
| A stage after a stop marker, "Run once" quest | Ignore it. It is an echo, because the quest cannot run again. |
| A stage after a stop marker, other quests | A new run of the quest starts. Remove the old run, then add the stage. |
| Stop of a completed quest, or of a "Run once" quest | Add a stop marker. |
| Stop of any other quest | Remove the quest from the log. Radiant quests thus do not grow the log. |
| Stop of a quest that has a stop marker | Ignore it. It is an echo. |

The server reads the quest data (type, stages, flags) from the ESM with `mp.lookupEspmRecordById`. The server drops a report in these cases:

- The form is not a quest, or the quest does not have this stage.
- The quest type is "None". These are system and story-manager quests, for example `MQ00` and the world-interaction quests. The fragments of the journal quests set their stages again.

## Who runs quest scripts

SkyMP blocks Papyrus events on the client. This branch adds an exception in SkyrimPlatform:

- `allowQuestPapyrusEvents(true)` lets events through to scripts on quests, reference aliases, and location aliases.
- The client turns it on for the quest authority: the party leader, or a player with no party.
- Events on all other scripts stay blocked, as before.

Thus automatic quest progress (`OnLocationChange`, `OnDeath`, triggers, timers) comes from one client in each party.

Stage fragments, scene fragments, and dialogue fragments are not events. They run on every client that sets the stage or plays the dialogue.

## Reports and relays

1. A client sets a stage. The cause can be a fragment, a dialogue, an event, or a relayed stage.
2. The client sends `questStage` with the quest and the stage.
3. The server finds the quest group: the leader and all members that are in sync for this quest.
4. If the reporter is in the group, the server adds the stage to the log of each member of the group.
5. The server sends `questApply` to each member whose log changed.
6. The member client sets the stage, and its fragment runs.
7. The member client does not report the echo of this stage. It skips one event for each applied entry, for 10 seconds at most. The server rules above also ignore echoes.

If the reporter is out of sync, only its own log changes. Stops use the same steps with `questStop`.

## Replay at login

1. The client loads the template save.
2. The client pauses the world cleaner for 20 seconds at most.
3. After 3 seconds, the client sets the global `MQQuickstart` (`0x4679e`) to `-1`. See [[Start After Helgen]].
4. The client sends `questLogRequest`.
5. The server sends the full log in one `questApply` with `replay: true`.
6. The client sets each stage in order and stops each quest with a stop marker. It skips a stage that is already done. It sends no reports during the replay.
7. The client waits 3 seconds. If a fragment moved the player to another cell, or more than 2048 units away, the client moves the player back.
8. The client sends reports again, and the world cleaner starts again.

The replay runs the fragments again. In vanilla order, the result is the same quest state. The cost is HUD messages and fragment side effects during the replay. A native that writes stages without fragments can remove this cost later.

## Quest NPCs

The server spawns only generic NPCs. It skips NPCs that are unique, essential, or protected, and NPCs in crime factions (`WorldState::AttachEspmRecord`). Most quest NPCs are unique. Ralof, Gerdur, and Balgruuf thus exist only on each client, as the original ESP actors.

The SkyMP world cleaner deletes original actors near the player. Quest aliases need these actors, and dialogue conditions such as `GetIsAliasRef` need them too. Two rules keep quest NPCs:

| Rule | Where | Effect |
|---|---|---|
| Quest NPC protection | `worldCleanerService.ts` | The world cleaner keeps an actor that fills an alias of a quest in the player log. |
| Alias bridge | `formView.ts` | For an NPC that the server spawns, the client moves the quest aliases from the original actor to the server clone every 2 seconds. Then it disables the original and protects it from the world cleaner. When the clone goes away, the client enables the original and moves the aliases back. |

Each client thus shows its own copy of a unique quest NPC. The copies run the same packages and scenes on each client, but the server does not sync their positions.

## Trust

The server checks that each report is a real quest and a real stage. It does not check that the player did the work. A party member can thus move the quests of the party forward. The party leader can remove this member.
