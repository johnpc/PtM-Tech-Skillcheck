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
| Discreet | Walk the alley along the west wall | An event trigger asks for a passive Perception roll (DC 10). On success Osiris reveals a hidden button (with the base-game Perception highlight). Pressing it unlocks the front door. |

Trying the locked front door calls Brannoc over: a failed `UseFinished` on the door starts his dialog with that player
(unless he is dead, fighting, or already hostile to them), so nobody misses that the door is guarded. The idea comes
from Gogo-Fogo's fork of this skillcheck; the Perception reveal effect was seen in the janLalawa, okosi3, KuroKat and
KorobeiJT forks.

The side door (west wall) and the back door (north wall) are locked with a key that does not exist. Like the front
door they can still be lockpicked at DC 18 (thieves' tools are BG3's universal fallback), but there is no free way
round the guard.

### Design choices
- **Stats drive the checks and the fight.** Brannoc is dutiful but not clever (WIS 13, INT 10) and has no charm or
  presence (CHA 8): talking him round takes effort (Persuasion DC 12), while a threat lands easily (Intimidation DC
  10). Failing the threat means fighting a level 3 guard with 30 HP and AC 17 (scale mail and shield), armed with a longsword: the Force route is the
  costly one.
- **One try each.** A failed Persuasion sets `SC_GAMEPLAY_TavernGuard_PersuadeFailed` on the character who failed, so that character can't
  re-roll. The flag is per character on purpose: in a full party, each companion gets their own attempt, as in
  Larian's dialogs. `SC_GAMEPLAY_TavernGuard_Met` is Global, so the whole party gets the "You again" greeting.
- **The Perception roll is passive and once per character** (`DB_SC_GAMEPLAY_HiddenButtonRolled`). A full party gets
  up to four chances. If everyone fails, the button stays hidden, but the dialog and the key routes still work, so
  nothing softlocks.
- **Every route leaves the world consistent.** Whichever way the door opens, `SC_GAMEPLAY_TavernFrontDoor_Opened` completes the journal
  quest. The locks live in the level data. The key is a single placed level item, and it and the button's hidden
  state are re-applied on `LevelGameplayStarted`: a level load puts level items back where the level data has them,
  and `DB_SC_GAMEPLAY_KeyTaken` / `DB_SC_GAMEPLAY_HiddenButtonFound` stop a taken key or a found button from coming back.

### Naming
Assets, flags, DBs and goals use the `SC_` prefix of this skillcheck repo (the integration sample on
`feature/mysterious-tavern-quest` names its goals `SC` and `SC_InspirationEvent`), followed by the level and a
description: `SC_GAMEPLAY_TavernGuard_Met`, `SC_GAMEPLAY_HiddenButton_TavernSide`. In the real project the same
names would take `PTM_` (CONTRIBUTING.md). The goals are parented to `__Start` because `main` has no `_PTM` or `SC`
category goal yet; moving them under one is a one-line `ParentTargetEdge` change.

### Known limits
- Pickpocketing the key and then passing Intimidation sets `GaveKey`, but there is no key left to hand over (the
  player already holds it). The door still opens with the key in hand.
- If a fight ends without killing Brannoc, he stays hostile and won't talk again. The key, the button and
  lockpicking still get you in.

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
  In game the Examine sheet shows **AC 17**: worn equipment (scale mail + shield) sets the real AC, and `Armor 16` is only the stat block's fallback.
- The guard carries the door key `SC_GAMEPLAY_Key_TavernFrontDoor` (`55d4a746-ffe8-4e47-90ab-86830eafd097`), a **level item** placed at his feet, so it has a fixed
  UUID any goal can reference. Osiris moves it into his inventory with `ToInventory` on `LevelGameplayStarted` (a level
  load puts level items back where the level data has them, which would undo a move made in INIT). It drops on death
  and can be pickpocketed.

### Dialog
- `Story/Dialogs/SC_GAMEPLAY_TavernGuard.lsj` (editor), `Story/DialogsBinary/SC_GAMEPLAY_TavernGuard.lsf` (compiled), DialogBank resource `78a6aab7-93d9-4176-ab03-7472f7e17555`.
- Speaker 0 is the guard and speaker 1 the player.
- Four root greetings, checked in order:
  1. `SC_GAMEPLAY_TavernFrontDoor_Opened` (Global) set: "Door's open. Go on" (end). Checked first, so once the door is open by any
     route, no party member can re-roll or turn Brannoc hostile.
  2. `SC_GAMEPLAY_TavernGuard_GaveKey` set: "You've got the key. Now leave me be" (end).
  3. `SC_GAMEPLAY_TavernGuard_Met` = false: first greeting, sets `SC_GAMEPLAY_TavernGuard_Met`.
  4. `SC_GAMEPLAY_TavernGuard_Met` = true: "You again".
