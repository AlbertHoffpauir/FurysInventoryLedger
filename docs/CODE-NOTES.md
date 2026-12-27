# Fury's Inventory Toolset: code notes

Longer explanations of how the code works. They used to sit in the code as comments;
the code keeps a short line and the full text lives here. Grouped by file, in file order.

## Browser.lua

Above `local FIL = FurysInventoryLedger`:

```text
Fury's Inventory Toolset - the inventory window
Every item you own on every account, in a window that sits beside the bag, the bank, the guild
bank and house storage, or opens on its own (/ledger window or a key you bind). Filters: account,
place, item type, slot, weight, quality and trait, each with several picks at once (any of the
picks in one filter, all of the filters together), plus the Find box.

Modeled on Inventory Insight by manavortex, AssemblerManiac and Sharlikran. Inventory Insight is
a perfect addon, only lacking the multi-account support Albert needed; this window was recreated
only for that support. All code here is our own.

It only reads the saved containers (FIL.EachContainer, FIL.Items) and never changes them. Off
means off: nothing here is built and no event or scene is touched until the window is first
opened or one of its "show beside" switches is turned on.
```

Above `local browserTask = LibAsync:Create(FIL.name .. "BrowserSteps")`:

```text
Refreshing in steps. When the window opens beside the bag or a bank, or an
item moves while it shows, nothing is read or built in that same frame any more. A moment
later it works in small steps: first what changed since the last read, then the list of
everything, then the rows on screen. When nothing changed since the rows were last filled,
nothing is done at all. A click in the window (a filter, a sort, Find) still answers at once.
The steps run through LibAsync. A step is one item (it was about 250 items
every 30 milliseconds), and LibAsync runs as many each frame as this computer's frame time
has room for. Putting the list in name order is in steps as well (LibAsync's own sort); it
was one sort of the whole list in one frame.
```

## BrowserItems.lua

Above `local function ContainerPlace(cont, acctKey)`:

```text
The list is built one container at a time, so it can be made in small steps
after the window opens (see "Refreshing in steps" below) as well as all at once.
And a container one item at a time (AddOne), so a step is one item.
What a container adds to every one of its items: { kind, label, acct }. nil for a container
the window does not show.
```

## BrowserRows.lua

Above `local BAR_W = 16`:

```text
The list no longer uses the game's scroll list. That one lays every item out in
one tall scrolling area (5,000 items made it about 250,000 pixels high) and slides it behind a
window. Here there is no scrolling area at all: only as many rows as fit the window exist,
they never move, and scrolling changes which items they show. (Thanks to Dack for the pointer.)
```

## Features.lua

Above `local whereCache, whereAt = {}, 0`:

```text
Where copies of items are, for another Fury addon (Fury's
Armory Toolset asks for a build's missing pieces). ids = { [item id] = true }; the answer is
{ [item id] = "Name, Chest" } with up to two places on this account. This character's own bag,
worn gear and the bank are left out: the asker has just looked there. Kept for 10 seconds.
```

Above `local function ItemIdOf(link)`:

```text
Tooltip line (a setting, starts turned off): "You own 412: Bank 200, Craft Bag 212".
No index of everything any more. Each saved container gets a small list of its
own (item ID -> how many), made once and kept for as long as that container is; a tooltip asks
every container for the one item it shows. Before, the first tooltip after any change to a
bag, the wallet or a guild bank read the bags again and rebuilt one index of every item on
every account, all inside that tooltip.
```

Above `local warmOwnedTask = LibAsync:Create("FurysInventoryLedgerWarmOwned")`:

```text
Made ahead after login (FurysInventoryLedger.lua, after the Summary's rows), a
little each frame and never in combat, so the first item tooltip doesn't pay for all of it.
What is made ahead is each container's own small list.
Through LibAsync, one container per step (it was two a frame on a timer of
its own, which kept running if a step failed).
```

## FurysInventoryLedger.lua

Above `FIL.dataRev = 0`:

```text
Counts up each time the saved items change; every list made from them remembers the count it
was made at. It starts at 0, not at nothing. Since 2026.12.13.04 a login that
finds nothing new no longer moves it, and the inventory window (which starts out remembering
nothing) took "nothing" for "already shown" and stayed empty.
```

Above `local unpacked = {}   -- container -> its items as tables, this session only`:

```text
Packed items (saved data version 2)
A container's items are saved as one line of text each in cont.p: "qty;flags;link or name".
Flags: b = bound, s = stolen (item links); c = currency name; n = plain name (furniture
with no link). The link or name comes last, so it may hold any character.
While a container is being read its items sit in cont.items as small tables; Seal packs
them. cont.items is then left as an empty list, so a build from before 1.5.1 finds
nothing there instead of failing. Readers always go through FIL.Items(cont).
These three were weak tables (the game's memory cleaner emptied them by itself
some time after a container was gone). They are plain tables now, and Drop empties them at the
moment a container is replaced or thrown away. Nothing in the game's own code uses weak tables.
```

Above `local function Store(tbl, key, cont, walletOnly)`:

