# ForeverArmoury Fishing

One key for fishing in World of Warcraft: Forever, with a session window.

## The key

With a fishing pole equipped and out of combat, each press of your fishing key does one thing, the first that applies:

1. Line is out: picks up the bobber.
2. Pole has no lure: puts a lure on.
3. No Well Fed buff: eats fishing food. The key waits while you eat, until Well Fed comes, so a press can't interrupt it. If you stand up or move before then, the next press eats again.
4. Otherwise: casts.

Every action takes a key press of your own; the addon only decides what the next press does.

Click **Key** in the window and press the key or combination to use.

## The window

- Session timer with Stop and Reset. The first cast starts it.
- Lure and food buff countdowns.
- Fishing skill with the bonus from gear, the lure, and food and buffs.
- Casts, Caught, Got away and Per hour.
- The session's value and value per hour, from Auctionator's prices (optional; vendor price for what it has no price for).
- One icon per kind of fish with the session's count, and a list of totals.
- What comes out of clams, crates and trunks caught in the session is counted too.

A sound plays when a lure or a meal starts and another when it is done.

## Install

Copy this folder into `World of Warcraft\_forever_\Interface\AddOns` as `ForeverArmouryFishing` and restart the game.

If another addon has one-key fishing on the same key (Forever Angler: `/angler off`), turn that off.

## Commands

`/faf` lists them.

| Command | |
|---|---|
| `/faf key G` | change the key |
| `/faf on` / `off` | the fishing key |
| `/faf lure auto` / `off` / `[item]` | which lure goes on |
| `/faf food auto` / `off` / `[item]` | which food is eaten |
| `/faf loot on` / `off` | loot the catch by itself |
| `/faf sound on` / `off` / `test` | sounds for lures and meals |
| `/faf sound start <name>` / `done <name>` | pick them: bag, click, ping, coin, quest, auction, ready |
| `/faf show` / `hide` | the window |
| `/faf start` / `stop` / `reset` | the session |
| `/faf add <how many> <item>` | add to the session's catch (under 0 takes away) |