- Player options: Persuasion roll, Intimidation roll, "Who's inside?" (loops back to the options), "Never mind".
- Roll nodes are `ActiveRoll` with two `RollResult` children (success and failure), like Larian's own dialogs. A failed Persuasion sets `SC_GAMEPLAY_TavernGuard_PersuadeFailed`, which hides the Persuasion line so it can't be re-rolled. A failed Intimidation starts combat.

### Flags
| Flag | Type | Set by | Read by |
|---|---|---|---|
| SC_GAMEPLAY_TavernGuard_Met | Global | dialog, first greeting | dialog, greeting choice |
| SC_GAMEPLAY_TavernGuard_LetIn | Player | dialog, Persuasion success | Osiris: unlock and open door |
| SC_GAMEPLAY_TavernGuard_GaveKey | Player | dialog, Intimidation success | Osiris: key to player; dialog: "you've got the key" greeting |
| SC_GAMEPLAY_TavernGuard_Hostile | Player | dialog, Intimidation failure | Osiris: hostile and combat |
| SC_GAMEPLAY_TavernGuard_PersuadeFailed | Player | dialog, Persuasion failure | dialog, hides the Persuasion line |
| SC_GAMEPLAY_HiddenButton_Found | Global | Osiris, Perception success | journal: starts or updates the quest |
| SC_GAMEPLAY_TavernFrontDoor_Opened | Global | Osiris, front door opened by any route | journal: completes the quest; dialog: "door's open" greeting |

### Locked door and key
- Front door `91e2f5fa-0be3-4f95-b23b-61c68a4965cb` gets `Key = SC_GAMEPLAY_TavernFrontDoor` and `LockDifficultyClassID = Act1_VeryHard (18)`. The side and back doors get `Key = SC_GAMEPLAY_NoKey` (no such key exists) and the same DC. All three locks live in the level data: a level reload resets level objects, so an Osiris `Lock()` in INIT would be lost.
- Key root template `SC_GAMEPLAY_Key_TavernFrontDoor` (`def0bf10-6dbc-42d0-9fe6-b5630e284345`), child of `PUZ_GEN_Key_Silver_A`, with `Key = SC_GAMEPLAY_TavernFrontDoor` and `IsKey`.
  The level item `55d4a746-ffe8-4e47-90ab-86830eafd097` uses it.

### Hidden button
- Item `SC_GAMEPLAY_HiddenButton_TavernSide` (`1ff1073a-4f00-4669-b2ad-219adc6c296c`), root template `SC_GAMEPLAY_HiddenButton_TavernSide` (child of `PUZ_GEN_Button_A`, same visual and physics as the integration branch button), on the west wall. Taken off stage with `SetOnStage(0)` on `LevelGameplayStarted` until it has been found.
- Event trigger `SC_GAMEPLAY_HiddenButton_PerceptionTrigger` (`cf48cacc-82e6-42ce-8fb2-02a70b50f203`) along that wall. `EnteredTrigger` calls `RequestPassiveRoll(..., "Perception", Act1_Medium)` once per character.
- `RollResult` success puts the button back on stage (`SetOnStage(1)`) and plays `PROC_PlayPerceptionRevealEffect` (the base-game highlight, e.g.
  `Act1_DEN_Apprentice.txt` line 1252). `UseFinished` on the button calls `Unlock(door)`.

### Osiris
- Goal `Story/RawFiles/Goals/SC_GAMEPLAY_TavernEntry.txt`, parent `__Start`.
- INIT: `PROC_TriggerRegisterForPlayers` on the Perception trigger
  (without it `EnteredTrigger` never fires for the party).
- INIT also declares every DB the goal uses, with a comment per column (empty ones via the base-game NULL-fact idiom).
- KB: the key (moved to the guard on `LevelGameplayStarted`, marked taken on `AddedTo` a player),
  one rule per dialog flag (the guard turns hostile on `DialogEnded`: `DialogGetInvolvedPlayer` + `GetFlag` on the
  Hostile flag, then `PROC_MakeNPCHostile`; relation changes made mid-dialog are ignored), then
  the Perception trigger, the roll result and the button use. `UseFinished(player, door, 0)` on the locked door starts
  the guard's dialog through `QRY_StartDialog_Fixed` (Shared `GLO_Checkpoints.txt` line 273). A last rule sets
  `SC_GAMEPLAY_TavernFrontDoor_Opened` when the front door opens by any route.

### Journal and map markers
- `Story/Journal/quest_prototypes.lsx`: quest `SC_GAMEPLAY_TavernEntry` ("Get into the Lucky Tankard"). Each quest step has a
  `DialogFlagGUID`, and the goal's `DB_QuestDef_State(flag, quest, step)` facts hand each flag to the Shared
  `_Global_JournalHelper`, which calls `QuestUpdate` once per step (verified in the osirislog). The
  `DialogFlagGUID` alone didn't update the journal in testing.

