# On a slower computer

Solrac's 3D board is a photograph drawn many times a second, and its voice is a speech model
running on your own computer. A computer with a small graphics chip, an older processor or
little memory may find that too much. Solrac notices some of it for you, and the rest you can
choose.

## What Solrac does by itself

The first time Solrac starts, and after each update, its welcome measures your computer:
how fast its processor is, and how fast it draws the 3D board at High quality, and if that is
too slow, at Medium and Low. It then finds the most your computer draws smoothly: High,
Medium or Low quality, or the 2D board. **Automatic** quality (Settings → Interface →
Graphics) draws that level, and on the slowest computers the 2D board is set for you, unless
you have chosen your own since it last did (see [The welcome](getting-started.md#welcome)). **Help →
Getting Started** shows it again, and its **Measure Again** times your computer again.

Before it has measured, Automatic goes by the graphics card instead. A **software renderer** (what a
remote desktop session gives you) or an Intel **HD** or **UHD Graphics** chip counts as a weak
one. Then, unless you have chosen otherwise:

- **Quality is Low.** Low leaves out shadows, the pieces' reflection in the board, ambient
  occlusion, depth of field, glow and anti-aliasing (so edges are rougher), and draws the board
  at two thirds of the window's size.
- **Replies and moves are read aloud only in the Rail's Voice mode.** Making speech takes
  several of the processor's cores for ten seconds or more, which also slows the board.

Until it is measured, every other computer gets High quality; every computer reads
everything aloud unless its graphics card is a weak one. Every computer starts on the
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
- **Quality** (Settings → Interface → Graphics): **Automatic**, **High**, **Medium** or
  **Low**. Each level leaves out the costliest of what the one above draws (the table below).
  Try **Medium** first: it keeps the shadows, which most of the 3D look rests on.
- **Read replies aloud** (Settings → Avatar → Voice, and the speaker button in the Rail):
  **Automatic**, **Always**, **In voice mode** or **Never**. Choosing **Always** reads
  everything, as on a stronger computer; the speaker button turns reading on or off for now.

Your choice is kept, and beats Automatic from then on, even if you later change computers.
Choosing **Automatic** again hands the decision back: for Quality, to the welcome's last
measurement. If you choose **High** yourself, a warning under it says High may cause
sluggishness and lag on slower hardware.

| What is drawn | High | Medium | Low |
|---|---|---|---|
| The pieces' reflection in the board, ambient occlusion, depth of field | yes | no | no |
| Smooth edges | the smoothest | simpler | no |
| Shadows and glow | yes | yes | no |
| The board, of the window's size | all of it | 85 % | two thirds |

## If it is still slow

- Close other programs, especially browsers: Solrac shares the processor with them.
- Use a smaller window: the board is drawn at the window's size.
- Turn **Show captions** off (Settings → Avatar) if you don't read them.
- Keep **Cores for Solrac** (Settings → Game) at 1, which is where it starts, so Solrac's
  engine leaves room for the board. If you raised it, lower it again.
- A remote desktop is much slower than the computer's own screen, because it has no graphics
  chip. Run Solrac from the computer's own display.