```text
A read that found exactly what the saved container holds keeps that container
(with the new time and sizes) and changes nothing else: its lists stay, the inventory window
does not build its list again, the daily totals are not counted again. walletOnly: a wallet
holds currencies, never items, so a change in one leaves the item lists alone.
```

Above `local reading   -- 2026.12.13.12: the part the reader is in the middle of (see "The reader" below)`:

```text
An item or currency change only notes WHAT changed (a flag, nothing else). The bags are read
again later, all at once: when you open the summary, the copy window, Find or a tooltip line, and
on the way out of the game (logout, character switch, quit, reload). Before, every change (each
writ hand-in, each loot) re-read the whole backpack, the craft bag and the wallet 1.5 seconds
later, and again at every loading screen. On a writ run that was heavy work every few seconds.
```

Above `local NOTE_FIRST = GetString(SI_FURYSINVENTORYLEDGER_THIS_GUIDE_TAKES_ABOUT_TWO_MINUTES)`:

```text
Start here in LibFury's guide window (opts.dots, T.Guide): short steps, one big idea each, at most six real
switches with a plain line under each (hint), and a recap with three things to remember on the last step. It opens
with the summary the first time on a new install, with the Start here button, the settings page and /fledger start.
Every switch reads and writes the same saved setting as the settings page; nothing turns itself on, and (suggested)
is only a word. T.Guide is made with the theme, so the file-level G is filled in when the guide is first shown.
The two price controls are gray while no price addon is found; the line above them says so.
```

## Reader.lua

Above `local async = LibAsync`:

```text
LibAsync (a required library) runs every piece of work nobody is waiting on:
the readings of your bags, the inventory window's list, the Summary's rows, the tooltip
lists. The work is cut into very small steps (one bag slot, one item, one row), and LibAsync
runs as many steps each frame as this computer's frame time has room for. Before, each of
them had its own timer and a fixed amount per turn, sized for a slow computer.
```

Above `local CALM_MS = 2000`:

```text
Read only when it is calm. While you play, nothing is read at a crafting
station, in a fight, or within two seconds of the last item or currency change. The game is
busy with your bags at exactly those moments (crafting, a run of deposits, selling), and that
is when a reading used to start. The readings wait and run once things are quiet.
```

Above `local PARTS = { "char", "cur", "bank", "craft", "storage", "storageAll", "house" }`:

```text
The reader
One LibAsync task reads whatever is noted in `pending`, for every reading nobody is waiting
on: the one after login, the one an item tooltip asks for, the one the inventory window asks
for, and placed furniture. LibAsync calls ReaderStep again and again, as many times each
frame as this computer's frame time has room for, and each call does one small step (one
bag slot). So a fast computer is done in a few frames and a slow one takes more frames, and
neither drops frames for it. It replaces four timers that each did a fixed amount per turn
(a whole bag every tenth or half of a second, 100 furniture pieces every tenth).
A part is only begun when it is calm (see Calm above). An item or currency change, a fight
or a crafting station while a part is being read drops what was read of it so far, and the
part is read again from its start once it is calm: nothing half-read is ever saved.
```

Above `local function Mark(what)`:

```text
Notes that something needs reading again. No reading here.
The old five-minute quiet read (off, a crash suspect) is
removed. What changed is read when a tooltip or an Inventory Toolset window asks, and on the
way out of the game.
```

## Export.lua

Above `local exportPrepared = false`:

```text
The saved Excel list doubles the size of the saved file, so it is only made when the
player asks for it with "Prepare the Excel file".
The "Keep the Excel file ready" switch is gone. It rebuilt and saved
the whole list at every logout; the button is now the only way.
```

Above `local function SaveBeforeExit()`:

```text
The Excel list and the daily totals are built only on the way out of the game
(logout, character switch, quit, reload), not at every loading screen. And the list
only when what you own changed, redoing only the containers that changed. Building thousands of
rows at each port (a recruit tour ports every few seconds) is heavy work at the moment the
game is busiest loading the next zone.
```

Above `local function OnDeactivated()`:

```text
Runs at every loading screen. No reading here at all, the game is busy loading.
Not the furniture either. It used to be read here when you left a house within
a few seconds of arriving or of moving a piece, while the game was already taking the house
down. Now a furniture reading that is waiting or under way is dropped; the house is read again
a few seconds after your next arrival.
Today's totals are written on the way out of the game (SaveBeforeExit).
```

Above `local SEP_SHOWN = " | "`:

```text
The game's text box does not draw a tab at
all, so tab-separated columns ran together on screen. The box you see now shows " | " where
the tabs are, and the text with the real tabs sits in a second, unseen text box. Select All
selects that one for Ctrl+C, so Excel still splits the paste into columns; the text you see
turns violet while it holds the selection. With the Comma separator both texts are the same.
```

## Startup.lua

Above `SecurePostHook("Logout", function() SaveBeforeExit() end)`:

```text
The game writes saved data only when you leave it, so that is when the list is built.
Logout and Quit run the save AFTER the game's own function was called
(SecurePostHook). As pre-hooks, an error in the save would have kept the game's function
from running at all, so you could not have logged out. The game writes saved data when the
UI is taken down, which is after this. ReloadUI stays a pre-hook: whether addon code still
runs after that call is not known.
```

