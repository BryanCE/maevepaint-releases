# Changelog

## Unreleased

**Sand** is faster, and **Splat** mixes with your paint. Pictures started in 0.1.7 or newer open as
before. The exception is a picture from 0.1.6 or older with a shape colored in by the old
**Fill shape** tool, which 0.1.7 took out. It opens the way it was before that shape was filled, or
doesn't open at all. Shapes colored in with **Fill** are fine.

- **Sand** got a lot of work:
  - You can pour more while other sand is still falling, even with a different **Grain size** or
    other settings. Before, sand with a different **Grain size** had to wait.
  - Big piles move faster.
  - **Friction** holds grains in place. It no longer slows down the ones that slide.
  - The finest sand is finer, and **Grain size** goes up to much bigger grains.
  - On open paper, sand is as fine however far you're zoomed in or out.
- **Splat** mixes with the paint it lands on. It no longer scoops up the paint under your finger
  unless you ask it to.
- Outside simple mode, **Splat** has two new options. **Mixing** sets how much it mixes with the
  paint it lands on, and **Pick up from canvas** makes it scoop up paint when you press.
- When marbles roll while sand is falling, **Undo** takes back only the newest marble.
- **Fit** zooms out only as far as the other zoom buttons do. A drawing too big for that shows its
  middle.

## 0.1.16

Four new tools to play with, in simple mode too. Pictures saved in 0.1.15 open as before.

- **Splat** throws a blob of paint. Press to scoop up the paint under your finger, drag back like a
  slingshot and let go. Pull further to throw it harder, or tap to plop it. Pick a few colors first
  and they all go in.
- **Sand** pours for as long as you hold, then falls and piles up on the lines you drew. Draw a bowl
  to fill, or a ramp for it to slide down. It piles up and slips the way real sand does. You can
  pour more, or draw with most brushes, while it's still falling.
- **Marbles** roll across the picture when you flick them. They pick up the paint they roll through
  and leave a trail. Flick a few and watch them all go.
- **Slime** creeps out from where you drop it until you tap to stop it. Drop a few blobs and they
  find each other and join up.
- Outside simple mode, the new tools have options too:
  - **Splat** has sliders for **Power**, **Spread**, **Drops**, **Drop size** and **Drips**.
  - **Sand** has sliders for **Flow**, **Grain size**, **Speed** and **Friction**.
  - **Slime** creeps like **Veins**, **Lace** or **Worms**, and **Size** sets how thick it is.
- Each new tool has its own sounds.

## 0.1.15

- The Windows installer comes with a choice of stickers and coloring pages, sorted into groups
  such as Space and flight, Ocean, and Animals and nature. They all start checked. Uncheck what
  you don't want, or click a group's name to pick single packs. The installer downloads the ones
  you leave checked, about 584 MB for all of them.
- Linux gets the same choice. The first time MaevePaint opens with no stickers or coloring pages
  downloaded, a **Set up MaevePaint** window asks which ones you want, and whether to put an icon
  on the desktop.
- If there are no stickers yet, the **Stickers** tool has a **Get stickers** button that downloads
  them right there.
- Opening a topic in the new picture window shows its coloring pages right away. Before, it could
  stay empty until you clicked or moved the mouse.
- **Update** asks whether to save the picture first when it has changes that aren't saved. Before,
  they were lost.
- On Windows, updates from this version on run the installer for you. They don't download any
  stickers or coloring pages again.
- Uninstalling on Windows asks whether to delete the stickers and coloring pages MaevePaint
  downloaded too. Your own pictures and settings stay either way.
- Linux has an **Uninstall MaevePaint** window that asks the same. Right-click MaevePaint in the
  menu to find it.

## 0.1.14

- Windows has an installer, `maevepaint-setup.exe`. It's a much smaller download, and it puts
  MaevePaint in the Start menu.

## 0.1.13

This version is about speed and memory again. Pictures saved in 0.1.12 open as before.

- **Clear** can be undone for 30 seconds. After that the old picture is gone for good, and the
  memory it took is free again.
- The **Stickers** tool shows its topics right in the options, with no window over the picture.
  Tap a topic to see its stickers, and **Categories** to go back to the topics.
- **Move** always treats a sticker as its own thing. With **Touching** picked, a sticker no
  longer brings along what it touches, and a drawing no longer brings along its stickers. Only
  **Everything** moves them together.
- Swiping with two hands no longer freezes the computer, mixes up strokes or loses the moment a
  finger lifts.
- With three or more fingers down, the page stops moving and drawing goes on.
- A picture with lots of strokes and magic on it takes far less memory.
- **Kaleidoscope**, wet paint, and moving stickers and strokes follow the pointer more smoothly.
  Moving something over a **Kaleidoscope** keeps up better too.
