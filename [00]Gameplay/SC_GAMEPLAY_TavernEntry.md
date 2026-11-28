# GAMEPLAY_Tavern: getting past the tavern guard

PtM technical skillcheck, Gameplay task. Branch `feature/TavernGuardEntry`. Author: John Corser.

> You want to get in the tavern. A guard is standing in front of you. The door is locked, you'll have to
> convince the guard to let you in... one way or another. There might also be a more discreet way to go in.

## Ways in

| Route | What the player does | What makes it work |
|---|---|---|
| Persuade | Talk to the guard, pick the **[Persuasion]** line, pass DC 12 | Dialog sets `SC_GAMEPLAY_TavernGuard_LetIn` on the player. Osiris sees `FlagSet` and calls `PROC_ItemUnlockAndOpen` on the front door. |
| Intimidate | Pick the **[Intimidation]** line, pass DC 10 | Dialog sets `SC_GAMEPLAY_TavernGuard_GaveKey`. Osiris moves the key from the guard's inventory to the player. The key's `Key` string matches the door lock. |
| Force | Fail the Intimidation check | Dialog sets `SC_GAMEPLAY_TavernGuard_Hostile`. Osiris makes the guard hostile and starts combat. The key is in his inventory, so loot it (or pickpocket it before talking). |
| Lockpick | Use thieves' tools on the door | The door has lock DC 18 (`Act1_VeryHard`). Possible, but hard on purpose. |
| Discreet | Walk the alley along the west wall | An event trigger asks for a passive Perception roll (DC 10). On success Osiris reveals a hidden button. Pressing it unlocks the front door. |

The side door on the west wall is locked with a key that does not exist, so it can't be used to skip the guard.

## Pieces and how they connect

```
 Stats  SC_GAMEPLAY_TavernGuard ──(Stats override)──► Character SC_GAMEPLAY_TavernGuard_Brannoc
                                                        │ DefaultDialog
                                                        ▼
 Dialog SC_GAMEPLAY_TavernGuard ──sets/checks──► Flags ──FlagSet──► Osiris goal SC_GAMEPLAY_TavernEntry
                                                                     │        │          │
                                       PROC_ItemUnlockAndOpen(door) ◄┘        │          └► Unlock(door) ◄ hidden button
                                             ToInventory(key, player) ◄───────┘                 ▲
                                                                              EnteredTrigger ──► RequestPassiveRoll(Perception)
```

### NPC and stats
- Level object `SC_GAMEPLAY_TavernGuard_Brannoc` (`15e88c32-bba7-4ed1-9cb7-aebc03fe8f1e`), template `Humans_Male_Guard_Melee` (longsword, shield, scale mail), placed outside the front door.
  The template has no body visual of its own and renders naked in Toolkit game mode, so the level object overrides
  `CharacterVisualResourceID` with the Flaming Fist uniform (visual of `CINE_Human_Male_FlamingFist`).
- Stats entry `SC_GAMEPLAY_TavernGuard` (`Public/.../Stats/Generated/Data/Character.txt`, editor copy in `Editor/.../Stats/Stats/Character.stats`),
  `using "CHA_Bandit_Human_Melee"`: Level 3, Strength 16, Dexterity 12, Constitution 14, Intelligence 10, Wisdom 13, Charisma 8, Vitality 30, Armor 16.
- The guard carries the door key. Osiris adds it at story start with `TemplateAddTo`, so it drops on death and can be pickpocketed.

### Dialog
- `Story/Dialogs/SC_GAMEPLAY_TavernGuard.lsj` (editor), `Story/DialogsBinary/SC_GAMEPLAY_TavernGuard.lsf` (compiled), DialogBank resource `78a6aab7-93d9-4176-ab03-7472f7e17555`.
- Speaker 0 is the guard and speaker 1 the player.
- Four root greetings, checked in order:
  1. `SC_GAMEPLAY_TavernGuard_LetIn` set: "Door's open. Go on" (end).
  2. `SC_GAMEPLAY_TavernGuard_GaveKey` set: "You've got the key. Now leave me be" (end).
  3. `SC_GAMEPLAY_TavernGuard_Met` = false: first greeting, sets `SC_GAMEPLAY_TavernGuard_Met`.
  4. `SC_GAMEPLAY_TavernGuard_Met` = true: "You again".
