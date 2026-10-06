# Testing and Limits

## Automated checks

| Check | Command | Covers |
|---|---|---|
| Server unit tests | `yarn test` in `skymp5-server` | Party rules, quest log rules |
| Server integration test | `ctest -C Release -R integration_test_coop` in `build` | Login, start point, respawn point, quest seed, invites, relays, out-of-sync members, promote, kick, disconnect |
| C++ unit test | `unit/Release/unit.exe "[Actor]"` in `build/unit` | `private.*` properties stay on the server |

CAUTION: `ctest` integration tests delete `build/dist/server/world/changeForms`. Make a copy of your world before you run them.

## Two-player playtest

You need two PCs with Skyrim SE and SKSE. One PC can also run the server.

1. Build the project: `cmake --build . --config Release` in `build`.
2. Copy `build/dist/client` into the Skyrim folder on each PC.
3. On each PC, open `Data/Platform/Plugins/skymp5-client-settings.txt`.
4. Set `server-ip` to the IP address of the server PC.
5. Set `gameData.profileId` to a new number on each PC, for example `101` and `102`.
6. Start the server with `build/launch_server.bat`.
7. Start Skyrim with SKSE on each PC.

A new profile ID gives a new character. A profile ID that has a character keeps its old position and gets no quest seed.

### What to check

| Step | Expected result |
|---|---|
| Spawn | The race menu opens at the Helgen cave exit. |
| Ralof, after the race menu | Ralof comes out of the cave and leads the player to Riverwood. |
| Journal, after about 5 seconds | "Unbound" is complete. "Before the Storm" shows "Go to Riverwood". The Riverwood marker is on the map. |
| Player A looks at player B and pushes F7 | B gets "A invites you to a party" and the F7 hint. |
| B pushes F7 | Both players get "B joined the party". |
| F7 with no target | The HUD shows the members and the leader. |
| The party walks to Riverwood | The leader journal updates. The member journal gets the same stages a short time later. |
| The member talks to a quest NPC | The leader journal gets the stage from this dialogue. |
| The leader pushes Shift+F7 | The member becomes the leader of a party of one and gets quest events. |
| A player reconnects | The journal comes back after about 5 seconds. |

### What to send back after a test

- The server console output. Lines that start with `Coop:` come from the coop system.
- The client log of each player: `Documents/My Games/Skyrim Special Edition/SKSE/skyrim-platform.log`.
- The lines in the game console (`~`) that start with `Error in CoopService` or `Trace in CoopService`.
- The step that failed, and the quest and stage in the journal.

## Known limits

| Limit | Cause | Next step |
|---|---|---|
| Items that quest scripts give are lost after about 5 seconds. | The server inventory replaces the client inventory every 5 seconds. | Give quest rewards on the server. |
| Each player sees an own copy of Ralof, Gerdur, and other unique quest NPCs. Their positions can differ. | The server does not spawn unique NPCs. | Server NPCs for unique actors, with the leader as host. |
| A quest that starts during a session can fail, and side quests from unique NPCs cannot start. | The world cleaner deletes unique NPCs that are not in an alias of a logged quest. | Keep unique NPCs and sync them (plan step 0). |
| The replay at login shows HUD messages and runs fragments again. | Skyrim has no API that sets a stage without its fragment. | A SkyrimPlatform native that writes stages without fragments. |
| All parties share one world. | No phasing in this milestone. | Copy-on-write phasing and dungeon instances (first plan). |
| A party member can move the quests of the party forward without the work. | The server checks the quest and the stage, not the cause. | Leader approval, or server checks for each quest. |
| Parties end at a disconnect and at a server restart. | Parties are in memory. | A reconnect grace time. |
| A member who talks to an NPC chooses for the party. | No coop dialogue view. | Coop dialogue (first plan, milestone 2). |

## Next steps

1. Run the two-player playtest, then fix what fails.
2. Quest rewards and quest items on the server.
3. Quest NPCs: server NPCs for unique actors, and the leader as host.
4. A native that restores stages without fragments.
5. Phasing and dungeon instances.
6. A party panel in `skymp5-front`.
