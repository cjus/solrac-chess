# Learning from the engine

![The Engine Thinking window over the board](images/engine-thinking.png)

## The evaluation bar

The panel always shows an evaluation bar and the score in words. Click it to open the Engine
Thinking window.

## Review

The panel's **Review** button has Solrac search every position of your game's main line. It
marks inaccuracies (`?!`), mistakes (`?`) and blunders (`??`), adds a better line after
mistakes and blunders, and writes each move's evaluation into the game, along with which
engine and depth it used. Beside the Review button, "Reviewing N of M" says how far it has got
(then "Key moments N of M" while it looks closer at them), with a progress bar under it, and you can
cancel. Nothing is written unless the review finishes. The same position always gets the same
review. The button is greyed, with the reason on hover, while a review is under way, when a
position has no moves, or when the Games window has a newer version of the game (replay it from
there). On an iPad, the **Review** button is under the game's title in the inspector's
**Moves** tab, and when it is greyed the reason is written under it.

Under the move list, an **evaluation graph** shows a bar for each move, with marked moves as
dots; click one to see the move. It appears once the game has evaluations. Each move in the
list shows its evaluation beside it too, unless the list is too narrow to fit both, as it can
be in an iPad's inspector; the graph still shows every move's.

### The review's summary

![A reviewed game's graph, with each side's counts, accuracy and key moments under it](images/review-summary.png)

Under the graph of a reviewed game, a **summary** says how each side played:

- **Counts** of inaccuracies (`?!`), mistakes (`?`) and blunders (`??`), each side's own.
  Only the review's verdicts are counted, not symbols you or the PGN gave.
- **Accuracy**, from 0 to 100%: how much of its winning chances a side kept, move by move.
  It is worked out the way Lichess works out its accuracy. A slip in a sharp position costs
  more than one in a quiet or long-decided one, and a few bad moves pull it down hard.
