# Start After Helgen

A new character starts at the moment the player leaves the Helgen cave, after the escape with Ralof.

## Start point

| Field | Value | Source |
|---|---|---|
| `worldOrCell` | `0x3c` (Tamriel) | |
| `pos` | `[12155.9, -71991.3, 6015.5]` | Teleport target of door `HelgenKeep01toExteriorExitREF` (`0x91608`) in `Skyrim.esm` |
| `angleZ` | `286.1` | Same door |
| `questStages` | `[[0x2610a, 0], [0x2610a, 30]]` | `MQ102B` stages 0 and 30 |

The server also sets the respawn point of the character to this point.

## Quest seed

`MQ102B` (`0x2610a`) is the Stormcloak branch of "Before the Storm".

- Stage 0 moves Ralof to `MQ102IntroForceGreetMarker`, inside the keep, near the cave exit. Then it sets stage 1, and stage 1 sets stage 10.
- Stage 10 starts `MQ102`, makes Ralof a friend, sets the Stormcloak side, and starts the scene "Ralof to Riverwood".
- Stage 30 is the vanilla fallback for "the player leaves Helgen". It sets stage 20.
- Stage 20 sets `MQ102` stage 10. This gives the objective "Go to Riverwood" and the Riverwood map marker.
- `MQ102` stage 10 calls `MQ101.SetStage(900)`. "Unbound" completes.

Ralof then uses the package `MQ102RalofEscortPlayerToRiverwood`. He leaves the keep and leads the player to Riverwood. Ralof is a unique NPC, so each client has its own Ralof. See [[Quest Sync]].

## Why the client sets MQQuickstart to -1

SkyMP never runs `MQ101` ("Unbound"), so `MQ101` is not running in the template save. `MQ101.SetStage(900)` thus starts `MQ101`. A start runs the start-up stage 0.

Stage 0 picks its fragment with the global `MQQuickstart` (`0x4679e`):

| Value | Fragment |
|---|---|
| 0 (default) | Normal start: the cart ride. It removes all player items. |
| 1, 2 | Town square starts. They move the player and the NPCs. |
| 3 | End of Helgen start. It opens the race menu and a message box. |
| 4 | Keep start. It removes all player items. |

The client sets the global to `-1` before the replay. No stage 0 fragment matches, so `MQ101` starts with no side effect, and stage 900 completes it.

Other records that read `MQQuickstart`: the escort packages `MQ102RalofEscortPlayerToRiverwood` and `MQ102HadvarEscortPlayerToRiverwood` check `!= 1`. The value `-1` keeps them on.

## Change the start

- Imperial side (Hadvar): use `[[0x2bf9c, 0], [0x2bf9c, 30]]` (`MQ102A` stages 0 and 30).
- No quest: remove `questStages`.
- Another place: change `pos`, `worldOrCell`, and `angleZ`. Make sure that the quest stages match the place.

Only new characters get the seed. A character that exists keeps its log.