- **Fill**, **Move**, **Recolor** and **Inside the lines** no longer pause the app when you press
  right after a stroke. The press waits for the stroke to finish, and **Undo** takes back a press
  that's still waiting.
- The app keeps undo steps on disk while it runs, so it can let go of them when the computer
  runs low on memory. It deletes them when it closes.
- If the app's window gets stuck for 30 seconds, the app closes itself, so it can't hold up the
  computer. Anything not saved is lost.
- On open paper, **Life** with **Fractal sprouts** on stops spreading sooner at the highest
  **Room** settings, so it can't fill up the memory.
- The arrow that shows there's more to scroll to sits still now.

## 0.1.12

This version is all about speed. Pictures saved in 0.1.11 open as before.

- **Swirl**, **Mirror**, **Flip**, **Mosaic**, **Kaleidoscope** and **Fractal** follow the
  pointer more smoothly while you drag.
- Zoomed far out, **Fill** and undoing a line drawn with **Segments** or **Curve** no longer
  freeze the app for seconds. Placing stickers, **Recolor**, wet paint and moving **Everything**
  pause far less there too.
- On pictures with lots of strokes, pressing down with the eraser no longer pauses the app, and
  neither does starting to move something.
- **Fill**, stickers and lines bent with **Curve** keep up better while you drag.
- The app uses much less memory while you draw a picture with lots of strokes.
- Undoing right after a stroke doesn't wait for the stroke to finish. Going back many steps in a
  row can take a moment to show.
- Rectangles, triangles and polygons have a new, softer sound while you draw them.
- **Move** picks up magic such as **Kaleidoscope** by the paint it left as it was, too.
- Erasing on a picture whose oldest strokes were flattened to save memory cleans up properly,
  including under magic.

## 0.1.11

- A new **Life** brush in **Airbrushing**: paint that comes alive. Draw to sprinkle cells, and
  they keep growing and changing by themselves after you let go. Click again to stop them where
  they are.
- **Life** has sliders for **Speed**, **Cell size** and **Room**, which sets how far the cells
  can spread. **Rule** picks how the cells behave: **Classic**, **Copycat**, **Maze**,
  **Day and night**, **Sparks** or **Coral**. **Paints** picks **Living cells**, so the picture
  moves, or **Trails**, so every spot a cell has lived in stays painted.
- The **Line** tool has a new **Draw** choice:
  - **Stretch** works as before: press, drag and let go.
  - **Two clicks:** click where the line starts, then where it ends.
  - **Segments:** every click adds a corner. Click the last corner again to finish, or the
    first one to close the shape.
  - **Curve:** click to add a point, or press and drag to bend the line through it. Drag a point
    or a handle to change the curve. **Points** picks **Smooth** or **Corner** for each point.
- While drawing a line click by click, **Undo** takes back the last point, **Escape** drops the
  whole line, and **Enter** finishes it. Arrows work in every way of drawing.
- The picture catches up faster while you paint.

## 0.1.10

- Pictures saved by 0.1.9 won't open in this version. To keep one, open it in 0.1.9 first and
  save it as a **PNG picture**.
- **Move** has a new **Animate** button. Pick something, drag it around, and it plays that move
  over and over. Drag it again for a new move, or tap it to make it stop. Several things can
  play at once, and moves are saved with the picture.
- **Animate** has a **Smoothing** slider. At 0 it keeps every wiggle of the hand, and higher
  evens the move out.
- **Fractal fold** in the **Magic** tab is now called **Fractal**.
- **Mirror**, **Flip**, **Swirl**, **Mosaic**, **Kaleidoscope** and **Fractal** keep up better
  while you drag, working only on the part of the picture in the window.
- The eraser keeps up better, and letting go of it no longer pauses the app.
- **Move** with **Everything** picked keeps up better on big pictures.
- **Fill** and the filling of small gaps in lines are faster.
- The picture draws faster while painting, zooming and panning.

## 0.1.9

- **Pictures no longer save on their own.** Use **File > Save** to keep a picture. Closing the
  app or installing an update with a picture you haven't saved loses it, and the app doesn't
  ask first.
- The app starts with a new picture instead of reopening the last one, and closing a picture no
  longer writes a PNG next to it. **File** lists the last three pictures, so one click opens
  them again.
- Four new tools in the **Magic** tab. **Mirror** shows one side of the picture reflected in the
  other, **Flip** turns the whole picture over the way you drag, **Swirl** twists it, and
  **Mosaic** turns it into little squares of color.
- **Kaleidoscope** and **Fractal fold** reach everything drawn on open paper, not just what's in
  the window.
- Every brush keeps up better zoomed far out, drawing at the size you can see and sharpening
  right after you let go.
