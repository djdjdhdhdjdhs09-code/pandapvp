# PANDA.pvp

1v1 practice plugin for PANDA MC: **Spear Duel** and **Mace Duel**, separate queues, automatic matchmaking,
strict 1v1 arenas, personal Kit Editor, statistics. Paper API 1.21.11, Java 21, Maven.

## Status (honest)
- Written to the Master Prompt. **Not compiled against Paper by the author and not tested in game.**
  Build it with GitHub Actions (green check = it compiles) and test the list at the bottom.

## Build
Push the files to a GitHub repository. The workflow `.github/workflows/build.yml` builds `PANDA.pvp.jar`
(Actions -> latest run -> Artifacts). The project uses a flat layout (all files in the root).

## Install
1. **Remove PANDA.practice.jar** (it also uses `/duel` and `/practice`).
2. Put `PANDA.pvp.jar` in `plugins/` and restart (never /reload).
3. Stand in `spawn_practice` and set an arena:
   - `/practice set player 1`  (where player 1 stands)
   - `/practice set player 2`  (where player 2 stands)
   - more arenas: `/practice set player 1 arena2`, `/practice set player 2 arena2`
4. `/practice arenas` shows which arenas are ready.

If the arena is in another world than `spawn_practice`, put both worlds in the same PANDA.lobby profile group
(or the lobby plugin may swap inventories when a match starts).

## Commands
| Command | What |
|---|---|
| `/duel` | Duel selector (Spear / Mace) |
| `/practice` | info |
| `/practice kit edit` (also `/practice key edit`) | Kit Editor |
| `/practice set player 1\|2 [arena]` | save arena spawn (admin) |
| `/practice reload` | reload configs (admin) |
| `/practice stats` | your wins / losses / kills / deaths / K/D |
| `/practice leave` | leave the queue, or give up a match |
| `/practice arenas` | arena list (admin) |

Permissions: `pandapvp.use` (default true), `pandapvp.admin` (default op).

## Files
`config.yml`, `messages.yml`, `kits.yml`, `arenas.yml`, `players.yml` (+ `recovery.yml`, created automatically while
matches run: it keeps a copy of the players' inventories so a crash cannot destroy them).

## How the rules are enforced
- Matches: queue per mode -> two players + one free arena -> states saved (inventory, location, health, food, xp, effects, gamemode)
  -> teleport -> kit -> countdown (no moving, no damage) -> fight -> winner -> everything restored -> arena released.
- Lethal damage is cancelled and ends the match (no death screen, no drops).
- Damage is only possible between the two players of the same running match (also arrows, wind charges).
- Disconnect = the opponent wins, the leaver is restored. Server stop = all matches end and everyone is restored.
  Crash = restored when the player joins again (recovery.yml).
- Kit Editor: players can only rearrange the items of the default kit (same items, same amounts). Armor is fixed.
- Lobby items are tagged, cannot be moved, dropped, swapped or placed by normal players; ops/admins may.

## Known limits
- Players outside matches are kept away from running matches by a circle (`arena-barrier-radius`), not by walls.
  For full isolation build arenas far apart or in their own world.
- Totems of Undying and other "revive" effects do not work in matches (lethal damage ends the match first).
- SPEAR materials depend on the server version: `icon`/kit use `A|B|C` fallbacks (see config.yml, kits.yml).

## Test list
1. /duel -> Spear -> BARRIER appears in slot 0, queue message.
2. Second player does the same -> both teleport, countdown 5-1, no moving/damage in the countdown.
3. A third player cannot hit them and cannot walk into the arena circle.
4. Kill -> winner title, both restored with their old inventory and location, arena free again.
5. Mace queue is separate from Spear queue.
6. Kit Editor: move items, SAVE, start a duel -> layout used. Try to dupe/steal: should be impossible.
7. Normal player cannot move/drop the diamond or the book; OP can.
8. Disconnect in a match; /stop during a match; items must come back.
