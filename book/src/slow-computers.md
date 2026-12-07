# On a slower computer

Solrac's 3D board is a photograph drawn many times a second, and its voice is a speech model
running on your own computer. A computer with a small graphics chip, an older processor or
little memory may find that too much. Solrac notices some of it for you, and the rest you can
choose.

## What Solrac does by itself

When it starts, Solrac asks the graphics card what it is. A **software renderer** (what a
remote desktop session gives you) or an Intel **HD** or **UHD Graphics** chip counts as a weak
one. Then, unless you have chosen otherwise:

- **Quality is Low.** Low leaves out shadows, the pieces' reflection in the board, ambient
  occlusion, depth of field, glow and anti-aliasing (so edges are rougher), and draws the board
  at two thirds of the window's size.
- **Replies and moves are read aloud only in the Rail's Voice mode.** Making speech takes
  several of the processor's cores for ten seconds or more, which also slows the board.

Every other computer gets High quality and everything read aloud. Every computer starts on the
3D board.

## The 2D board

The biggest saving is the 2D board. It is drawn by the panel's own code, with no 3D scene:
on a small Intel chip it drew about 60 frames a second where the 3D board managed about 12.
Choose **2D board** under **Main view** (Settings → Scene → View), or a scene that has it.
Solrac doesn't switch to it for you: a scene looks the same on every computer.

## Choosing for yourself

![Settings, the Interface page: Quality](images/preferences-interface.png)

- **Main view** (Settings → Scene → View): **3D board**, **2D board**, **Sketch** or
  **Floating board**. It starts at **3D board**. See [the 2D board](playing.md#the-2d-board).
- **Quality** (Settings → Interface → Graphics): **Automatic**, **High** or **Low**.
- **Read replies aloud** (Settings → Avatar → Voice, and the speaker button in the Rail):
  **Automatic**, **Always**, **In voice mode** or **Never**. Choosing **Always** reads
  everything, as on a stronger computer; the speaker button turns reading on or off for now.

Your choice is kept, and beats Automatic from then on, even if you later change computers.
Choosing **Automatic** again hands the decision back.

## If it is still slow

- Close other programs, especially browsers: Solrac shares the processor with them.
- Use a smaller window: the board is drawn at the window's size.
- Turn **Show captions** off (Settings → Avatar) if you don't read them.
- Keep **Cores for Solrac** (Settings → Game) at 1, which is where it starts, so Solrac's
  engine leaves room for the board. If you raised it, lower it again.
- A remote desktop is much slower than the computer's own screen, because it has no graphics
  chip. Run Solrac from the computer's own display.

## When the computer is hot, saving power, or the window is hidden

Solrac draws less when the computer asks it to, and you don't have to do anything:

- **When it is hot.** If macOS (or iPadOS) says the computer is running hot ("Serious"), Solrac
  draws the board with fewer pixels and looks in less often on what is going on elsewhere, such
  as cb2026 thinking. When the computer is very hot ("Critical"), it draws even less. On an
  iPad, in a game cb2026 plays against itself, it also rests longer between moves while the
  iPad is hot (its clock stops meanwhile, so it plays no weaker). It goes back to normal when
  the computer has cooled. Windows and Linux report no heat.
- **In Low Power Mode** (macOS, iPadOS), Solrac draws as when the computer is hot ("Serious"),
  whatever its temperature.
- **When Solrac's window is hidden**, minimised or completely covered by other windows, Solrac
  stops drawing at all. cb2026 goes on thinking, the clocks keep running and the chat keeps
  answering, and a move is made within half a second. The picture is back the moment you show
  the window. If a panel is in a window of its own and still showing, nothing stops. This is
  on the Mac and the iPad (when Solrac is in the background), and on Linux with X11, where only
  a window completely covered counts. Windows and Linux with Wayland don't tell Solrac that a
  window is hidden, so there it keeps drawing.