- Brushes keep up on slower computers, laying as much paint as each frame has time for.
- Big filled shapes take far less memory, and pictures with them open faster.
- **Clear** is instant, even on a big picture.
- On Linux, the mouse draws under window managers that hold the Alt or Super key.
- Zooming in or out shows a rough picture at once and sharpens it from the middle of the
  window out, and letting go of a stroke zoomed out no longer makes the picture flicker.
- **Move** picks up thin lines without aiming at the exact pixel: a press near one takes it.
- **Move** works on whole-picture magic such as **Mirror**: dragging, turning or sizing it moves
  the paint it makes, and what it covers stays covered.

## 0.1.8

- MaevePaint now needs a computer from about 2013 or later: an Intel processor from 2013 on or
  an AMD one from 2015 on. In return, painting and magic run faster.
- Pictures saved by 0.1.7 or earlier won't open in this version. The app starts a new picture
  in their place, and the old files stay where they were. To keep one, open it in 0.1.7 first
  and save it as a **PNG picture**.
- A new **Lasso** tool in the **Draw** tab, after **Fill**. Draw a loop around a space and it
  fills in with your paint. Let go anywhere: it closes back to where you started. It has its
  own **Fill** settings, like the filled shapes.
- Brushes follow a pen more closely. Pressing harder and tilting the pen can change a brush's
  size, softness, shape, how much paint it lays, and its color.
- A tilted pen leans the brush onto its side for a wider mark. Paint brushes, crayon, colored
  pencil, oil pastel, chalk and sidewalk chalk now have the **Tilt** slider that pencils had,
  and a tilted pen leans them further.
- Brushes look more like the real thing. The pen starts each line from a point and wavers a
  little in width, markers and pencils lay a slightly uneven tone, paint and crayon colors
  wander a little along a stroke, and lettering pens roll a little in the hand. Chalk, sidewalk
  chalk and oil pastel cover the paper in one pass.
- Soft brushes fade out more smoothly at their edges, with no stripes, and light, see-through
  paint keeps its color instead of turning dull.
- Undo, redo and the eraser are much faster, even on a picture with lots of strokes.
- **Kaleidoscope** and **Fractal fold** keep up while you drag. On a slower computer, or zoomed
  far out, they show a rough picture while you drag and sharpen it as soon as you hold still.
- Zoomed far out on a slower computer, pressing or letting go with **Kaleidoscope** or
  **Fractal fold**, or drawing fast with a marker, no longer freezes the app for seconds. A
  stroke that falls behind catches up over a moment instead.
- Big pictures draw faster. Pictures open at once, even big ones, using a small part of the
  memory they used to, and the first stroke after opening doesn't wait.
- Letting go of a stroke, and undoing right after one, no longer pause the app on big pictures.
- Markers, paint brushes and the other brushes lay paint faster while you draw.
- Moving, copying, turning and sizing with the **Move** tool keep up on big pictures. The app
  works on the part you can see while you drag, and finishes the rest when it's needed.
- Placing a sticker keeps up while you drag, pinch or twist it.
- The **Stickers** list opens and scrolls faster, even with lots of stickers.
- Pencils, bristly brushes, runny paint, filled shapes and outlines keep up better on long
  strokes.
- The app does less work while nothing is happening, so it's lighter on older laptops and
  their batteries.
- When the computer runs low on memory, the app keeps less in memory, and it flattens the
  oldest strokes into the page so they can't be moved or recolored on their own anymore. The
  newest strokes stay as they were.
- When the computer is almost out of memory, the canvas frosts over and stops taking paint,
  panning and zooming until memory frees up. Everything drawn is already saved.

## 0.1.7

- A new **Magic** tab with Blur, Smudge, Push, Kaleidoscope and Fractal fold. Kaleidoscope folds
  the whole picture into mirrored wedges, and dragging slides the picture under the mirrors.
  **Fractal fold** swirls the picture into a fractal around where you press. Drag away to make
  it bigger, and drag around to turn it.
- Brushes have a **Magic** tab beside **Brush** and **Feel**. Each magic has its own card with an
  on and off switch, and its settings show while it's on:
  - **Kaleidoscope** repeats each stroke around the middle of the page, or the middle of the
    view on open paper, with **Sides** and **Mirror**.
  - **Fractal sprouts** grows little Julia, Mandelbrot or Burning Ship fractals out from each
    stroke, in bands of the stroke's color. Pick the **Shape**, **Size**, **Spacing**,
    **Colors** and **Color by**, which bands by **Equation** or **Distance**. **More** has the
    rest, including the Julia shape, a Mandelbrot map to tap and **Walk**.