| Step | Flag | Effect |
|---|---|---|
| MetGuard | `SC_GAMEPLAY_TavernGuard_Met` | unlocks the quest (`UnlockDisable` 1) |
| FoundButton | `SC_GAMEPLAY_HiddenButton_Found` | also unlocks the quest (`UnlockDisable` 1): the hidden-button route can skip Brannoc entirely |
| GotKey | `SC_GAMEPLAY_TavernGuard_GaveKey` | update |
| GuardHostile | `SC_GAMEPLAY_TavernGuard_Hostile` | update |
| LetIn / DoorOpened | `SC_GAMEPLAY_TavernGuard_LetIn` / `SC_GAMEPLAY_TavernFrontDoor_Opened` | completes the quest (`UnlockDisable` 2) |

- `objective_prototypes.lsx` holds the objective lines. `Markers/*.lsx` pins the active objective on the map and
  minimap: the guard (get in / take his key), the door (use the key), the hidden button (press it).
- `questcategory_prototypes.lsx` adds a "Path to Menzoberranzan: Skill Check" journal category.

### Minimap
- Box trigger `SC_GAMEPLAY_Tavern_MinimapArea` (`96b04923-2498-405b-83cb-01e51b701cfb`, Shared `BoxTrigger` template) covers the tavern and the street around it.
  The MoonGlasses Minimap Renderer only accepts Area, Region, Room or Floor triggers; this is the level's map area.
- The rendered map **is in git**, so the minimap and world map work straight after cloning. Upstream's `.gitignore`
  excludes `**/Minimaps/*`, `**/[PAK]_Minimaps/*`, `**/WorldMap/*` and `MinimapAtlas.mmxml`; this branch adds
  `!` exceptions for this mod's `GAMEPLAY_Tavern` files only (about 9 MB with the virtual textures in
  `Data/Generated/Public/<mod>/VirtualTextures`). Story build outputs (`story.div` and friends) stay ignored.
- To re-render after moving the tavern: editor mode → toolbar compass (Minimap Renderer) → select `SC_GAMEPLAY_Tavern_MinimapArea`
  in the World Outliner → **Add selected trigger** → select it in the list → MinPxPerUnit 20 → **Save and Render
  Selected**. It takes a few seconds, then a background virtual-texture build. Restart the Toolkit to see it.
- The virtual-texture build needs the Visual C++ 2013 x64 runtime (`vcomp120.dll`, used by the Toolkit's
  `FreeImage.dll`). Without it, `MoonGlasses/Logs/harmony.log` says "Couldn't load GrimWrapperCPP.dll"
  and the minimap stays black.

### Debug goal (test tooling, not gameplay, OFF by default)
The demo video's Force clip used the commented-out `Demo` region (kills Brannoc 3 s into combat) to skip the fight.
`SC_GAMEPLAY_TavernEntry_Debug` does nothing until you opt in. Add the `DB_SC_GAMEPLAY_DebugSpawn(52.5, 0.0, -46.0)` fact in its INIT (it ships declared but empty) to start
next to the guard (it also strips any tavern key the party kept from an earlier run: a level reload resets the level, not
the party), and `DB_SC_GAMEPLAY_Debug(1)` for DebugText traces of the dialog lifecycle and every quest flag.
With Script Extender, the TextEvents `sc_door`, `sc_wall`, `sc_reset` and `sc_debug_on`/`sc_debug_off` also work.
Safe to delete before merging: the gameplay goal does not depend on it.

## Testing
1. Load `GAMEPLAY_Tavern`, enter game mode, walk to the south door: it is locked.
2. Talk to the guard. Leave, talk again: the greeting changes (flag works).
3. Reload level. Persuasion success: door opens. Intimidation success: key in inventory, door opens with it.
   Intimidation failure: combat, loot the key from the body.
4. Reload level. Walk along the west wall: Perception roll, the "Loose Brick" button appears, press it, door unlocks.
5. Open the journal (J): "Get into the Lucky Tankard" tracks each route and completes when the door opens.
6. Reload level. Click the locked front door before talking to Brannoc: he starts his dialog.
7. With the minimap rendered (see Minimap), the minimap and map (M) show the tavern and pin the current objective.

Toolkit gotchas that look like bugs in this content but aren't:
- Close the story editor's "BUILD SUCCESS" window before entering game mode. While it is open, NPC dialogs start
  with no UI and the party is locked.
- A story build doesn't reach the running session: use File > Reload level and story, then File > Reload level.
- The first game-mode session after File > Reload level and story can also start dialogs without UI. Leave game
  mode, File > Reload level, and enter game mode again before talking to anyone.
- Keys land in the holder's Keychain, which `GetItemByTemplateInInventory` doesn't search. Placing the key as a level
  item avoids looking it up at all: the goal names its UUID directly.

## Notes
- The level's AI grid is not in git (`.gitignore` excludes `aigrid*.data`). After cloning, regenerate it in the AIGrid
  panel with **Materials** and **Sunlight** unticked; otherwise generation loops on a missing `Materials.DDS`.
- All new assets are generated by a script, so IDs and names stay consistent. The script is not part of the mod.