## Scan.lua

Above `local function RunAll(steps)`:

```text
A reading is a list of steps. A step is a function that does one small thing
(reads one bag slot or one furniture piece, puts one finished container in place) and answers
true once it has nothing left to do. RunAll does a whole list here and now, for the moments
something needs the data at once (logout, the copy window, /ledger scan). The reader further
down hands the same steps to LibAsync one at a time.
```

Above `local guildTask = async:Create(FIL.name .. "GuildBankRead")`:

```text
Guild banks (opt-in, Inventory Toolset settings > Inventory window). Read when you
open one, kept in acct.guild by guild id, apart from what you own: the summary, Find, tooltips
and the Excel file never see them, only the inventory window does. A guild bank is the same for
every member, so a read on one account replaces the copy another account on this server made.
Read a slot at a time through LibAsync, not all in one frame (a full guild
bank is 500 slots). An item moving, another guild picked or the bank closing while it reads
drops the reading (StopGuildRead); nothing half-read is ever saved.
```

Above `local LEFT_GUILD_DAYS = 30`:

```text
Guild banks of guilds you left are kept for a number of days (slider,
30 recommended), then removed so old banks never slow the addon. The first login a guild is
missing marks the bank with the time; a guild that shows up again clears the mark. Only this
account's banks (other accounts' guilds can't be checked from here). To keep one, the copy
window lists each saved guild bank.
```

Above `local guildBankReady = false`:

```text
True once the game says this guild's bank has loaded (EVENT_GUILD_BANK_ITEMS_READY),
false again when the bank opens or another guild is picked. Nothing is read before that; the
game's own bank window waits for the same sign. Before, a read started one second after the
bank opened, loaded or not.
```

Above `-- A new reading of the house you are in, or nil when it is not a house of your own.`:

```text
Placed furniture can be read in steps as well as all at once. A house can hold
700 pieces, and all of them were read in one frame four seconds after every arrival in a
house of your own. The steps are one piece each and run through the reader
(LibAsync); it was 100 pieces every tenth of a second on a timer of its own.
```

## Price.lua

Above `local FIL = FurysInventoryLedger`:

```text
Fury's Inventory Toolset - market value
What your items would sell for to other players, for the Summary and the inventory window.
Prices come from a price addon the player already has: with LibPrice, from Tamriel Trade
Centre, Master Merchant or Arkadius' Trade Tools (the one picked in settings); without
LibPrice, from Tamriel Trade Centre on its own. Tamriel Trade Centre gives its sale average,
or its suggested price for an item with no recent sales. The other two give their average
sale price. Only unbound items that are not stolen count, and guild bank items never do.

Off means off: nothing here looks up a price until Market value is turned on and the Summary
or the inventory window asks. Prices are looked up one item per step through LibAsync, only
when it is calm (FIL.Calm: no fight, no crafting station, no item change in the last two
seconds), and kept for the session. Nothing new is saved except the day's total.
```

Above `function P.Age()`:

```text
How old the prices are
Only Tamriel Trade Centre prices come from a download. Master Merchant and Arkadius' Trade
Tools count your guilds' sales as they happen, so they are never "out of date" here.
Answers the age in seconds, or nil.
```

## SummaryAccounts.lua

Above `function View.History(view, per)`:

```text
Accounts are not played every day, so their saved days don't line up. With All accounts, each day any
account saved holds every account's last total up to that day. Before an account's first saved day it
counts with that first day: otherwise the day it was first read would look like a gain. An account that
never saved a total (the market value on an account where the Summary was never opened) counts with what
it has now, so it changes nothing. The change columns and the gold chart both read these days.
Only the account you are on is ever saved (FIL.RecordSnapshot), whatever the page shows.
```

## Summary.lua

Above `function FIL.RecordTotals()`:

```text
Today's totals on the way out of the game (logout, character switch, quit,
reload): how many items and how much of each currency, counted from the saved lists alone.
The vendor value is left to the Summary (FIL.RecordSnapshot, each time it is drawn): adding it
up means asking the game about every different item you own, and that was done here, in one
frame, at every logout. A value the Summary saved earlier today is kept.
```

Above `local warmTask = LibAsync:Create("FurysInventoryLedgerWarm")`:

```text
Makes the Summary's labels and fills ahead, a few each frame and never in combat,
so opening it later doesn't freeze the game while they are made. Only for players who have
opened the Summary before: for anyone else this makes nothing.
Through LibAsync, one control per step (it was 8 a frame on every computer).
```

## SummaryCanvas.lua

Above `local MAKE_FIRST = 40`:

```text
In chunks. On a character where the rows were not made ahead, drawing the
Summary had to make about a thousand controls in one frame (a freeze of a second or more).
Now one drawing makes at most MAKE_FIRST new controls. Every row past that is noted and made
over the next frames, top to bottom. Controls that already exist are used at once, as before,
so a later drawing is complete in one go.
The noted rows are made through LibAsync, one control per step, as many each
frame as this computer's frame time has room for. It was 20 a frame on every computer.
```
