# The chat and voice

Talk or type to Solrac along the bottom of the board. It can look at the position, play moves
you ask for, change settings and explain what it finds.

![The Rail, with Solrac's caption lit above it](images/rail-captions.png)

## The Rail

The strip under the board is the **Rail**. From left to right:

- **The dial**: Solrac's face with a ring of ticks. While you speak, the lit ticks show how loud
  the microphone hears you. While Solrac speaks, all of them are lit, and while it thinks, a lit
  run chases round.
- **The field**, "Ask, or say a move": type up to 500 characters and press **Enter**. The field
  takes the whole width between the dial and the buttons. If the chat can't run, the field says
  why, as "The chat is off: ...".
- **Engine**, on an iPad or an iPhone: the brain, which opens and closes the Engine drawer, a
  row above the Rail with Solrac's best line (see Learning, "The Engine drawer").
- **Send**, which turns into **Stop** while Solrac is working out a reply or speaking. Stop ends
  the reply, the speech and any line it is showing on the board.
- **Talk**, **Hands-free** and **Read aloud**, when the voice is ready (see below).
- **History**, which opens the **Chat history** window.

You can keep the Rail along the top of the window instead (Settings ▸ Interface ▸ Chat bar). On an
iPad it moves to the top by itself while the on-screen keyboard is up, so the text you type
stays in sight.

In the iPad layout the Rail has a handle of its own, a short bar just above it: tap it,
or swipe it toward the window's edge, and the Rail slides away alone, and back the same way. The
menus and the inspector keep their own handles.

**Tab** hides the panel and the Rail together, and shows them again. What you were typing is
kept. The chat can also have a window of its own (see below).

## What it does

- It **plays a move only when you ask**, and the board checks every move it plays. It asks
  **Yes** or **No** before starting a new game, resigning, loading a game over one in
  progress, or agreeing to a draw, and when you accept one Solrac offers. Answer in the chat
  or press the buttons.
- It can analyse the position (one to five lines, quick or deep), compare moves, review a
  move, find a threat, or explain an evaluation term by term. The same position gets the same
  analysis every time. Its explanations rest on what the engine found on the board and along
  its lines: a piece left hanging, a pin, a weak pawn, a fork or a skewer a line shows, what
  a line wins, what the other side threatens. It can also tell you the trap in a move that
  looks good: a capture or a check a player at your level would be drawn to, and what the
  engine answers (it takes the level you are playing against as your level, and a club
  player's when there is none). If a reply still names a move the analysis didn't give, a
  note under it says so.
- It can turn, tilt, zoom and fit the camera or face a side, and change the clock, strength,
  think time, lights, environment, sound and voice, and the labels.
- It can **open, close, detach and attach the windows** over the board: Engine Thinking, the
  Opening Explorer, the Games Library (and its Solrac Database), Help (at a topic), Settings (at a page),
  Chess Puzzles, About, Feedback, the chat's own window, Engine Mind, a
  reviewed game's story and Getting Started, the welcome's steps. Say
  "show me what the engine is thinking", "open Settings at Scene", "close that" or "close all
  the windows": it knows which windows are open, so "that" is the one you were looking at.
- It can **hide and show the whole interface** (the panel, the menu bar and the chat), as Tab
  does: "hide everything, I just want the board". With Hands-free on you can ask for it back;
  otherwise press Tab or Esc.
- It can take back, offer or answer a draw, copy the position or the game, save or load a game
  from text, step through a game, and play on from a position.
- When it describes a line, it **plays it out on the board** with arrows and rings, timed to
  its voice, then restores your game. A banner with **Stop** shows while it does. Press Esc,
  click **Stop**, click the board, hold Talk, type a message, step in the move list, or change
  the game, and it stops.
- While you look back at an earlier move in the move list, it talks about the position on the
  board, and its lines play from there. Afterwards the board stays on the move you were
  looking at.
- To make a point without moves ("the knight eyes d5", "f7 is weak"), it **puts still arrows
  and rings on the board**, green, red, yellow or blue, on the position the board shows. They
  stay until the next move, your next message, a step in the move list, or Esc.
- During a game it gives ideas, not moves, and nothing on your turn from the engine. That holds
  in a coached game too: there the Coach card's **Hint** gives the piece and the move when you
  ask it (see [A coached game](playing.md#a-coached-game)).
- During a chess puzzle it gives the puzzle's own hint when you ask (the piece to move, as
  **Hint** does), and never the solution: it shows no lines and doesn't analyse the puzzle.
- It can switch between the 3D board and the 2D board.

## What the coach knows of you {#knows}

Each new game starts a new conversation, but the coach can still look up what Solrac knows of
you, when you ask about your habits, your progress or what to work on ("what do I keep getting
wrong?"). It is a short note, built on this computer from your games and puzzles at the moment
it is asked, never from an earlier note:

- your rating band, and where the rating comes from (**Settings → Profile**, or the level you
  play against);
- the mistakes you make most, as rates from [Insights](insights.md) ("forks missed: 7 of 19
  chances"), only once Insights has enough games and chances to say; before that, "not yet
  known";
- how many of your own mistakes are due for practice, and the idea they miss most;
- your last few games: the result, the opponent, where and when.

Each part says the date it is from, and the coach is told not to guess what the note doesn't
say. It is sent to the chat's language model only when the coach asks for it while you are
using the chat, along with the rest of your message, as
[What it costs and what is sent](#what-it-costs-and-what-is-sent) says; nothing else of your
games leaves the computer. The same facts make [Today](today.md), which uses no model at all.

## Chat history

![The Chat history window](images/chat-history.png)

**History** opens a window you can move and resize. Your words are on the right and Solrac's
on the left, with small italic lines for what it did (a move played, a setting changed).
Errors are in a warning colour. In Hands-free, speech that wasn't meant for Solrac, such as you
talking to someone in the room, is shown dimmed as "Not meant for the chat, so it wasn't
answered."

## The chat in a window of its own

On a Mac, Windows or Linux, the icon at the top right of the Chat history window, **Open in its
own window**, moves the whole chat into a window you can drag to another monitor: the
conversation, and under it the dial, the field, Send, Talk, Hands-free and Read aloud. The Rail
and its captions leave the board, which grows into their room. What Solrac says is lit word by
word in its newest reply in that window, in place of the caption. Typing and voice work there
as on the Rail, and what Solrac does still happens on the board.

**Tab** hides the chat's window with the panel, and shows both again. Closing the window with
its red button hides the chat; Tab or **View ▸ Chat** opens it again. The icon at the top right
of the window, **Put back in Solrac's window**, puts the chat back on the Rail. Solrac
remembers where the chat is, and opens it in its own window after a restart if it was there.

## What it costs and what is sent

The chat is answered by a language model reached through PNXStudios' service, paid with your
**tokens**, so there is no key to set up. It works with a licence seat on this machine or with a
signed-in account. If you run out, the chat tells you so. What is sent to get a reply is what
you type or say (as text) and the position and analysis the question needs, through PNX Studios'
server to OpenRouter and the company whose language model answers, and, when the coach looks it
up, the short note on [what Solrac knows of you](#knows). Your voice itself, your games library
and your settings stay on your computer.

To use your own account with an AI company, or a model on your own computer, instead, see
[Using your own AI](own-ai.md).

![Solrac's chat asks before your first message](images/ai-notice.png)

Before your first message, Solrac tells you that what you type or say goes to the online
coach, the Solrac Chess AI Coach (or the provider you chose under **Settings → AI**), and asks: **Continue** sends your message, and
Solrac doesn't ask again; **Not now** (or Esc) sends nothing, and it asks again next time. You
can change your answer under **Settings → AI**.

## Voice

- **Talk**: hold Space or the Talk button, for up to 30 seconds. The notice above the Rail
  counts the seconds ("Listening: let go to send"). What you say is turned into text **on your
  Mac**, never sent and never saved. Until the voice has downloaded (once), Talk is greyed out,
  and its tooltip says why. The first time you hold Talk, Solrac asks first whether to download it
  (about 500 MB, once). While it downloads, the notice above the Rail says how far it has got,
  with **Stop**. If the voice couldn't download or load, the notice above the Rail says so,
  with **Try again** (also under **Settings → Avatar**): a download carries on from where it
  stopped, so a dropped connection doesn't start it over.
- **Hands-free** keeps the microphone open without a wake word. It waits for you to pause,
  ignores Solrac's own speech, lets you speak over it, and hears an unclear move twice and
  checks it against the legal moves. Half a move, such as "Bishop", waits a moment for the
  rest. It is off at each start. The button is greyed until the voice is ready, with the
  reason on hover ("Preparing the voice...", or "Unavailable: ..." and why). Each time you
  turn it on, Solrac does a **sound check**: it says "Sound check. Please say your name.",
  then you say your name. It measures how loud its own voice reaches the microphone and how
  loud you are, and sets how loudly you must speak to interrupt it halfway between the two.
  If the two are too close (loud speakers, a quiet voice), the chat says so: turn Solrac down
  or speak closer to the microphone. Stop always interrupts it. Nothing is sent to the chat
  from the sound check, and no sound check happens if replies aren't read aloud. If music or
  a sound plays (Settings → Scene → Audio), use headphones: the microphone then hears you and
  not the sound.
- **Read aloud** switches replies on (Always) or off (Never). **Settings → Avatar**
  chooses Automatic, Always, In voice mode (when Hands-free is on) or Never, and the voice.
  Automatic reads everything, except on a computer with a weak graphics card, where it reads
  only in voice mode ([On a slower computer](slow-computers.md)).
- The voice models (more than 800 MB) download once, each when it is first needed. Nothing
  downloads until you say yes: Solrac asks first, a few seconds after the welcome has closed
  for the voice that reads replies, and at your first Talk or Hands-free for the voice that
  hears you, saying how big it is and how much free space it needs: **Download**, or **Not
  now** to type instead. While it downloads, the notice above the Rail says how far it has got
  (beside the board on an iPhone with the Rail hidden), with **Stop**. Solrac remembers Not
  now and Stop, and **Settings → Avatar** has **Download** for later, which carries on from
  where a stopped download ended. Until then, replies aren't read aloud and Talk and
  Hands-free say why they wait.

## Detail and pace

Under **Settings → Avatar → Explanation**, **Detail** chooses how much Solrac says and how
many moves it plays on the board: **Short** is the point in a sentence with one short line of a
few moves, **Normal** (the default) a few sentences with a line or two, and **Verbose**
everything, with up to four lines of a dozen moves. The change applies from your next message.

Your rating (**Settings → Profile**, or the level you play against) sets how it says it: each
message tells the coach your rating and whether to explain tactics such as a fork or a skewer,
and whether to give evaluations in words or in pawns.

**Pace** (Standard, Relaxed or Slow; Relaxed is the default) sets how long Solrac pauses
between sentences and after each move it plays on the board, so you can take in what was said
and what moved before the next point. It changes the pauses, not the voice's speed.

## Captions

![Solrac's reply as a caption above the Rail, the word being said lit](images/captions.png)

What Solrac says appears as **captions** above the Rail, like subtitles in a film: a sentence
at a time, with each word lighting up as it is spoken, so the text matches what you hear. The
words already said are white, the word being said is teal and the rest are dimmed. A long
sentence is split at a comma so a caption is never a wall of text. The last caption stays for
five seconds.

The computer's moves are captioned and read aloud too ("Black plays knight f6.") while **Read
aloud** is on, whether you type or talk. When two engines play each other they are only
announced if you talk to Solrac.

Captions show even when **Read aloud** is off, or you can't hear, and for replies you typed: the
sentences come at reading speed instead. When Solrac describes a line, the moves and arrows on
the board arrive as the words that name them are spoken. While it thinks, a short note takes the
caption's place, and so does an error.

To turn captions off, clear **Show captions** in **Settings → Avatar**. Those notes and
errors still appear; **History** still has everything Solrac said.