- Player options: Persuasion roll, Intimidation roll, "Who's inside?" (loops back to the options), "Never mind".
- Roll nodes are `ActiveRoll` with two `RollResult` children (success and failure), like Larian's own dialogs. A failed Persuasion sets `SC_GAMEPLAY_TavernGuard_PersuadeFailed`, which hides the Persuasion line so it can't be re-rolled. A failed Intimidation starts combat.

### Flags
| Flag | Type | Set by | Read by |
|---|---|---|---|
| SC_GAMEPLAY_TavernGuard_Met | Global | dialog, first greeting | dialog, greeting choice |
| SC_GAMEPLAY_TavernGuard_LetIn | Player | dialog, Persuasion success | Osiris: unlock and open door; dialog: "door's open" greeting |
| SC_GAMEPLAY_TavernGuard_GaveKey | Player | dialog, Intimidation success | Osiris: key to player; dialog: "you've got the key" greeting |
| SC_GAMEPLAY_TavernGuard_Hostile | Player | dialog, Intimidation failure | Osiris: hostile and combat |
| SC_GAMEPLAY_TavernGuard_PersuadeFailed | Player | dialog, Persuasion failure | dialog, hides the Persuasion line |
| SC_GAMEPLAY_HiddenButton_Found | Global | Osiris, Perception success | (marker for other scripts) |

### Locked door and key
- Front door `91e2f5fa-0be3-4f95-b23b-61c68a4965cb` gets `Key = SC_GAMEPLAY_TavernFrontDoor` and `LockDifficultyClassID = Act1_VeryHard (18)`. Osiris also calls `Lock()` at init.
- Key root template `SC_GAMEPLAY_Key_TavernFrontDoor` (`def0bf10-6dbc-42d0-9fe6-b5630e284345`), child of `PUZ_GEN_Key_Silver_A`, with `Key = SC_GAMEPLAY_TavernFrontDoor` and `IsKey`.

### Hidden button
- Item `SC_GAMEPLAY_HiddenButton_TavernSide` (`1ff1073a-4f00-4669-b2ad-219adc6c296c`), template `PUZ_GEN_Button_B`, on the west wall. Hidden at init with `SetVisible(0)` and `SetCanInteract(0)`.
- Event trigger `SC_GAMEPLAY_HiddenButton_PerceptionTrigger` (`cf48cacc-82e6-42ce-8fb2-02a70b50f203`) along that wall. `EnteredTrigger` calls `RequestPassiveRoll(..., "Perception", Act1_Medium)` once per character.
- `RollResult` success reveals the button. `UseFinished` on the button calls `Unlock(door)`.

### Osiris
- Goal `Story/RawFiles/Goals/SC_GAMEPLAY_TavernEntry.txt`, parent `__Start`.
- INIT: lock both doors, give the guard the key, hide the button, `PROC_TriggerRegisterForPlayers` on the Perception trigger
  (without it `EnteredTrigger` never fires for the party).
- KB: one rule per dialog flag, then the Perception trigger, the roll result and the button use.

## Testing
1. Load `GAMEPLAY_Tavern`, enter game mode, walk to the south door: it is locked.
2. Talk to the guard. Leave, talk again: the greeting changes (flag works).
3. Reload level. Persuasion success: door opens. Intimidation success: key in inventory, door opens with it.
   Intimidation failure: combat, loot the key from the body.
4. Reload level. Walk along the west wall: Perception roll, the "Loose Brick" button appears, press it, door unlocks.

## Notes
- The level's AI grid is not in git (`.gitignore` excludes `aigrid*.data`). After cloning, regenerate it in the AIGrid
  panel with **Materials** and **Sunlight** unticked; otherwise generation loops on a missing `Materials.DDS`.
- All new assets are generated by a script, so IDs and names stay consistent. The script is not part of the mod.