- **Key moments**: the move that decided the game, chances that were missed (a mistake
  answered by another), the largest swings, and the only moves (a reply that alone kept the
  game in hand). Click one to see the position after it. Solrac looks at each moment again,
  more deeply, before it calls it one, and leaves out a moment that doesn't hold up. **play
  out** beside a moment plays the position out against Solrac (see [Play this out](#play-this-out)
  below).

### The game's story

![A reviewed game's story in its own window, written up with diagrams](images/story-window.png)

Under the summary, **Show story** opens **the story** of the game in a window of its own, written up as a chess book or a newspaper's chess column writes up a
game: the players, the event, the year and the result, then the story as running text with
no notation: who had which side, the shape of the whole game (decided early, a comeback, a
see-saw), the chapters it fell into, the key moments and why each mattered (a piece it left to
be won or pinned and when that piece was taken, what the reply did, what it cost, what the
better move would have done), the themes that lasted (a pin, an open file by a king, a weak
pawn), the pieces that never moved, the clock when the game has one, and how it ended. A game
you played here is told to you.

Under the passage about each key moment, and under the last one, a **diagram** shows the
position after that move, with the move lit and the move and who is to move written under it,
as in a book. The diagrams are pictures: read on, and the board stays where it is. The moves
the story names are links: click "move 17" or "Black's move 8" to see the position after that
move on the board.

The story's window can be moved by its title bar and resized from its edges. On a Mac,
Windows or Linux, the icon at the right of the row at its top opens it in a window of its own,
which you can put on another monitor; the same icon puts it back. On the iPad it is a sheet
over the board: **Done** closes it.

The chapters are marked on the evaluation graph by faint lines. Point at the graph to see
which chapter a move is in.

**Tell the story**, beside Show story and at the foot of the story's window, has the AI coach retell
the story in warmer words, as a coach
would tell a friend what happened. It keeps to the facts of the plain story and adds none of
its own: each passage is checked against them, and one that strays is told plainly instead.
How long it runs follows **Explanation detail**: Short tells the few facts that matter most,
and only Verbose tells the setting (the themes and the pieces that never moved). The told
story takes the plain one's place in the story's window, with the same diagrams, the moves it
names links, as the plain story's are.
Like a chat message, it goes to the chat's AI: Solrac Coach, paid with your tokens, or your
own provider under Settings → AI, and the first time it asks you to agree, as the chat does.
It is kept with the game: open the game again, even after Solrac restarts, and the told story
is there without asking again and spending more tokens. If the game or its review has changed
since, the told story no longer fits, so the plain story is shown again with a note, and
**Tell the story** tells it anew. **Game ▸ Copy PGN with story** copies the game's PGN with the
story you are looking at written into it, each passage a comment on the move it is about, after
that move's own comment. The story is never in the game's PGN otherwise, so it doesn't mix with your
own comments.

The summary and the story are saved with the game, so a reviewed game opened later from the Games window
or a PGN file shows it again. Evaluations that came with a PGN from elsewhere have a graph
but no summary, since Solrac didn't judge their moves.

## Explain

**Explain**, in the panel above the moves, says why the move on the board was good or bad.
Click its header to open it. It explains whichever move the board shows, in a game you step
through or analyse, a reviewed game, or a game that is over: step to another move and it
explains that one.

It says, in a few sentences:

- how good the move was: Solrac's best, good, an inaccuracy, a mistake or a blunder, and
  how the game stood with the best move and after this one;
- what the move left or allowed: a piece the other side then takes, a pin, a fork or another
  tactic in the reply, a mate, or the material it costs;
- the better move, and what it wins or keeps safe;
- whether it was a tempting move for a player at your rating, the one in Settings → Profile or
  the level you play against, a trap at that level;
- for a good move, the tactic it plays or the piece it saves, and what Solrac expects next.

How much it says follows **Explanation detail** in Settings: Short is the verdict and one
reason. How it says it follows your rating (Settings → Profile, or the level you play against):
below 1000 it explains each tactic it names in a sentence ("A fork is one piece attacking two
at once") and shows short lines; from 1000 it explains the rarer ones, such as a skewer; from
1600 it explains none and adds the evaluation in pawns ("White is better (+1.40)"); from 2000 it
gives the evaluation in pawns alone. The facts are the same at every rating. It names only
tactics Solrac recognises reliably, and says less rather than guess: "Solrac couldn't judge"
when its search gave no score.

Click a move it names to see its line on the board: the better move plays from the position
before the move, the reply from the position shown. Esc or a click on the board stops it.
**Mark the board** puts its arrows and rings on the position.

While it looks, it says "Looking at the move…". Solrac works it out with its own engine,
not the one you play, so it spends **no tokens** and works offline. On an iPad or an iPhone,
which have room for one engine, Explain is in the inspector's **Moves** tab and uses the engine
you play, which is free whenever no game is being played. While a review or something else has
that engine, Explain says "Explain waits:" and why, and carries on by itself when it is free. A
move it has already explained comes back at once. **Ask Solrac** sends the chat a question
about the same move, which, like any message, spends tokens and asks you to agree first the
first time.

Explain isn't available while you play a game, since Solrac gives no hints on your turn, or
during a puzzle: it says why.

### Retry a mistake

When the move on the board is one of your own mistakes (`?`) or blunders (`??`) in a game
Solrac reviewed, Explain shows **Retry**. Your side is the one you played in Solrac, or, for a
game imported from Lichess, the one your username in Settings → Profile played.

Retry puts the position before your mistake on the board as an exercise, on the puzzle card.
The opponent's move before it plays first, and the card asks **"What would you play?"** (said
aloud too when replies are read aloud). Make your move on the board:

- The review's better move, or any move that mates, solves it.
- Any other move is checked by Solrac's own engine, not the one you play, in a quick search
  (on an iPad or an iPhone, by the one engine there, which no game needs while you retry).
  A move that loses less than an inaccuracy's worth against the best solves it too; the card
  says which move the review preferred. A move that loses more is taken back, with a sentence
  on what it allows.
- The move you played in the game is always taken back.

**Hint** names the piece to move, then the move. **Show the answer** plays the review's line.
The card tells you the answer, and what you played in the game, only after you have tried or
asked to see it. **Back to the game** returns to the game where you were. The game, its result
and its clocks are never changed, and no clock runs while you retry.

Each try is kept with your puzzle attempts (it doesn't change the picker's count of puzzles
solved), and the position is in **My mistakes** in the puzzle picker (see
[Chess puzzles](puzzles.md#my-mistakes)), which brings it back on a schedule. It spends no
tokens.

### Play this out

After an inaccuracy, a mistake or a blunder, Explain has **Play this out**, and each key moment
in the review's summary has **play out**. It starts a new game against Solrac from the position
**before** the move, so you can find the better way over the board:

- You play the side you had in the game: yours in a game you played against Solrac, or in one
  you imported whose tags name your username; otherwise the side that made the move.
- Solrac plays at the level nearest your rating in Settings → Profile (a rating of 1220 is
  level 6, about 1200). Without one, it plays at the strength you last played against. This
  becomes Solrac's strength for your next games too; change it under Settings → Game
  (Strength against you). Hover over the button to see the side and the level.
- The game is **never rated**, even when it starts from the first move: it isn't a game
  played whole.
- With **Coach** on (Settings → Game → New games), the game is coached, as any game against
  Solrac.
- The clock is the one Settings → Game sets for new games. The game you were looking at stays
  in the Games window if it was saved there.

## After a game

When a game ends, a **Game over** notice offers **Play again**, **Analyse**, **Review this
game** and **Close** (**Done** on an iPad). **Review this game** analyses the game first, then reviews it, and its
summary and story appear under the graph when the review is done. The progress bar says
when Solrac is taking a closer look at the key moments. On an iPad, **Analyse** is
**Replay**: it steps through the game and edits nothing. Review there uses the game's own
Solrac once it isn't playing, and the button is greyed with the reason while it is.

## Analyse

Switch on **Analyse** to step to any position and play a move to follow or add a variation.
Right-click a move to edit its comment and symbols, promote or delete a variation, or delete
the moves from there. Edits are saved in your library as a new version. Editing is in Solrac
for Mac, Windows and Linux, not on the iPad (see [Solrac for iPad](getting-started.md#ipad)).

## Replay

Load a game and use Start, Back, Forward and End, or the arrow keys; on an iPad, they are the
buttons along the bottom of the inspector. **Play from here** carries
on from any position, including a variation, as any kind of game. It is greyed in a position
where the game is over: step back first.

## Engine Thinking

Press ⌘E, click the evaluation bar or choose **View → Engine Thinking** to open the Engine
Thinking window.
It shows the evaluation bar, depth, nodes, speed, hash use, tablebase hits, time and the line
the engine expects. While you play against Solrac it gives no hints on your turn. In a coached
game the hints are the Coach card's (see [A coached game](playing.md#a-coached-game)), and the
window says so.

On an iPad, the inspector's **Engine** tab shows the evaluation and the expected line, and the
**Engine drawer** shows it above the Rail (below).

When you step through or analyse a game, Solrac searches the position shown for up to 30
seconds. **Stop** ends the search at once, and **Think longer** searches on. If Solrac
stops working, **Restart Solrac** or **Try again** starts it again; the game carries on.
Click anywhere in Engine Thinking and the arrow keys step through the game as in the move
list (← and →, Home and End, ↑ and ↓ for variations), so you can watch each position's
analysis; Esc or a click elsewhere gives the keys back.

### The Engine drawer (iPad and iPhone)

![The Engine drawer above the Rail, with Solrac's best line](images/engine-drawer.png)

On an iPad or an iPhone, the **Engine** button on the Rail (the brain, between the field and
Send) opens the **Engine drawer**: a row of the Rail above it, with Solrac's best line so far.
From the left: a dot, amber while Solrac searches; the score from White's side; the line; the
depth Solrac has reached; and **Stop** or **Think**. Tap the button again to close it.

When you step through or analyse a game, or a game is over, opening the drawer starts Solrac
on the position shown, and each move you step to starts it there. It searches for up to 30
seconds; **Stop** ends the search and keeps its line, and **Think** searches on. It uses the
Solrac that plays your games, so it waits while that one is playing or reviewing a game, and
says so.

In a game you play, the drawer shows Solrac's own search while it thinks about its move. On
your turn it shows only the move Solrac played, never the reply it expects from you, and its
button is greyed: Solrac gives no hints in a game you play.

**In a window of its own** (Mac, Windows and Linux): the icon at the top right of the panel opens
Engine Thinking in a window you can drag to another monitor, move, resize or make full
screen. The icon at the top right of that window, in the same place, puts it back in Solrac's window. Closing it closes
Engine Thinking, which opens in its own window again the next time, with ⌘E or the evaluation
bar. ⌘E and F1 work in it as in Solrac's main window. Quitting Solrac, or closing its main
window, closes it too. Solrac Help has the same icon and works the same way.

## Engine Mind

![Engine Mind: the best lines as a tree of small boards](images/engine-mind.png)

Engine Mind is in Solrac for Mac, Windows and Linux, not on the iPad.

Press ⌘↑ (Ctrl+↑ on Windows and Linux) or choose **View → Engine Mind** to see a full-window 3D
view of Solrac's best lines, drawn as a tree of small boards with the main line (PV1) in front
and the next two lines behind. The toolbar has:

- **Back to the board** (⌘↓ or Ctrl+↓, or Esc) to leave the view.
- **Return to PV1** to frame the first moves of the best line again.
- **Freeze view** to keep the picture while you look: Solrac goes on searching and the clocks
  go on. **Unfreeze view** shows its lines as they come.

Drag to pan and use the wheel to move forward or back. Point at a board and the **board panel**
at the top left shows the position after that move, with the line in words and what each
piece is worth. Click a board to select its move: the arrow keys then walk the moves (→ along
the line, ← back, ↑ and ↓ between lines), and the **search tree** panel on the right shows how
the search settled it. Esc clears a selection first, then returns to the board.

## Camera close-ups

On a checkmate, and on a promotion, the camera draws in on the piece and circles its square (for
ten seconds after a mate), then pulls back. There is no switch for it. Turning the camera
yourself ends it.

You can also ask the chat to analyse a position, compare moves or explain an evaluation: see
[The chat and voice](chat-and-voice.md).
