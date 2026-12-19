# Getting started

Solrac is a chess board you can talk to. You play against **Solrac**, the engine inside it
(cb2026), you can ask it why it played a move, and you can save and review every game. This
chapter takes you from the first start to your first saved game.

## Your licence

After you buy Solrac, an email brings a **licence key**. The first time you start Solrac it
shows **Activate Solrac**: type the key in (or choose **Paste**), give this machine a name if
you like, and choose **Activate**. **Lost your key?** is on the same screen.

- One key works on **three machines**. If three already use it, Solrac lists them, with when
  each was last seen, and lets you **Deactivate** one to free its place, or **Use another
  key**. Another machine can be freed twice in 30 days.
- To free this machine yourself, choose **Deactivate this machine** in
  **Settings → Licence**; Solrac asks for the key again before you play here.
- Activation gives Solrac a signed certificate that it checks on your machine, without the
  internet, each time it starts. It renews itself about weekly and stays valid for 30 days if
  the licence service can't be reached, so a short time offline never stops you playing. If
  it can't confirm the licence at all, it says so and offers **Try again**.
- On Linux, see [Solrac on Linux](linux.md) for downloading and starting Solrac.
- The key is kept in the system's secure storage: the macOS Keychain on a Mac, Credential
  Manager on Windows, and a file only you can read in Solrac's data folder on Linux.

## The welcome {#welcome}

The first time you start Solrac, and the first time you start each new version, a short
**Welcome to Solrac** takes you through five steps, with **Back** and **Next**:

1. **Welcome.**
2. **Tuning Solrac for this computer.** Solrac times your processor and how fast it draws the
   3D board, at High quality and, if that is too slow, at Medium and then Low. It takes about
   ten seconds, and **Next** waits for it. It finds the most that keeps Solrac smooth: High,
   Medium, Low, or the 2D board on a computer that draws even Low slowly. The **Graphics
   quality** (Settings → Interface) stays **Automatic**, which draws that level, and on the
   slowest computers the board's **View** (Settings → Scene) becomes the 2D board. If you have
   chosen your own since Solrac last set them, it keeps yours and says what it would have
   chosen; choosing **Automatic** later draws what it found.
3. **Moving around**: the mouse and keys on a computer, your fingers on an iPad.
4. **Make it yours**: what Settings holds, with **Open Settings**.
5. **Help is always here**: this help, with **Open Solrac Help**.

**Start Playing** ends it, and so does **Esc** once your computer has been measured. To see it
again, choose **Help → Getting Started** (on an iPad, **Getting Started** in the menus on the
left); its **Measure Again** button times your computer again.

## The window

![The Solrac window](images/window.png)

- **The board** fills the middle. Click a piece and then a square, or drag it.
- **The menu bar** is along the top of the window (the next picture shows it): **Solrac** (About, Settings, Quit), **Game** (New Game,
  Games Library, Take Back, Chess Puzzles, Copy FEN, Copy PGN, Paste Game, Save Game and more), **View**, **Audio** (the track
  playing, Pause, Next Track, Mute Solrac and Audio Settings…) and **Help**.

![The menu bar, with the Game menu open](images/menu-game.png)
- **The panel** is on the right: Solrac's face, under a **Solrac** section whose name you
  click to hide or show it (**Settings → Avatar → Show Solrac in the panel** does the same),
  then **Quick actions**, buttons that run left to right and wrap onto the next line, the same
  as the iPad's: Flip, the side view, Reset Camera, hide the panel, show the chess clock,
  New Game, Analyse and take back. Saving and pasting a game are in the **Game** menu, the board's labels
  in **View**. Your games are in
  **Game → Games Library**. Under them: whose move it is, the
  **Clock** in a game with a clock, how the position looks (the bar; click it for Engine
  Thinking), one line saying how strongly Solrac plays and how long it thinks per move (click it
  for the sliders), the **Opening**'s name and the list of moves. Hover a button to see its name.
  The draw, resign, Move Now and copying are in the **Game** menu, Engine Thinking in **View**
  (⌘E) and Help in **Help**.

  Solrac, Quick actions, the Clock and the Opening each open and close: click the name. Closed, the
  Clock still shows both times, small, and the Opening its code and name on one line; while
  Quick actions is closed, the button that hides the panel is at the right of its name.
  Solrac remembers which are open. At first the Solrac section and the Clock are. When the panel is taller than
  the window, it scrolls.
- **The chat** is the strip along the bottom of the board. Type in it, or press the
  microphone, to ask Solrac a question or to tell it a move. See [The chat and voice](chat-and-voice.md).

