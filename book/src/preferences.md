# Settings, page by page

Open Settings with ⌘, (Ctrl+, on Windows and Linux) or **Solrac → Settings...**. On an
iPad, choose **Settings…** in the menus on the left. Changes take hold at once and are
remembered.

Settings has a list of pages down its left side: Profile, Game, Scene, Interface, Avatar, AI,
Add-ons, Account, Licence (Purchases in the App Store versions) and Network. Click or tap one to show it. A **?**
at the top of each page opens the part of this page about it; on Scene, scrolled down, about the
section at the top.

Some changes take a moment to arrive: a painted environment (the clouds take a few seconds),
or another chess set, board, table or floor, and an analog clock the first time. The board
keeps its old look meanwhile, and a small spinning pawn at the top of the board says what is
coming, such as "Changing the environment", until it is there. Picking a scene that changes
any of them shows the pawn at once, with "Changing the scene", until the whole scene has
arrived. Solrac Help,
the keyboard shortcuts, Feedback and About are in the menus: the **Help** and **Solrac** menus
on a computer, the menus on the left on an iPad.

On a Mac, Windows or Linux, Settings is a window you can move and leave open while you play. On
an iPad it is a narrow sheet, as tall as the menus, that opens level with the top of the
menus, just right of them with a small gap (at the left side when they are hidden), over the board.
The Games Library, Chess Puzzles and Solrac Help open the same way, and stop just above the chat
bar when it shows.
It is a quarter wider on the Scene page. While it is open the inspector and the chat bar slide
away, so more of the board shows behind it, and they come back when you close it (if you had
hidden them, they stay hidden); the menus on the left stay. The sheet is the panels' glass, as
see-through as **Panel opacity** makes it (Interface → Panels), and solid where it lies over
the menus, so their words never show behind its own; **Actions** is the same.
Its page scrolls (with a finger, or two fingers on a trackpad), and a small arrow in its lower
right corner shows while there is more below. Dragging the bar along its top moves it anywhere.
It shows the list of pages first: tap one to open it, and **‹ Settings** to go back to the list.
An open page's name is in the middle of the row along the sheet's top, between **‹ Settings**
and **Done**, and its **?** is a round button at the page's upper right. On a page, **Done**
goes back to the list, as **‹ Settings** does, so you can change one option after another; on
the list, **Done** (or Esc on a keyboard) puts Settings away. The **?** opens Help, and closing
Help brings Settings back on the same page. The sheet never dims the board, so you can see your changes as you make
them, and two fingers on the board beside it zoom and turn the board as they always do, to
look closer.

Settings shows only what works with the board you are using, and says so, section by section
and, inside a section, row by row. With the 2D board,
the Scene page has **View**, **Audio** and **Camera** (with only Black and white in it). On the
Floating board and in the Sketch view it has **View**, **Pieces**, **Board**, **Audio** and
**Camera**, with what that view's camera can't use greyed out and a line saying why. A note at the top of
the page names the board you are using and what comes back when you switch to the 3D board. The
View menu leaves out the camera with the 2D board; the Sketch view and the Floating board keep
it.

Solrac also remembers the size of its window. If the screen is too small for it, Solrac
shrinks the window to fit, keeping its shape, and remembers that size instead.

## Profile {#profile}

![Settings, the Profile page](images/preferences-profile.png)

Who you are, for Solrac. Each is optional, is kept on this computer, and stays when you
reset all settings.

- **Name**: the name on the games you play in Solrac, in place of "Player". Clear it to go
  back to "Player". Games saved before keep the name they had.
