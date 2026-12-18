# Your games, imports and backups

![The Games window over the board](images/games-library.png)

The **Games** window has three tabs: **My Games**, every game you have played, loaded or imported,
kept on your computer; the **Solrac Database**, over ten million games online, from today's
strongest online players to the historical games of the great tournaments and matches
([below](#database)); and **Insights**, the mistakes you make most, worked out from your own
games (see [Insights: what your games say](insights.md)). **View → Insights**, or **Insights**
beside the import buttons, opens it. Open it with **⌘L** (Ctrl+L) or **Game ▸ Games Library**, which show the
tab you used last, or with **⌘F** (Ctrl+F) or **Game ▸ Search the Solrac Database**, which show
the Solrac Database ready to type a name.

Every game you play in Solrac is saved as you play it: after each move, each takeback and each
new game, and when you quit. Every game you load or import is kept too. They are kept on your
computer, by Solrac's database, and **nothing is sent anywhere**.

If the status in the board's corner says **Local database unavailable**, Solrac can't use the
database on your computer that keeps your games and settings, so they aren't being saved, no
games are listed, and nothing can be imported or backed up. The status gives the reason after
those words. Once that reason passes, Solrac carries on by itself within half a minute;
**Try again** tries at once.

When the database can't be opened at all, a **Local database** window in the middle of the board
says why, and what you can do:

- **A newer version of Solrac saved it.** This version leaves it as it is, so the newer one
  still has everything. **Download the current Solrac** to carry on.
- **It is damaged.** Solrac offers its newest backup, with its date and what it holds:
  **Restore** it, or **Choose another backup…** from the list. With no backup, **Start with an
  empty database**.
- **The file isn't Solrac's.** **Show in Finder** to look at it, or **Start with an empty
  database**.
- **Solrac can't save to its folder** (the disk is full, it is read-only, or its permissions
  don't allow it). Solrac says which folder, and tries again by itself; **Try again** tries at
  once.

Nothing is deleted. Before a restore or an empty start, the old database is moved, untouched, into
a folder beside it named with the date, such as `chessdb-damaged-2026-11-19-091405`, and your
puzzles stay where they are.

## Saving and pasting games {#files}

**Game → Save Game** (on an iPad, and in the iPad layout, **Actions → Save Game**) writes the
game to the **Solrac** folder in your Documents folder, in a file named for the date, the time
and the players, such as `2026-10-22 15.04 Player vs cb2026 0.1.0.pgn` (the engine's name and
version). There is no dialog. A second game saved in the same minute with the same players gets
"(2)" after its name. A line under the panel's buttons says where it went ("Saved as
~/Documents/Solrac/...") or why it couldn't be saved.

**Game → Paste Game** (**Actions → Paste Game**) loads what is on the clipboard: a game (PGN) or
a position (FEN) to step through, or, if it holds several games, imports them (see below).

**Game → Games Library**, **⌘L** (**Ctrl+L**), opens the Games Library. **Analyse**, in the
panel's Quick actions, reviews a game once it is over.

**Game → Copy FEN** puts the position on the clipboard, and **Game → Copy PGN** the whole game;
**Game → Paste Game** loads them back (on an iPad, all three are in **Actions**). Tags,
comments, symbols and variations are kept as they were read.

## The Games window {#games}

On **My Games**, the games are listed newest first. Each row shows who played, its result (or that it is
unfinished), how many moves it had and when it was last played; a game you loaded or imported says
"added" and the date instead. The game on the board is marked **On the board**. A long list fills
in as you scroll. If you have no games, the window says so.

On an iPad, Games is a sheet beside the menus, with **Done** at its top right to put it away; the
board stays undimmed beside it.

Click a game to select it, then use the buttons along the top. They are the same on both tabs:
on the Solrac Database the ones for your own games (Carry on, Details, Delete) are greyed.

1. **Replay** loads it to step through from the start. A double click on the row does the same.
2. **Carry on** plays on from where an unfinished game was left, with who plays each side and the
   clock's times.
3. **Save PGN** writes it to the Solrac folder in your Documents folder, as above.
4. **Copy PGN** puts the whole game on the clipboard, ready to paste into an email, a forum or
   another chess program.
5. **Copy FEN** puts the position the game ends at on the clipboard, in FEN, the one line most
   chess programs and sites read to set up a position.
6. **Details** edits what the game says about itself: who played White and Black, their
   ratings, the event, the site, the date and the round (see below).
7. **Delete** removes it after asking again, **Delete this game?**: **Delete** or **Cancel**. It
   can't be undone.
8. **Import** brings in the games of a PGN file. Under the filters, **Import from Lichess** and
   **Import from Chess.com** bring in your own last games from those sites (see
   [Your games from Lichess and Chess.com](#sites), below).
9. **Backups** opens the Backups window, described below.

Hover a button that is greyed out to see why.

- **Carry on** is greyed for the game on the board, for a game that is over, and for a game that
  was loaded or imported, since such a game doesn't say who played it. **Replay** it instead, then
  choose how to play from there.
- **Delete** is greyed for the game on the board, and for the game Solrac will carry on with the
  next time it starts.
- **Details** is greyed while a puzzle is on the board: finish or leave it first.

### A game's details {#details}

**Details** shows the selected game's details in a sheet over the window, one field each: **White**,
**White's rating**, **Black**, **Black's rating**, **Event**, **Site**, **Date** and **Round**.
They are the game's PGN tags, so **Copy PGN**, **Save PGN** and the search all use what you
write. Change what you like and choose **Save** (or press Return), or **Cancel** (or Esc) to
leave them as they were. **Save** is greyed until something has changed.

- **The date** is written year, month, day with dots, such as `2026.12.14`; use `??` for what
  isn't known, such as `1858.??.??`. A rating is a whole number, such as `1500`.
- **An empty field** means the game doesn't say. For a game you are playing, it means Solrac's
  own: your name from your profile, Solrac's name, "Solrac game" and the day it was saved.
- **The game on the board** keeps what you give it as you play on, and when you carry on with
  it later. A game you carry on with keeps the names and the date it had.
- **The moves, the result and the time control** are the game's own, and aren't edited here.
- A game whose details you change is listed first, as one just played.

Type in the box at the top to **search**: only games whose players' names or tags (event, site,
date) have every word you typed are listed, ignoring case. It searches every game, not only the
ones on screen. **Clear** empties the box.

Under the search, the Solrac Database's filters ([below](#narrowing-the-list)) narrow your games
too: **Either, White, Black**, the side you had; **Any, Won, Drawn, Lost**, how the game went for
you; **Years**; **Opening**, an ECO code or its start ("B90", "B9") or words of its name
("najdorf"); and **Opponent ≥**, your opponent's lowest rating. Each change lists your games again,
and they work with the search. **Clear the filters** sets them all back.

- **The side, the result and the opponent's rating** need to know which side was yours, so an
  imported game, which doesn't say, is left out once you choose one of them. That includes the
  games imported from Lichess or Chess.com, for now.
- **The years, the opening and the ratings** come from the game's tags. A game you play in Solrac
  has the date it was saved, but no opening or ratings: give them in **Details**. Imported games
  have whatever their file gave them.
- A game you play or save while the list is filtered is listed once you change the filters, if
  they keep it.

The window moves by its title and resizes from its edges. It opens in the middle of the board each
time; if you move it, it stays where you put it until you close it. It closes with its **X**.

## The Solrac Database {#database}

![The Games window's Solrac Database, listing a player's games](images/games-database.png)

The **Solrac Database** tab finds games in the Solrac Database: over ten million games, from
today's strongest online players to the historical games of the great tournaments and matches.

It needs Solrac's licence and a connection. Whatever you have searched before is kept on your
computer, so it can be found again without a connection.

### Finding a player

Under **Players**, type a name, or part of one: "kasp" finds Kasparov, and "garry kasp" finds only
the Kasparovs called Garry. The players are listed with the most games first, each with how many
games they have and the highest rating they played at. Click one to list their games, newest
first.

- **Type at least two letters of a word.** A single letter (an initial) finds no one on its own:
  add the surname.
- **A player can be listed more than once.** The database keeps each spelling of a name apart
  ("Kasparov, Garry" and "Kasparov, G"), and an online player's handle apart from their name, so
  the same person can appear under each. Solrac never joins them, since two people can share a
  name: choose the one you mean.

### Finding an event

Under **Events**, type part of a tournament's or match's name ("linares", "wch") to list the
events of the historical games, each with how many games it has and its years. Click one to list
its games, oldest first.

### Narrowing the list

Above a player's or an event's games:

- **Either, White, Black**: the side the player had (a player's games only).
- **Any, Won, Drawn, Lost**: how the game went for the player. For an event, **1-0** and **0-1**
  are White's win and Black's.
- **Years**: from one year to another; leave either empty for no limit. Games whose year isn't
  known are left out once you set one.
- **Opening**: an ECO code, or its start ("B90", "B9", "C"), or words of the opening's name
  ("najdorf"). On a computer, point at a game's ECO code to see its opening's name, when the
  database has one.
- **Opponent ≥** (or **Rating ≥** for an event): the lowest rating.

The line above the games says how many the filters keep. Dates show as far as they are known:
"1996" for a game known only by its year.

### Opening a game

Click a game to select it, as on My Games, and double click it to open it on the board, to step
through, review, or play on from any move, as a pasted game opens. **Replay** opens the selected
game too, and **Save PGN**, **Copy PGN** and **Copy FEN** act on it as they do on your own games.
On an iPad, tap a game to open it; the sheet stays open, so you can try the next one. A game takes
two lines there: its date, result and opening, then the other player and the event.

A game you open replaces the game on the board, which is already saved in **My Games**. The game
you open is kept there too, so it opens without a connection from then on, with the credit its
source asks for written in it as PGN tags, which Save PGN and Copy PGN keep.

The Opening Explorer's strongest games open the same way: click a game's players there.

If the search, or the lookup that opens a game, stops unexpectedly, Solrac says so. Click the
game again, or close the Games window and open it again, to try again.

## Putting games in {#importing}

Importing PGN files is in Solrac for Mac, Windows and Linux, not on the iPad. On an iPad, your
games are the ones you play there and your own games from Lichess and Chess.com, which
**Import from Lichess** and **Import from Chess.com** bring in on an iPad too (see
[Your games from Lichess and Chess.com](#sites), below).

The same rule decides what happens to the text or file you give Solrac:

- **A single game, or a position**, is loaded to step through. It is also kept in your games,
  once: pasting or dropping the same game twice keeps it once. A line in the panel says what
  happened, such as "Loaded Morphy vs Duke, Paris 1858: 17 moves to step through", or "Not
  loaded" and why.
- **A text or file with more than one game, or a file larger than 1 MB**, is imported into your
  library. The Games window opens by itself and says how far the import has got, with **Stop**.

How to give it:

- **Drop** a `.pgn` or `.fen` file on the window.
- **Paste** with **Game → Paste Game** (**Actions → Paste Game** on an iPad).
- **Import**, in the Games window, opens a file dialog for a PGN file, up to 256 MB. It always
  imports, however many games the file holds.
- **Import from Lichess** or **Import from Chess.com**, under the filters in the Games window,
  brings in your own games from that site (below).

A file of thousands of games goes in within seconds. When it is done the window says what it did,
for example "Imported games.pgn: 11,000 added, 3 in your games already, 12 couldn't be read". It
lists only what applies:

- **added**: new in your library;
- **in your games already**: kept before; importing the same file twice adds nothing;
- **in the file twice**: the file held the same game more than once;
- **couldn't be read**: not a game Solrac could read;
- **too long to keep**: a game of more than 1,000 moves.

If you press **Stop**, the games already added stay, and the window says "Stopped importing" and
how many were added. Only one import runs at a time; another says "Not imported: an import is
under way". Older PGN files that aren't UTF-8 are read too. Comments, symbols and variations in a
game are kept as they were read, so a game you open to analyse keeps its notes.

If the local database is unavailable (see above), only a single game can be loaded: a file larger than
1 MB says "Not loaded", and a file of several games loads its first game.

### Your games from Lichess and Chess.com {#sites}

Give your username for a site in Settings → Profile (see [Settings](preferences.md#profile)),
and **Import from Lichess** or **Import from Chess.com** works in the Games window (hover one
that is greyed out to see why). Solrac fetches your last 100 finished games there, newest
first, and imports them as it imports a file: the window says how far it has got, **Stop**
stops it, and at the end it says what it did, for example "Imported your Lichess games: 37
games added, 63 in your games already". Importing again adds only the games you have played
since: the ones you have are counted as in your games already.

- **Only public games are read**, through each site's public data. Solrac sends the site your
  username and nothing else: no password, no account, no sign-in.
- **Only standard chess**: variants such as Chess960 are left out. Each game keeps what the site
  wrote in it: the players, ratings, time control, opening (from Lichess) and each move's clock.
- **Lichess** sends the games in one go, at about 25 a second, so 100 take a few seconds.
- **Chess.com** keeps games by month: Solrac reads your months newest first until it has 100
  games, going back at most five years. Chess.com updates these files up to once or twice a
  day, so a game you have just played may not be there yet.
- **When something goes wrong**, the window says so: "Not imported: Lichess has no player named
  …" (check the username in Settings → Profile); "… is busy: try again in a minute" (the site
  asked Solrac to wait, and Solrac doesn't ask it again for a minute); "… couldn't be reached"
  (no network, or the site is down).

Solrac is not affiliated with Chess.com.

## Carrying on after you quit {#resume}

When you quit (⌘Q, **Quit Solrac** in the menu, the Dock, or closing the window), Solrac saves
the game on the board and your settings before it goes. That usually takes a moment too short to
see; if it takes longer, a **Saving…** window says so. If the local database is unavailable for a
reason that can pass (a full disk, say), Solrac waits for it to come back, and
after ten seconds the window offers **Quit without saving**. When it can't be opened at all (see
above), nothing can be saved, so Solrac quits at once.
If you log out or restart the Mac while Solrac is open, macOS says Solrac stopped it: Solrac saves
and quits, and then you can log out or restart again.

If you quit in the middle of a game, Solrac carries on with it at the next start, as it was. The
clock starts again after your next move, so nobody loses time while Solrac starts. A game that was
over doesn't come back, but a new game of the same kind starts, with the time you set for new
games.

If you start moving, or load a game, before Solrac has found the old game, the old game isn't
taken up; it waits in your Games window and you can **Carry on** with it from there. While you
step through a loaded game, the game you were playing stays the one Solrac carries on with, and
closing the loaded game takes you back to it.

## Backups {#backups}

![The Backups window](images/backups.png)

On an iPad there's no Backups window: iPadOS backs up the app's files, and the daily backup
below still runs.

Solrac backs up your settings and your games once a day, a few seconds after it starts on a day
you use it, and keeps the last seven. The **Backups** window lists them, newest first, each with
when it was made ("the day's backup", "made when you asked" or "before a restore"), how many games
and settings it holds, and how large it is. A window with no backups yet says the first is made a
few seconds after Solrac starts.

- **Back up now** makes one at once.
- **Show in Finder** opens the folder the backups are kept in. On Windows the button says **Show
  in Explorer**, and on Linux **Show folder**.
- **Restore...** puts the selected backup's games and settings back. It asks again, with
  **Restore** or **Cancel**. Before it restores, Solrac backs up what you have ("before
  a restore"), so a restore can itself be undone by restoring that one. The game on the board
  stays on the board.

**Restore...** is greyed, with its reason when you hover it, when no backup is selected, while
your settings are still being saved ("Wait for your settings to be saved") and while an import
runs ("Wait for the import to end").

## Your settings

Window size, clock, strengths, lights, sound, notation, avatar, board look, text size and voice
choices are remembered between runs.