**Tab** hides the whole interface, the menu bar and the chat too, and brings it back.

Solrac spells the way your computer's language does: the British way when it is set to English
(UK), Irish, Australian or another English spelt like them, and the American way otherwise.

## Your first game

1. Open **Settings → Game** (⌘, then Game).
2. Under **New games**, pick what to **Play**: **White**, **Black**, **Two players** (one board,
   two people) or **Watch** (Solrac plays itself).
3. Pick a **Time control**, or **None** for no clock.
4. Set **Strength against you** under **Solrac**.
5. Choose **Game → New Game** (⌘N, Ctrl+N elsewhere). If a game is in progress, Solrac asks
   first whether to abort it; it stays in the Games Library, unfinished.

You can change Solrac's strength during the game too, with the strength slider in the panel (click the line under the evaluation to open it). The game in progress is
saved as you play, so quitting and starting again carries on where you were; a finished game
does not come back, and Solrac starts a new game of the same kind instead.

Solrac runs once at a time: starting it again while it is open brings the open window to the
front.

Next: [Playing a game](playing.md).

## Your account

Signing in to your solrac-chess.com account is separate from the licence: an account doesn't
prove a purchase. Open **Settings → Account** and sign in; your browser opens for the
sign-in and returns to Solrac. **Sign Out** is on the same page. The chat can use your account
to pay for its replies (see [The chat and voice](chat-and-voice.md)).

## Updates

When a newer Solrac exists, a card appears over the panel with **Download** and **Not now**,
once for each new version, and **Settings → Licence** keeps the line "Solrac … is
available". It can take up to a week to show, since it arrives with the licence's weekly
renewal. Download opens the download page; Solrac never replaces itself.

## Solrac for iPad {#ipad}