- **I have a rating**: switch it on and set your rating if you have one. Solrac's coach
  then shows you the tempting moves that matter at your strength, in every game. Without
  one, it takes the level you play against as your strength, and with no level (a game
  between two people, a loaded game, or Solrac at full strength) it assumes a club
  player's, and says so. Solrac's levels use Lichess's rapid ratings: a Chess.com or FIDE
  rating is usually lower than the same player's Lichess rating, so you may want to add a
  little. Your rating also sets **how Solrac explains**, in
  [Explain](learning.md#explain), the [coach's](playing.md#a-coached-game) hints and warnings,
  and the chat: below 1000 it explains each tactic it names and shows short lines, from 1000 it
  explains only the rarer tactics, from 1600 it explains none and adds the evaluation in pawns,
  and from 2000 it gives the evaluation in pawns alone. It is also the level Solrac suggests
  when you play a position out ([Play this out](learning.md#play-this-out), thematic starts).
- **Lichess username**: your name on Lichess, if you play there. With it, **Import from
  Lichess** in the Games window brings in your last public games (see
  [Your games from Lichess](games.md#sites)). Only the username is sent: no password, and
  nothing else of yours. A username is letters, digits, `_` and `-`, with no spaces; while
  what you type isn't one, a line under the field says so, and it isn't kept.

## Game {#game}

![Settings, the Game page](images/preferences-game.png)

**New games** comes first: what **Game → New Game** starts (see
[Playing a game](playing.md)), kept until you change it.

- **Play**: **White** or **Black** (you against Solrac), **Two players**, or **Watch** (Solrac
  plays itself).
- **Time control**: fourteen choices, fastest first, or **None** for no clock. A line under them
  says the choice in words.
- **Solrac's strength**, with **Watch** only: a slider for each side.

Under the heading **Solrac** are the settings that stay the same from game to game:

- **Strength against you**: a list of Solrac's levels, each with the rating it plays at, then
  full strength. It is the same setting as the panel's strength row, so a change in either
  shows in the other. A rating chosen in the
  panel shows here as that rating until you pick a level.
- **Think time per move**: from 0.1 to 10 seconds, 1 second to start. It is for games without a
  clock; when a clock is running, the clock decides how long Solrac thinks, and the slider is
  greyed out with a note that says so.
- **Allow takebacks against Solrac**: on to start. Turn it off and moves against Solrac can't be
  taken back, as in a rated game.
- **Let Solrac ponder on your time**: on to start. Solrac thinks about the reply it expects
  while you think, and keeps what it found if you play that reply. At its lower levels, below
  about 1600, it doesn't expect a reply, so it doesn't ponder. The box is greyed out if your
  Solrac can't ponder.
- **Cores for Solrac**: how many of your computer's processor cores Solrac thinks with, from 1
  to all of them. It starts at 1. More cores search deeper in the same time but leave less for
  everything else. Changing it restarts Solrac's engine, and the game carries on. On a computer
  with one core the slider is greyed out. The iPad has no such slider: Solrac always thinks
  with one core there, which keeps the iPad cool and its battery longer.

Under **Chess puzzles** (not on an iPad, which has the starter set):

- **Puzzle storage limit**: 500 MB, 1 GB (to start), 2 GB, 5 GB or No limit. As you train, Solrac
  downloads more puzzles until they take this much disk (see "More puzzles as you play" in
  [Getting started](getting-started.md)). The line under it
  says how much they use now. Lowering the limit stops new downloads but deletes nothing, even
  when the puzzles already use more than the new limit.

## Scene {#scene}

![Settings, the Scene page, with saved scenes](images/preferences-scene.png)

How the board looks and sounds, on one page: **View**, **Pieces**, **Board**, **Clock**, **Table
and floor**, **Background** and **Audio**, and then, under the heading **Advanced**, **Lights**
and **Camera**. Each is a section of its own,
with its name at the top. In the window at its usual size the sections are in one column; widen
the window past about 900 points and they are in two. The chips above them (View, Pieces, Board,
Clock, Table, Background, Audio, Advanced) scroll a section to the top, and the chip of
the section at the top is lit: its name is brighter and underlined, as a tab's is, and a chip
you point at is underlined too.

**Scenes.** A scene is a look you keep, with a name and a picture: all nine sections at once,
the board's whole look in one place, the view included, so a scene can be a 3D board, a 2D
board in its own colours or a drawing in the Sketch view.
Set them as you like, then **Save as scene…**, at the right of the row of pictures; type a name
and press Return (or **Save**). Solrac takes the picture itself, from where you are looking at
the board, without the panels. Your scenes are in a row of pictures at the top of the page, in
the order you made them, the one in use outlined; click one and every section changes to it.
When there are more than fit, the row scrolls sideways (the arrows at its ends, or a trackpad or
a finger), and it opens with the scene in use in view. Solrac has no scenes of its own: the row
starts empty, with a line saying what a scene keeps.

Above the row is the scene in use. Change anything in it afterwards, here, from the menus or by
asking Solrac in the chat, and it says **edited**, with a dot before its name and a dot on each
section you changed. Edits stay with the board but are kept in the scene only when you save:

- **Save** keeps your changes in the scene, with a new picture.
- **Revert** puts the scene back as it was saved.
- **⋯** has **Save as new…** (your changes as a new scene, leaving the first as it was),
  **Rename…** and **Delete…**, which asks first. Deleting a scene leaves the board as it is.

To rename or delete another scene, right-click its picture (on an iPad, touch and hold it, as
the line under the row says). On an iPad the whole page scrolls together under your finger,
with **Save as scene…** at the start of the row. The chips stay above it in one row:
swipe the row sideways for the rest, and tap one to jump to its section.

The View menu has your scenes too, under **View → Scene**: each scene, the one in use ticked and
marked edited, then **Save Scene**, **Save as New Scene…**, **Revert Scene** and **Scene
Settings…**, which opens this page. With no scenes yet it has **Save as Scene…**. Scenes are kept
on this computer with your games, and in its backups.

**A scene or setting that names an add-on you don't have.** A scene saved with a set, board,
table, floor, clock or sound that isn't on this computer (you removed it, or the scene came
from another computer) still opens: Solrac shows its own in that item's place, and a line
under the scenes says how many add-ons the scene uses and how large they are, with
**Download**. They download through **Settings → Add-ons**, and each takes its place by
itself when it is ready. The scene isn't marked edited meanwhile, and saving it keeps the
items it names. Choosing something else in that item's place drops it from the line.

![Settings, the Scene page with the 2D board](images/preferences-scene-2d.png)

With the 2D board, in the Sketch view or on the Floating board, the page shows only the
sections that board uses, and a note at the top says what it leaves out and that it comes back
on the 3D board. Picking a scene switches to its view, so a 3D scene brings the 3D board back.
A scene saved before scenes kept the view opens on the 3D board.

### View {#view}

- **Main view**: **3D board** (the photographic board and pieces, the choice to start),
  **2D board** (a large flat board, see [Playing a game](playing.md); the lightest on a slow
  computer, see [On a slower computer](slow-computers.md)), **Sketch** (the board and pieces
  drawn in ink on parchment, as a page of an inventor's notebook) or **Floating board** (the
  board afloat in a daytime sky, as an optical illusion: Solrac's pieces hang beneath it and
  yours stand on it).

Under it are only the looks of the view you are using: the Sketch view's in the Sketch view,
the 2D board's on the 2D board, and neither on the 3D or Floating board. A line says where each
one you aren't using shows.

- **Sketch view** (in the Sketch view):
  - **Paper and ink**: **Sepia ink** (brown iron-gall ink on parchment, to start), **Red chalk**
    (on cream paper) or **Blue paper** (grey metalpoint on blue paper, washed in brown).
  - **Boiling lines**: each line is drawn afresh ten times a second, so the drawing shimmers as
    a hand-drawn film does. Off to start.
  - **Notes and sketches**: the inventor's written notes and drafted studies round the board.
    Turn them off for a clean sheet with only the board. On to start.
- **2D board** (on the 2D board):
  - **Background**: **Midnight**, **Graphite**, **Slate**, **Forest**, **Wine** or **Sand**,
    each a swatch, or one of the same seven wood floors as the 3D board's, which puts the flat
    board on the floor, the floor a little darker so the board stands out.
  - **Light squares** and **Dark squares**: each from a colour picker with its own **Reset**.
    **Reset board colours** appears once you change either, and puts both back. The dark
    squares' colour is also the colour of the border round the board.
- **Show board coordinates**: the letters a–h and figures 1–8 round the board, on every board
  but **Carved oak**, which has none, and in every main view (the Sketch view letters them in
  ink round its board), on to start. The **L** key and the panel's labels button switch them
  too.

### Pieces {#pieces}

- **Chess set**: **Classic wood** (to start), **Ebony + maple**, **Medieval pewter**,
  **Lewis chessmen**, **Solrac Lightline** or **Solrac Mech**, each its pieces on its own
  board. **Medieval pewter** is a set of cast figures (a king with his sword, a queen, a
  bishop with his crozier, an armoured warhorse and a brick tower) in polished and blackened
  pewter on oak. **Lewis chessmen** is a set of squat carved figures after the 12th-century
  chessmen found on the Isle of Lewis: a king with his sword across his knees and a queen
  with her hand to her cheek, both on thrones, a bishop with his crozier, a knight on a
  pony, a warder with sword and shield for the rook, and small slabs for pawns, in ivory and
  red-stained ivory. Their board is old ivory too, its dark squares carved with knotwork;
  under **Board** it is **Carved ivory**.

  ![The Lewis chessmen on their carved board](images/lewis-set.png)

  The two **Solrac** sets are the Classic pieces' shapes in the casing of Solrac's robot,
  white ceramic against gloss black, with lights of their own, on a board of brushed steel
  and gun metal: **Solrac Lightline** is drawn with thin lines of light, up each stem and
  round each base and head; **Solrac Mech** is cut away over its stem to show ribbed black
  machinery, with a faint ring of light at its collar. The **Circuit** table and the
  **Edge-lit** clock are made to go with them; choose them under **Table and floor** and
  **Clock**. Hover a set to read what it is made of.

  ![Solrac Lightline and Solrac Mech](images/solrac-sets.png)

  Their lights follow the game. Every light is cyan, but a piece turns red as it is
  captured: from the moment you hold a piece over it that would take it, or Solrac's move
  sets off, until it is set down beside the board. Their board's lights pulse slowly while
  a game waits for its first move, are still once it is under way, and turn red when the
  game is over. The pulse rests when you leave Solrac alone for twenty seconds, and comes
  back when you move the pointer; with **Quality** at **Medium** or **Low** (**Interface**) it
  is off.
  The **Frosted + smoked glass** board's lights do the same, from a very light grey
  instead of cyan, and so do the **Circuit** table's and the **Edge-lit** clock's beside it.

  ![A pawn turning red as it is captured, and the board red when the game is over](images/solrac-lights.png)
- **Pieces**: any set's pieces, on any board (choose the board under **Board**), say the
  Medieval pewter figures on the maple and ebony board. Besides the six sets' pieces there
  are **Jade + black** and **Carrara + Nero**, the Classic pieces' shapes in stone, **1852
  Staunton**, the heavier Staunton of the first sets, with its carved knight, in boxwood and
  ebony, **Carved discs**, **Minimalist metal** and three metal sets. Choosing a **Chess set** sets the pieces
  and the board; when they come from different sets, **Chess set** says **Custom**.

  **Carved discs** are flat cream discs, as Chinese chess is played with: every piece is the
  same disc, and what it is is carved into its top inside a ring and painted in the cut. The
  drawings are the 2D board's. White's are bold outlines in red and Black's solid figures in
  black, so the two sides differ by shape as well as by colour. Every disc is set down the
  same way round, upright for the seat you see the board from: **Flip** turns them all to
  read from the other player's seat. Turning the camera yourself, or the side view, leaves
  them as they are.

  ![The carved discs on the Classic board](images/carved-discs.png)

  **Minimalist metal** is a modern set of plain turned pieces, each rising in one curve
  from a narrow band at its foot: a pyramid on the king, a lid and a ball on the queen, a
  slanting slit cut into the bishop's head, an egg on the pawn. The knight is a horse's head
  cut square, with an eye and a notch for its ears, and the rook a square block with a cross
  cut in its top. The pieces are cast in antique silver for White and bronze for Black,
  with a speckled, mottled surface and darker metal in the cuts. The board made to go with
  them is **Frosted + smoked glass**, under **Board**.

  ![The Minimalist metal pieces on the Classic board](images/minimalist-metal.png)

  The three metal sets are the Classic pieces' shapes turned in metal: **Brushed steel +
  gun metal**, **Chrome + black ruthenium** and **Brass + black nickel**. Each dark side is
  the dark metal of one of the metal sheet boards under **Board**, so each set has a board to
  match: the **Gun metal sheet**, the **Black ruthenium sheet** and the **Black nickel
  sheet**. They look handled: fine scratches, a few small dents, and edges worn through the
  dark finish to the brass, silver or nickel under it. The brushed steel is brushed round
  each piece, as on a lathe, so its highlight spreads round it instead of shining in one spot.

  ![The Brass + black nickel pieces on the Black nickel sheet](images/metal-sets.png)

The Sketch view draws the pieces in ink, and the Floating board hangs them from the board, so both
have this section. The Sketch view has **Pieces** but no **Chess set**: it uses only a set's
pieces, and rules its own board in ink. The 2D board draws its own pieces, coloured under
**Interface → 2D board**.

### Board {#board}

**Board** (3D board and Floating board; greyed out in the Sketch view, which rules a board of
its own in ink, with a line under it saying so): the sets' boards, the last of them **Steel +
gun metal**, the two Solrac sets' board (brushed metal squares in a dark metal frame, with a
thin line of light round the squares, another round its edge, lit coordinates and a faint
light between the squares), and **Frosted + smoked glass**, the same board in glass, made to
go with the **Minimalist metal** pieces: frosted and smoked glass squares in a black glass
frame, with its lines and coordinates lit a very light grey, and the pieces mirrored in the
glass; then, under a line, six boards with edges of their own,
each in its own woods: **Regency** (a carved, stepped border under a raised field, in bud
rosewood), **Rounded** (large rounded corners, in golden rosewood), **Bevel** (a wide
bevel on an ebony frame banded in golden rosewood), **Raised field** (the squares standing
above a matt walnut frame), **End grain** (a thick end-grain block standing on a thin
rosewood base frame) and **Carved oak** (a deep oak box standing on four corner posts, with
carved mouldings round it: leaf tips, egg and dart, and a band of small fans; its squares are
tiles of the same oak, the dark ones dyed a darker brown). The chess clock and the captured
pieces move to suit each board's size; beside Carved oak, whose squares stand 13 cm above the
table, the captured pieces stand on the table, below the squares, as beside a real box, and
the clock stands on a small carved oak table made to match the board, which lifts it to just
under the squares.

![The Carved oak board, with the Lewis chessmen on it](images/carved-oak-board.png)

![The Frosted + smoked glass board, with the Minimalist metal pieces on it](images/glass-board.png)

Under another line come two **stepped** boards, each square the top of a block of its own
height: **Terraced** (maple and ebony blocks falling in steps from a8 down to h1, in a thin
ebony frame) and **Wooden posts** (maple and walnut posts in a walnut tray, a ridge from a8
to h1 falling to a1 and h8). Every board but Carved oak carries its coordinates on its frame,
or on the tray's rim. The pieces stand on their squares' tops and are lifted over the steps as they
move, and the camera looks at the middle of the board's height, so all of it fits. The
clock stands beside a stepped board on a wooden column, in the
board's own woods, which lifts it halfway up the squares so the tall blocks don't hide
it. The Floating board draws a stepped board thin, its steps with it.

![The Terraced and Wooden posts boards](images/stepped-boards.png)

Under another line come five **vinyl** boards, the roll-up tournament boards used before the
weighted rubber ones: **Brown vinyl**, **Green vinyl**, **Navy vinyl**, **Burgundy vinyl** and
**Black vinyl**. Each is a thin printed sheet in the 2D board's buff with its own dark colour,
a thin line round the squares and the coordinates printed close to them. A sheet that has
lived rolled up never lies quite flat again, and these don't: a corner stands off the table,
an edge keeps some of the roll, and a low swell or two crosses the sheet. The pieces stand
on them as on any board. Their buff is lighter than any set's light pieces, so the orange
line below shows with every set.

![The Green vinyl board from a low seat, a corner off the table, and the Burgundy vinyl board from White's seat](images/vinyl-boards.png)

Under a last line come five **metal** sheets: **Dark copper sheet**, **Gun metal sheet**,
**Black ruthenium sheet**, **Black cobalt sheet** and **Black nickel sheet**. Each is a flat
sheet of brushed light steel, its dark squares a metal of its own: antiqued copper, a warm
gun metal grey, glossy black ruthenium, matt black cobalt (the darkest) or a cooler black
nickel. Four small chrome balls under the corners lift the sheet off the table, so a thin
gap shows beneath it from a low seat. The pieces stand on them as on any board, and the
captured pieces and the clock stand on the table below. The Floating board draws them thin,
and their balls with them.

![The Dark copper sheet from White's right, a chrome ball under each corner](images/metal-boards.png)

Some pieces are hard to tell from some squares (the pewter figures on maple, say), and then an
orange line under **Board** says so: "These pieces are hard to see on these squares." You can
still play with them.

### Clock {#clock}

The 3D board's chess clock.

- **Show the chess clock**: the clock stands beside the board, on to start. In a
  game with no time control it is there but not set (`-:--`, or the analog hands at 12). Off,
  nothing stands there, and the board, the captured pieces and the camera take back its room;
  the panel's clocks stay. The panel's chess clock button switches it too.
- **Style**: which chess clock stands beside the board.
  **Analog** is the usual one: a wooden clock with two dials, whose hands, flags and buttons
  follow the game (see [Playing a game](playing.md)). **Digital** shows the times in figures.
  **Edge-lit** is the digital clock in dark metal with lines of light, made for the Solrac
  sets: its lights follow the board's, and turn red when the running side's time is short.
  **Analog, carved oak** is the analog clock in the oak of the Carved oak board's light
  squares, a shade lighter. Those two are free downloads in **Settings → Add-ons**, and are
  listed here once they are on your computer.
  Solrac remembers your choice, and a scene you save keeps it.
- **Clock shell** (the digital clock): the colour of the clock's shell. Pick it from
  the colour picker, or click a swatch: **Original black** (the usual one), **Cognac** or
  **Burgundy**. **Reset** appears once you change it. An analog clock is its own wood and the
  Edge-lit its own metal, so the row isn't shown for them.
- **Position**: which side of the board the clock stands on, as you see the board
  from White's seat, **Left** or **Right**, Right to start.

![The chess clock with a cognac shell beside the board](images/clock-colour.png)

### Table and floor {#table-and-floor}

- **Table**: what the board stands on. **None** leaves it on its backdrop; or one of nine
  tables. Seven are wood. Four are each in a wood of their own, with their own edge: **Farmhouse oak** (a thick white-oak top glued from
  wide boards, square edged; the table to start), **Mid-century walnut** (one walnut panel, its edge undercut so it
  looks thin, on splayed legs), **Library mahogany** (a moulded ogee edge) and **Café
  ash** (pale ash with a rounded bullnose edge and big rounded corners). The other three are in the oak of
  the **Carved oak** board, one for each of its finishes, so the board can stand on its own
  wood: **Clear oak** (the light squares' oak, with a wide chamfer), **Stained oak** (the box's
  stained oak and its moulding, a quarter-round under two small steps) and **Dyed oak** (the
  dark squares' dyed oak, with a broad thumbnail edge). Two are metal, made for
  the Solrac sets: **Hull** (gun-metal plating, with seams, vents and conduits round a calm
  plate under the board) and **Circuit** (a dark metal top with traces of light running out
  from the board, which pulse and turn red with the board's lights). The table sits under
  whichever board you choose.
- **Floor**: the wood floor under the table: **None**, **Oak planks** (to start), **Smoked
  oak**, **Herringbone** or **Walnut planks**, or one of three in the Carved oak board's oak:
  **Clear oak planks**, **Stained oak herringbone** or **Dyed oak planks**. It runs out to the horizon, a little darker far
  away, as a room's floor does. The tables are large and square, so from a player's seat the
  board is surrounded by table: the floor shows past the table's edge when you turn the camera
  low, or in a tall window.

![The board on the Farmhouse oak table, smoked oak floor beyond](images/table-farmhouse.png)

### Background {#background}

**Environment**: what surrounds the board. The list holds **None** (the choice to start: plain
grey, with the floor running out to it), **Room paint**, **Slate**, **Gray slate**, **Violet nebula**, **Blue nebula**, **Clouds at sunset**
and **Clouds at night**. A spinner shows while a sky is being painted.

![The board in front of a plastered wall painted plaster grey](images/room-paint.png)

With **Room paint**, the room is a wall of your own colour, and more controls appear:

- **Wall paint**: a colour picker, and swatches for **Plaster grey** (the usual), **Gallery
  white**, **Warm greige**, **Sage**, **Dusty blue**, **Terracotta**, **Deep navy** and
  **Charcoal**. The name of the paint shows beside the picker, or **Custom colour**. **Reset**
  goes back to Plaster grey.
- **Finish**: **Smooth**, **Fine stucco** or **Rough**, how rough the plaster is.
- **New texture**: plasters the wall again, the same paint on a different wall.
- **Colour in the light**: from 0 to 100 % (25 % to start), how much of the wall's colour
  reaches the board and the pieces' lacquer.

### Audio {#audio}

![Settings, the Scene page's Audio section: the soundscape's picture and a line for each ring](images/preferences-audio.png)

Everything the scene plays, as a **soundscape**: three rings of sound round the board. The
section shows its picture and a line for each ring; **Edit soundscape…**, under the picture
at the left (or a click on the picture), opens it. A scene keeps all of it, so a rainy-night scene can bring its rain back.

![The soundscape: the rings round the board, and the choices for each](images/soundscape.png)

The picture is the board from above, with you at the bottom:

- **Board**: what is on the table, close and clear. **Pieces landing**: **Wood** (to start),
  wood on wood as each piece reaches its square, heard in the middle, or **Off**. **Clock
  button**: **On** (to start), a press of the chess clock after each move in a game with a
  clock, or **Off**; heard in the **Middle** (to start) or **Placed** round the board.
  **Solrac** is heard across the board. **Effects**: one volume for the pieces and the clock,
  0 to 100 % (70 % to start). Switching the pieces or the clock on, placing the clock, or
  letting go of Effects plays it once, so you hear it without waiting for a move.
- **Room**: inside the room's walls, a little way off.
  - **Acoustics**: **None** (to start), **Small study room**, **Club room** or **Tournament
    hall**: the room's echo. A study's books and curtains soak most of it up; a club room
    less; a tournament hall's bare floor and high ceiling hardly at all, so it rings long and
    clear. It is heard on the music and the room's sound. The pieces, the clock and
    Solrac are right in front of you, so they have none, and nor does the outside's sound,
    beyond the walls. Music shows the room best; a steady sound, such as a fan, hides it. A
    room is about as loud as none: it changes the space, not the volume.
  - **Music**: **None** (to start), or one of Solrac's genres of calm, instrumental music made
    for thinking (until the first genres come with a later version of Solrac, the list has
    only None); **Random** (to start; never the same track twice running) or **In sequence**;
    its volume (50 % to start). While a track plays, its name shows with **Pause** and
    **Next**. Each track fades into the next.
  - **Sound**: **None** (to start), **Fireplace**, **Café**, **Library**, **Living room**
    (a fridge's hum and a faint wall clock), **Grandfather clock**, **Cat purring**, **Ceiling
    fan**, **Air conditioner** or **Fan heater**, and its volume (50 % to start).
- **Outside**: beyond the walls, heard through them: quieter and softer.
  - **Sound**: **None** (to start), **Rain**, **Thunderstorm**, **Wind**, **Ocean**,
    **Forest**, **Stream** or **Summer night**, and its volume (50 % to start).
  - **Window**: **Closed** (to start) or **Open**, which lets more of the outside in.

The room's sound and the outside's play together, with the music: a fireplace on your left and
rain outside, say. Each sound plays for as long as it is chosen, looping without a break. The
list shows only the sounds that are on your computer; when there are more, it ends with a line
saying they are in **Settings → Add-ons**, where you download, cancel and remove them (about 2
to 13 MB each). The same goes for the sets, boards, tables, floors, clocks and avatars on the
Scene page: each list offers what is installed, and **Add-ons** lists everything.

**Where each sound plays**: **Around** (to start) fills its ring, as recorded, all around you.
**Placed** puts it at one place on its ring, shown as a marker. A sound stays on its own ring:
drag its marker round it, or click its name, then click where on the picture it should go or
use the left and right arrow keys. Positions are your seat's: turning the camera, or playing
Black, doesn't move a sound. Two speakers can tell left from right, but not in front from
behind, so a sound behind you is only a little softer and quieter.

While Solrac speaks, and while you hold Talk, the music and the sounds go down, and come back
after (Settings → Avatar → Voice and music turns it off). With **Hands-free** on and music or a
sound playing, the soundscape suggests headphones, so the microphone hears you and not the
sound. On an iPad the sound pauses while Solrac is in the background, and comes back where it
left off.

### Advanced {#advanced}

The last two sections, **Lights** and **Camera**, are under the heading **Advanced**, after
Audio: the fine tuning of a scene, which most scenes leave as it is. They share one chip,
**Advanced**, which brings the heading and Lights to the top. In a wide window the two are side
by side.

### Lights {#lights}

**Sun** (about 81 to 5200 lux, 650 to start) and **Fill** (12.5 to 800 %,
100 % to start). Both reach three stops (a doubling each) either side of where they start.
Under **Board**, **Shine** (0 to 100 %, 10 % to start) is the sun's and the room's highlights
in the board's lacquer, and **Reflection** (0 to 200 %, 50 % to start) is how much the board
mirrors the pieces, where 100 % is what real lacquer reflects. Under **Pieces**, **Clearcoat**
(0 to 100 %, 100 % to start) is the glossy shine on the pieces.

Under **Environment reflections** you choose what the pieces reflect of what is round them.
**Board** (off to start) lights the pieces by the board as well as the room: metal pieces
reflect the board's colour, and wooden ones pick up its warmth. With it on, **Table**, **Floor**
and **Background** (each off to start, so a new scene reflects none of them) add the table the board stands on, the floor under it,
and the sky or the wall behind: untick one and the pieces no longer show it. With all three
off, the pieces reflect the board and the room's plain light, and take no colour from a painted
wall or a bright floor. **Strength** (25 to 250 %, 100 % to start) is how
strongly: 100 % is their true light. All of these show on the 3D board, and are greyed at
Medium and Low quality, which leave them out: a note under the heading says so, and its link,
**Interface → Graphics**, opens the page where you change **Quality** to **High**. **Reset**, beside **Adjust on
the board…** under the sliders, puts the light back as it starts. You can also ask Solrac in
the chat to change the lights.

![Metal pieces without and with Environment reflections' Board](images/reflect-board.png)

**Adjust on the board…** puts Settings away and shows the five sliders in a small panel over
the board, so you can judge the light on the board itself: at the board's left on a computer
(drag it anywhere), and in a bar along the bottom of the board on an iPad. Turn and zoom the
board as usual while it is there. It names the scene in use, with a dot when its lights are
edited. **Reset** puts the light back as it starts, and **Done** (or Esc) brings Settings back
at Lights.

### Camera {#camera}

How the camera draws the board: black and white, then the lens and what it does to the picture.
The 3D board uses all of them. The Floating board and the Sketch view are 3D views too, and use
what fits them; the rest is greyed out, with a line saying why:

- **Floating board**: Exposure, Glow, Vignette, Warmth, Contrast and Saturation. Its illusion
  needs its own long lens, sharp at every depth, so Lens and Background blur are greyed.
- **Sketch view**: Lens and Vignette. Its ink has no blur or glow and keeps its own tones, so
  Background blur, Exposure, Glow, Warmth, Contrast and Saturation are greyed, and so is Black
  and white: the Sketch view keeps its own ink and paper.
- **2D board**: Black and white only, with a line saying where the rest are.

**Black and white** draws the board in black and white: the 3D board at any quality, and the
2D board with its background and pieces. **Off** (to
start) keeps it in colour. **Mono** is plain black and white: the brightness your eye already
sees in the colours. **Grit** is punchy, with deep blacks, bright whites and coarse grain, like
high-contrast film. **Selenium** has cool purple-black shadows and neutral whites, like a toned
fine-art print. **Film** has a gentle curve, fine grain and faintly warm paper. **Mono +
sharpen** is Mono with its fine detail sharpened (on the 2D board, whose drawings are already
sharp, it is Mono). Only the board turns grey: the panels, the menus and the chat stay in
colour, and so do the Sketch view and the Engine Mind view. The arrows and marks on the board turn grey with it; they still show by their brightness
and shape. The grain of Grit and Film stands still: the same pattern on every frame, whether
the board moves or not.

![The board in each look: Off, Mono and Grit above; Selenium, Film and Mono + sharpen below](images/monochrome-looks.png)

**Lens**: **Wide · 28 mm**, **Standard · 45 mm** (to start), **Portrait · 85 mm** or
**Telephoto · 135 mm**, the focal lengths of a full-frame camera. The lens changes how much the
camera takes in, from where it is: Wide shows more of the table and the room round the board,
Portrait and Telephoto come in closer on it. Zoom in or out to your liking; through Telephoto
you can zoom out until the whole board is in the picture. **R** and **Z** put the camera where
they always do, whatever the lens, and changing the lens doesn't move it.

![The board from the same place through the Wide, Standard and Telephoto lenses](images/camera-lenses.png)

**Background blur**: how much the lens blurs what lies beyond the board, the table's far end and
the room. **None** keeps everything sharp, close-ups too; **Light**, **Natural** (to start) and
**Strong** blur more. The board itself stays sharp whichever you choose. With a set or a board
that has lights on the table, Strong blurs no more than Natural, so the lights don't haze.

**Exposure**: brighter or darker, from −2 to +2 stops (0 to start), as a camera's exposure dial.
The pieces' reflection in the board keeps step.

**Glow**: the soft glow round the brightest highlights and lights, from 0 to 300 % (100 % to
start).

**Vignette**: the picture's corners darkened, from 0 (to start) to 100 %.

**Warmth**: the picture's colour temperature, from −100 % (cooler, towards blue) to 100 %
(warmer, towards amber); 0 (to start) leaves the scene as it is lit. A little goes a long way.

**Contrast**: how far apart the picture's darks and lights are, from 90 % to 115 % (100 % to
start).

**Saturation**: how strong the colours are, from 50 % (muted) to 150 % (rich); 100 % to start.

![The board as it starts, warmer, cooler, with more contrast, richer and muted](images/camera-colour.png)

Background blur is greyed at Medium and Low quality, and Glow at Low, which leave them out,
with a line saying so and a link, **Interface → Graphics**, to where you change the quality; Warmth, Contrast and Saturation work at any
quality. **Reset
camera** puts the lens, blur, exposure, glow, vignette, warmth, contrast and saturation back
as they start; it leaves Black and white as it is.

## Interface {#interface}

![Settings, the Interface page](images/preferences-interface.png)

How Solrac itself works, which isn't part of a scene.

- **Text**: **Text size** has five steps: 90, 100 (the usual), 115, 130 and 150 %. Choose
  one from its list. ⌘+ and ⌘− (the View menu's Larger Text and Smaller Text) change it too.
- **Layout** (Mac, Windows and Linux): **Computer** (to start), with the menu bar along the top
  and the panel on the right, or **iPad**, Solrac for iPad's design: the menus on the left, the
  inspector on the right, a handle on each side, and Settings as a sheet. Solrac uses the layout
  you choose the next time it starts. The iPad layout keeps every feature of your computer's
  Solrac (see [The iPad layout on a computer](getting-started.md)), and
  Layout stays on this page in either one, so you can switch back. An iPad always shows its own
  layout, and has no Layout choice.
- **Graphics**: **Quality**, a list: **Automatic**, **High**, **Medium** or **Low**. Each
  leaves out the costliest of what the one above draws: **High** draws everything; **Medium**
  keeps the shadows and the glow, with simpler edges, and leaves out the pieces' reflection in
  the board, ambient occlusion and the background blur; **Low** leaves out all of them. A line
  under it says what the choice draws, or what Automatic is drawing: the level the welcome
  measured your computer draws smoothly, or before it has measured, the level for its graphics
  card. With **High** chosen, a
  warning says that High may cause sluggishness and lag on slower hardware. **Show frame rate**
  (off to start) shows how many frames a second Solrac draws, small in the board's upper right
  corner, so you can see what each setting costs. Solrac draws only while something moves or
  changes, so the number changes only then: while the board is still it stays as it was. See [On a slower computer](slow-computers.md). Black and white, the
  lens and its effects are in the Scene page's **Camera**.
- **Board view** (the board's look is the Scene page's: **Main view**, the 2D board, the
  coordinates and the chess clock):
  - **Auto-zoom** (on to start). When a panel opens, the board zooms to the largest view the
    open panels leave, and when it closes the board zooms back out to the whole window. It
    zooms again when the window changes size, or the iPad turns, and when Solrac starts, so the
    board fills the room it has (the angle you left stays). If you zoom yourself, the next
    panel to open or close, or the next change in the window's size, zooms it again; turn
    Auto-zoom off to keep a view you set. On the iPad, opening Settings, which puts the
    inspector and the Rail away, keeps a zoom you set, so you can try a setting on a close
    view. Off, a board you have moved or zoomed stays where you
    left it, and **Z** still zooms to fit.
  - **Chat bar**, **Bottom** (to start) or **Top**, says which edge of the window the Rail is
    along: under the menu bar on a computer. On an iPad the Rail moves to the top while the
    on-screen keyboard is up, whichever you choose, so what you type stays in sight, and goes
    back when the keyboard goes away. The board shrinks to make room and is never covered.
- **Move List**: **Figurines for the pieces** (♞f3 instead of Nf3), and **Layout**, **table**
  (a row a move) or **book** (the moves in flowing text, as a book prints them).
- **Panels**: **Panel opacity** of the smoked glass, 50 to 100 % (98 % to start; 100 % is
  solid), which the iPad's Settings and Actions sheets follow too, **Panel
  colour**, and, on a computer, **Engine Mind colour** for the Engine Mind view's panels
  (Solrac for iPad has no Engine Mind, so no colour for it). Each colour has a
  **Reset**. A colour too bright for the text is dimmed to the same hue.

## Avatar {#avatar}

![Settings, the Avatar page](images/preferences-avatar.png)

Everything about Solrac, the companion, in one place: Appearance, Explanation, Voice and
Captions.

**Appearance**

- **Avatar**: **Male**, **Female** or **Neutral** Solrac, shown at the top of the panel and on
  the title screen. A picture of it sits beside the choices.
- **Animate Solrac**: on to start. Turn it off and the avatar shows only stills, awake or asleep,
  and the panels, the menu bar and the chat strip appear and disappear at once instead of
  sliding, as Engine Mind's view does.
- **Show Solrac in the panel**: on to start. Turn it off and the panel starts with its row of
  buttons (on an iPad, with how strongly Solrac plays), leaving more room below; Solrac's face
  still shows in the chat bar. On a computer it is the same as opening and closing the
  panel's **Solrac** section: click its name.

**Explanation**

How Solrac explains things in the chat and on the board.

- **Detail**: **Short** (the point in a sentence, with one short line shown on the board),
  **Normal** (a few sentences and a line or two, the choice to start) or **Verbose**
  (everything). Your rating ([Profile](#profile)) sets the words: which tactics are explained,
  and evaluations in words or pawns.
- **Pace**: **Standard**, **Relaxed** or **Slow**: how long Solrac pauses between sentences and
  after each move it shows on the board. The voice itself doesn't speak any slower.

**Voice**

- **Man**, **Woman** or **Neutral**: the kind of voice. The list beside them holds the voices
  of that kind. Neutral lists Alloy (en-US), Dora (es), Dora (pt-BR), Nezumi and Alpha (ja).
  Until Solrac's voice has loaded, the page says so and there is nothing to choose. If you
  chose **Not now** to the voice's download, or stopped it, the page says so instead, with
  **Download**, which carries on from where a stopped download ended.
- **Play**: Solrac reads a sample in the voice you chose, and the button becomes **Stop**.
  It sends no message.
- **Read replies aloud**: **Automatic** (the choice to start: everything is read aloud on most
  computers, but only in voice mode on a weak one, see
  [On a slower computer](slow-computers.md)), **Always**, **In voice mode** (when Hands-free is
  on) or **Never**. See [The chat and voice](chat-and-voice.md).

If the voice you saved is no longer there, an orange note says Solrac reads in another one and
asks you to choose again.

**Captions**

- **Show captions**: on to start. What Solrac says appears as closed captions above the Rail, a
  sentence at a time, whether or not it is read aloud.

**Voice and music**

These aren't part of a scene: they stay the same in every scene.

- **Voice volume**: how loud Solrac reads aloud, 0 to 100 % (100 % to start).
- **Lower music and sounds while Solrac speaks**: on to start. They go down while Solrac
  speaks or you hold Talk, quickly, and come back slowly a moment after it stops, so they don't
  rise and fall between sentences.
- **Show the track's name when it starts**: off to start. When on, a short note at the bottom
  left of the board names each track as it begins.

## AI {#ai}

Where the chat gets its answers.

- **Solrac Coach** (to start): the Solrac Chess AI Coach, paid with your Solrac tokens. Nothing to
  set up. **Let the chat use the online coach** is what Solrac asked before your first chat
  message. What you type or say to the chat (as text) goes, with the game, to the coach: through
  PNX Studios' server to OpenRouter and the company whose language model answers. Your voice
  itself is heard here and never sent. Off, the chat asks again before your next message is sent.
- **My own AI provider**: the chat uses your own account with **Anthropic**, **OpenAI**,
  **Google Gemini** or **OpenRouter**, or a model on this computer (**Ollama** or **LM Studio**,
  not on an iPad), or any server that speaks OpenAI's format. Nothing goes through PNX Studios,
  and no Solrac tokens are spent: your provider bills your account.
  - **API key**: paste it and press **Save**. Solrac keeps it in this device's Keychain, never in
    Settings or a file, checks it with the provider, and fills the **Model** list. **Remove key**
    forgets it. **Get a key** opens the provider's page. Where there is no Keychain (Windows and
    Linux for now) only Ollama and LM Studio, which need no key, are offered.
  - **Model**: the list the provider gives; Solrac remembers one for each provider. **Refresh**
    asks again. Results vary with the model: the four providers named have been tested with
    Solrac's coach, a model on your own computer often can't use its tools.
  - **Address**: for a server on your network, or any other OpenAI-compatible one. It must start
    with `http://` or `https://`, with no user, password or `?` in it. An address with no path,
    such as `http://192.168.1.20:1234`, is asked under `/v1`, where these servers answer; type
    the path yourself if yours is elsewhere. On a Mac, the first time Solrac reaches another
    computer, macOS asks whether Solrac may use the local network: allow it, or turn Solrac on
    later under System Settings, Privacy & Security, Local Network.
  - **Let the chat use** (the provider): asked again when you choose another one. It says where
    what you type goes.
  - **On this computer**: Ollama and LM Studio are listed when they answer, and **Check again**
    looks again. Solrac installs and starts nothing.

When your provider refuses, the chat says what to do (check the key, add credit, pick another
model) with the provider's own words beside it, and you can switch back to Solrac Coach here.

## Licence and Purchases {#licence}

![Settings, the Licence page](images/preferences-licence.png)

Shows that this machine is activated, with the end of the key, a note with **Download** when a
newer Solrac exists, and **Deactivate this machine**. The list of machines that use your key shows
only when you try a fourth one. In the Mac App Store version this page is called **Purchases**,
and has **Buy tokens** and **Restore Purchases** instead, and no Download. On an iPad it is
**Purchases** too, and will show your App Store purchase and your chat tokens. See
[Getting started](getting-started.md).

## Add-ons {#add-ons}

What Solrac can download and has downloaded: the room and outside sounds today, and the sets,
boards, tables, floors, clocks and avatars that are in the app. **Download** asks first, one
download runs at a time, and **Remove** frees the room. See [Add-ons](add-ons.md).

## Network {#network}

Pair engines on other computers and choose where games are played. See
[Playing on another computer](network-play.md). Not on an iPad.

## Account {#account}

![Settings, the Account page](images/preferences-account.png)

**Sign In** opens your browser; **Sign Out** and **Check again** are here too. If your account
is suspended or deleted, this page says so. See [Getting started](getting-started.md).

**Delete Account…** deletes your solrac-chess.com account. Solrac first says what that does and
asks again: choose **Delete Account** to go ahead, or **Cancel**. Your account is signed out
everywhere at once and deleted 14 days later, with its tokens and their history. Signing in on
solrac-chess.com before then cancels the deletion. Your games and settings in Solrac stay. For
your security, deleting needs a sign-in in the last 15 minutes: if yours is older, Solrac asks
you to choose **Sign In Again**, then **Delete Account…** once more.