- Mandelbrot, Julia and Burning Ship fractal paint, in the **More colors** window, with
  **Colors**, **Size** and **Turn**. Brushes, fills, Recolor and filled shapes can all paint
  with it.
- **View > Picture on top** moves a coloring page's picture over or under the drawing, so paint
  can cover a picture that opened as line art. Undo moves it back.
- **Reset to defaults** in a brush's **Brush** tab also turns off its magic.
- **Triangle**, **Star** and **Polygon** join the **Shapes** tab, and each can be filled like the
  rectangle and ellipse. Pick a star's **Points** and a polygon's **Sides**.
- The Fill shape tool is gone. **Fill** colors in a shape instead.
- The Move tool picks what it takes hold of: one thing, everything touching it, or everything.
  It can move, copy, or turn and size. Turn and size puts a frame around what's picked, with
  corners to drag for size, a knob to drag for turning, and Flip buttons for sideways and upside
  down.
- Stickers come in topics, like coloring pages. The **Stickers** tool has a button at the top
  named for the topic showing, such as **Birds**. Tap it to pick another topic. Each sticker's
  tile takes its shape, so tall and wide stickers show whole.
- Many Tux Paint stickers say their name and make their sound when you pick one, like a bird's
  song. The sound fades away as soon as you do something else. If you installed the
  **Tux Paint stamps** before this version, click **Update** beside them on the **Stickers** page
  to get the sounds.
- A set you installed shows **Update** on the **Pictures** or **Stickers** page when there's a
  newer version of it to download.
- The **Mirror** and **Upside down** switches are gone from the Stickers tool. To flip a sticker,
  use the **Move** tool's **Sideways** and **Upside down** buttons.
- Making a sticker big or turning it no longer freezes the app, and turning or sizing with
  **Move** is smoother.
- Stickers and pictures have clean edges, without a dark outline.
- Quieter sounds for buttons, sidebars, switches, **Home**, **Fit**, zooming, undo and redo.
- The pen comes first on the tool rail.
- The pencil starts at 8B, so it shows up on paper. Soft pencils draw a solid line even when
  small.
- Smudging inside the lines stays inside the lines.

## 0.1.6

- The grown-ups' window has separate **Pictures** and **Stickers** pages. Each lists every set
  once, with its switch to hide it, **Remove** for a downloaded set and **Install** for one you
  don't have yet. A row shows how many pictures or stickers a set has, its size and its license.

## 0.1.5

- Update the app from the grown-ups' window. **Updates** checks GitHub for a newer version,
  then downloads it, checks the download, installs it and restarts. Your picture is saved
  first.
- The app keeps a log file, `maevepaint.log`, in its data folder. It records what went wrong
  and any time the app froze.
- Saving never holds up drawing.

## 0.1.4

- A quick fix to 0.1.3.

## 0.1.3

- New brushes: Gel pen, Inky pen, Colored pencil, Oil pastel, Sidewalk chalk, Splatter and
  Glitter spray. Any brush can sparkle.
- Crayon, chalk, oil pastel and sidewalk chalk lay one smooth mark instead of showing each dab.
- White ink in a see-through brush shows up on dark colors.
- Turn a sticker by dragging around where you pressed. With a second finger, pinch to size it
  and twist to turn it.
- Rainbow paint shows a rainbow ring around the color and a rainbow bar under the colors.
  Picking a plain color turns it off.
- Bigger text in the kids' window.
- Simple mode:
  - One size slider for every tool.
  - Paint and pens never run dry.
  - No zooming, and a second finger doesn't stop the stroke.
  - The stickers tool is included.
  - Big tiles in narrow sidebars.
- The grown-ups' window has a dark mode switch on the **Child** page.
- Spray paint and the airbrush start stronger.

## 0.1.2

- Touch works properly on Linux. The first finger draws, two fingers pan and zoom, and a finger
  drag scrolls lists.
- A lost finger or mouse release no longer leaves drawing stuck.
- Saving runs in the background, so dragging a slider saves once at the end instead of at every
  step.

## 0.1.1

- Download picture and sticker sets from inside the app, in the grown-ups' window under
  **Content > Get more**. Install and remove them any time.
- The picture chooser sorts pictures by topic. Tap Dinosaurs and you get every dinosaur picture
  from every set.
- The grown-ups' window lists picture and sticker sets by topic or by source, with a switch to
  hide each one.
- A sound you picked yourself shows its file name instead of "Your sound".
- Touch always draws from the screen's touch messages. The setting for it is gone.
- The "more below" arrow no longer shows up on tools that have no options.
- **Help > Credits & licenses** lists every open-source part built into the app.
- First Linux release, as a `.deb` for Linux Mint, Ubuntu and Debian.

## 0.1.0

First release.