Solrac for iPad is for playing and learning with Solrac. Everything you do while playing a game is
there: all four kinds of game and every time control, the coaching chat with Talk and
Hands-free, the starter set of chess puzzles, Review, and every chess set, environment and room
paint. So is the coach without tokens: a [coached game](playing.md#a-coached-game),
[**Explain**](learning.md#explain) in the inspector's Moves tab with **Retry** and **Play this
out**, [**Insights**](insights.md) (when you ask), and importing your own games from Lichess
(see [Your games from Lichess](games.md#sites)). These use the iPad's one Solrac engine, the one you play, while no
game needs it, and say why when they have to wait. Some of the deep study tools are only in
Solrac for Mac, Windows and Linux, the full study workstation:

- **Engine Mind** and the **Opening Explorer**'s games (the opening's name shows in the
  Opening, at the top of the inspector's Moves tab).
- **Puzzle packs** beyond the starter set.
- **Editing a game in Analyse**: comments, symbols and variations. On an iPad, **Replay** steps
  through a finished game and shows a review's marks and better lines.
- **Importing PGN files.** Copying and sharing a game's PGN or FEN works on both, and so does
  importing your games from Lichess.
- **Playing on another computer**, and the Backups window.

To see what Solrac for Mac, Windows and Linux adds, visit solrac-chess.com.

The menus on the left open one sheet at a time: tapping another of them, such as **About
Solrac** while the Games Library is open, closes the open sheet first.

The inspector on the right has the same buttons as the panel on a computer, under the
evaluation bar, in **Quick actions**: Flip, the side view and Reset Camera (back to your seat),
hide the inspector and the menus, show the chess clock, New Game, Analyse and take back. They run left to right and wrap onto the next line, so a wider inspector
fits more on each. Hiding leaves the board alone on the screen: the handles at its edges bring
the menus, the inspector and the chat bar back. Your games are **Games Library** in the menus. The draw, resign, Move Now, Copy PGN, Copy FEN,
Paste Game and Save Game are in **Actions**, Help is **Solrac Help** in the menus, and Engine Thinking is the inspector's
**Engine** tab, or the **Engine drawer** above the Rail, which the Rail's brain button opens. A greyed button can't be used just now: tap it and the line under the buttons
says why, such as "Analyse a game once it is over".

Quick actions, the **Clock** and the **Opening** (at the top of the Moves tab) each open and
close with a tap on the name, so the move list has room on a smaller iPad. Closed, the Clock
still shows both times, small, and the Opening its code and name on one line. Solrac
remembers which are open; at first only the Clock is. While Quick actions is closed, the button
that hides the inspector is at the right of its name. With them all open, drag the inspector
to scroll it; the step buttons stay along its bottom. A small arrow in its lower right corner
says there is more below, as it does on every list in Solrac that scrolls, on a computer too.

To make the inspector wider, drag the short bar on its left edge toward the board; drag it back
to narrow it. The board and the chat bar make room. It never gets narrower than its buttons
need, nor so wide that the board has to move above it, and it stays as you leave it: Solrac
keeps the width for next time, and in a smaller window or at a larger Text size it is held
between those limits. Drag it all the way back to go to the narrowest.

To see only the board, touch and hold an empty square, or anywhere round the board, until the
ring round your finger fills: the menus, the inspector and the chat slide away together.
Touch and hold again to bring them back. A finger on a piece, or with a piece picked up, moves
pieces as always and never hides anything. The handle at the middle of each side still shows
or hides that side alone, and with a keyboard, **Tab** does what the long press does.

The chat bar has a handle of its own: a short bar just above it, along the bottom and
along the top alike. The chat bar floats a small margin in from the window's edge, as the menus
and the inspector do. Tap the bar, or swipe it toward the edge to hide the bar and toward
the middle of the window to show it, and the menus and the inspector stay where they are. The
inspector's handle likewise hides only the inspector. Hidden, the chat bar's handle waits at
the window's edge, clear of the home indicator, and dims after a moment as the others do.

### The iPad layout on a computer {#ipad-layout}

If you know Solrac for iPad, you can keep its design on a Mac, Windows or Linux computer:
choose **iPad** under **Layout** on Settings' **Interface** page, and Solrac uses it the next time
it starts. Nothing is taken away: the iPad layout has every feature of your computer's Solrac,
and your keyboard shortcuts all work. It only moves the menu bar's commands:

- **Actions**, at the top of the menus on the left, has the Game menu's commands and the View
  menu's: Reset Camera and Zoom to Fit, Show Labels, Show Panel, Larger Text and
  Smaller Text, and the Scene list.
- The menus have the Opening Explorer. Solrac's documentation and Quit Solrac stay in the Mac's
  menu bar (**Help → Solrac Documentation**, **⌘Q**); on Windows and Linux, close the window to
  quit.
- Engine Thinking and Engine Mind are on the inspector's **Engine** tab, and **Settings…** is
  in the menus, as on an iPad.

It is the iPad's design only: a computer has no on-screen keyboard, and you use the mouse and
keyboard as before. To go back, choose **Computer** under **Layout**.

## The voice's download

On a computer, an iPad or an iPhone, Solrac asks whether to download its voice (about 830 MB,
once), which reads replies aloud and hears what you say. It asks once you are on the board, a
few seconds after the welcome has closed, never on the loading screen or on top of the welcome.
It needs about 2 GB of free space while it unpacks.

Choose **Download** and, for as long as it runs, the notice above the Rail says how far it
has got ("Downloading Solrac's voice: 212 MB of 827 MB"), wherever you are in Solrac, so you
can play meanwhile. **Stop** ends it and keeps what has come: it counts as **Not now**, and
**Download** under **Settings → Avatar** carries on from where it stopped. If the connection
drops, **Try again** carries on too. Choose **Not now** to type instead: Solrac doesn't ask
again, and **Settings → Avatar** has **Download** when you want it. See
[The chat and voice](chat-and-voice.md).

## Chess puzzles

The first time you start Solrac it asks whether to set up chess puzzles, a one-time download of
4 MB. See [Chess puzzles](puzzles.md) for what they are, how they are set up and how to solve
them.

## Today {#today}

Once a day, after the welcome and Solrac's questions, **Today** may open with up to four things
to do, made from your own games and puzzles: your mistakes due to retry, puzzles on what you
miss most, a game against Solrac at your level, and your last game to review. Each is one
click; **Done** closes it, and **Game → Today** opens it again. It uses no language model and
no tokens. See [Today](today.md).

## Where to look things up

- **Help → Getting Started** shows [the welcome](#welcome) again.
- **Help → Solrac Help** (F1, or ⌘? on a Mac) opens the same help inside Solrac. A **?** on a page of Settings
  opens its part of the help. The icon at the top right of its panel opens it in a window of its own, for a
  second monitor: a **?** in Settings and a link in a page show their page there.
- [Keyboard shortcuts](shortcuts.md) lists every key.
- **Solrac → About Solrac** says which version you have; say so when you write to us. On an
  iPad, **About Solrac** is the last of the menus on the left, and the version is at their
  bottom.
- **Help → Feedback…** sends a note to PNXStudios. You need to be signed in.
- **Help → Solrac Documentation** opens the engine's book (cb2026), not this guide.
