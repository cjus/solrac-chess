# Insights: what your games say

**Insights** shows the mistakes you make most often, worked out from your own games. Open it
with **View → Insights**, or with **Insights** beside the import buttons in the Games window;
it is the window's third tab.

## What it shows {#shows}

- **How much is judged**: the games and the moves of yours Solrac has judged, and how many were
  mistakes or blunders.
- **What stands out**: the three causes with the highest rates, such as "Forks missed: 7 of 19
  chances, 37%". A rate is the times it happened out of the times it could have: the forks you
  missed out of the forks there were to play.
- **Where they happen**: in the opening, the middlegame or the endgame, as White or Black, and
  in which opening, when at least half of them have that in common.
- **The moves behind each rate.** Click one to open its game at that move. [**Explain**](learning.md#explain), in the
  panel, then says why the move was a mistake and what was better.
- **Also measured**: the other causes Solrac has enough of to state.
- **Not yet known**: the causes with too few chances to say anything yet.

The report starts once five games are judged, and a cause is stated once it has had ten
chances. Fewer could rest on a move or two read wrongly, so until then it says "not yet known",
never that you are weak at it.

## The causes {#causes}

| Cause | Out of |
| --- | --- |
| A tactic missed (a fork, a skewer, a discovered attack or check, a double check, a back-rank mate, a trapped piece, a mate threat, a mate in three or less) | the positions where Solrac's best line had it for you |
| A piece left hanging: your move left a piece to be won, and it was taken | every move judged |
| A threat missed: a piece of yours could be won, or you were threatened with mate, and your move didn't stop it | the positions with such a threat |
| A won game let slip: you were well ahead and didn't win | the games you were winning |
| A mistake in time trouble | the moves played with little time left (30 seconds, or a tenth of the starting time in a fast game) |

Only a mistake or a blunder is given a cause. An inaccuracy counts as a chance taken or not, but
is never blamed.

## How it is worked out {#how}

Solrac judges your games in the background with an engine of its own, as [**Review**](learning.md#review) does: every
position your moves need is searched, at Review's depth, one at a time. The causes come from
that analysis and from what is on the board (the pieces that can be won, the forks and the other
tactics along the engine's lines), never from a language model. It spends **no tokens**, and
nothing leaves your computer: the judged moves are kept by Solrac's database with your games.

Solrac judges:

- **The games you play in Solrac** against its engine, once they are over.
- **The games you import from [Lichess or Chess.com](games.md#sites)**, when your usernames are in [**Settings →
  Profile**](preferences.md#profile): your side is the one with your username.
- **Other games you load or import**, when your name in the profile is one of the players'.

Solrac is not affiliated with Chess.com.

A game shorter than eight moves each, or one not finished, isn't judged. A game is judged once.

A game of forty moves takes about half a minute on a recent Mac, so a hundred imported games
take about forty minutes of background work; the report shows from the fifth. Solrac waits a
little after it opens, pauses while you play a game or a puzzle, judges at most a hundred games
each time it runs, and carries on the next time.

**Judge my games**, at the top of the tab, turns this off until Solrac opens again.

On an iPad or an iPhone, Solrac judges your games only when you ask, since the device has one
engine, the one you play, and judging warms it. Open the Insights tab and tap **Judge my games
now**: Solrac judges while the tab stays open and nothing else needs the engine, and rests after
each search, longer when the device is hot. It waits while a game or a puzzle is on the board,
or while a review or the Engine drawer uses the engine, and the tab says why. Closing the tab,
or **Stop judging**, stops it; what is judged is kept.

The motif finders are good but not perfect (the fork's is right about nine times in ten), so a
rate is a guide. Each one links to its moves so you can check it.
