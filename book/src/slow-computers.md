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

## If Solrac says it is already open {#already-open}

Only one Solrac can use your games and settings at a time, so opening it a second time
brings the first one forward and does nothing else. Sometimes a box says Solrac is already
open instead:

- **"Still starting"**: the first Solrac is still opening, which can take a while on a busy
  computer. Wait a moment; it comes forward by itself.
- **"Hasn't answered yet"**: the first Solrac is busy, or its window is minimised. Look for it
  in the Dock or the taskbar, or try again in a moment. Nothing is quit for you.
- **"Has stopped responding"**: the first Solrac is frozen, or it never finished quitting.
  Solrac asks whether to quit it and start again. Choose **Yes** to quit the frozen copy and
  open a new one: your games are saved as you play. If you
  would rather do it yourself, quit Solrac from Activity Monitor (Mac) or Task Manager
  (Windows), then open it again.

On Linux, without `zenity` installed, no box can be shown: the same words are written to the
terminal Solrac was started from. Install `zenity`, or quit the first Solrac from your system
monitor, and open it again.
