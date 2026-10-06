# Parties

A party is a group of 2 to `partyMaxSize` players (4 by default). The party plays the quests of its leader.

## Controls

| Key | Condition | Action |
|---|---|---|
| F7 | You have an invite | Accept the last invite |
| F7 | You look at a player who is not in your party | Invite this player |
| F7 | You are the leader and you look at a member | Make this member the leader |
| F7 | Other cases | Show the party members on the HUD |
| Shift+F7 | You have an invite | Decline all invites |
| Shift+F7 | You are the leader and you look at a member | Remove this member from the party |
| Shift+F7 | You are in a party | Leave the party |

All results show as HUD messages. The UI does not need `skymp5-front`, because the default build has no front end.

## Rules

- Only the leader can invite, remove a member, or make another member the leader.
- A player in a party cannot get an invite. The player must leave first.
- The invited player must be online, in the same cell or worldspace, and at 8192 units or less.
- An invite expires after 60 seconds.
- When the inviter has no party, the accept creates a party with the inviter as leader.
- When a member leaves or disconnects, or when the leader removes a member, the party continues without this member.
- When the leader leaves, the oldest member becomes the leader.
- When one player stays alone, the party ends.
- Parties are in server memory only. A disconnect removes the player from the party. A server restart ends all parties.

## Leader and quests

The leader is the quest authority of the party. See [[Quest Sync]].

- The leader client has quest events on. The member clients have quest events off.
- A player with no party is a quest authority too.
- When the leader changes, the server compares each member log with the log of the new leader.

## Join rules for quests

When a player joins, the server compares the two quest logs, one quest at a time.

| The member and the leader have | Result for this quest |
|---|---|
| The same last stage, or no stage at all | In sync. Progress goes to both. |
| A different last stage | Out of sync. The member helps, but gets no progress. |

A quest that the leader starts after the join is in sync. At the join, neither player had a stage for it.

## Not done yet

- No block on a join during combat, a scene, or a dialogue.
- No party UI in `skymp5-front`. The packets in [[Architecture]] are ready for one.
- No invite by name. The invite uses the crosshair.
- No reconnect grace time. A player who crashes must get a new invite.
