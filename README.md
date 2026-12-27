# MaevePaint

A paint program for kids. It has pencils, inks, paint that blends, spray, chalk, living paint
whose cells grow by themselves, fills, a lasso that fills in the loop you draw, lines and
curves, shapes and stickers. Kids can throw splats of paint, pour sand that piles up on their
lines, roll marbles through the paint and drop slime that creeps. There's magic too: blur, smudge,
push, a kaleidoscope, a fractal, a mirror, flip, swirl and mosaic. Anything drawn can be moved,
turned or set to play a move over and over. Everything makes a sound, and
undo never runs out, except that **Clear** can only be undone for 30 seconds. Kids draw on
blank paper or color in pages from the picture library.

Grown-ups get a separate window with settings the child never sees: simple mode's big tiles or
every tool, which picture and sticker sets show up, what each thing sounds like, downloading
more sets and updating the app.

## Download

- **The app:** [latest release](https://github.com/BryanCE/maevepaint-releases/releases/latest)
- **Coloring pages and stickers:** [picture and sticker library](https://github.com/BryanCE/maevepaint-releases/releases/tag/library).
  The Windows installer and the app download these for you, so you only need this link to see
  what's there.

### Linux Mint, Ubuntu and Debian

Download `maevepaint_<version>-1_amd64.deb` and double-click it, or run
`sudo apt install ./maevepaint_<version>-1_amd64.deb`. MaevePaint then shows up in the menu under
Graphics.

The first time it opens, the **Set up MaevePaint** window asks which stickers and coloring pages
you want. They all start checked, about 584 MB in all. Uncheck what you don't want, or click a
group's name to pick single packs. It can put an icon on the desktop too. Click **Install** to
download them, and MaevePaint opens when they're in. With no internet, click **Start MaevePaint**
and get them later from inside the app.

To remove MaevePaint, right-click it in the menu and pick **Uninstall MaevePaint**. It asks whether
to delete the stickers and coloring pages it downloaded too, then for your password. Your pictures
and settings stay. `sudo apt remove maevepaint` works as well, and leaves the stickers and coloring
pages.

It runs on Linux Mint 22 and newer, Ubuntu 24.04 and newer, and Debian 13. It needs an X11
desktop. Linux Mint's Cinnamon is X11 out of the box.

On either system it needs an Intel processor from 2013 or later, or an AMD one from 2015 or
later.

### Windows

Download `maevepaint-setup.exe` and run it. It installs MaevePaint for you alone, so it doesn't ask
for an admin's password, and puts it in the Start menu. It needs 64-bit Windows 10 or 11.

The installer asks which stickers and coloring pages you want and downloads them as it installs.
They all start checked, about 584 MB in all. Uncheck what you don't want, or click a group's name to
pick single packs. If one can't download, MaevePaint still installs, and you can get it later from
inside the app.

The installer isn't code-signed, so when you run it Windows SmartScreen says "Windows protected
your PC". Click **More info**, then **Run anyway**.

To remove MaevePaint, uninstall it from Windows' Settings like any other app. It asks whether to
delete the stickers and coloring pages it downloaded too. Your pictures and settings stay.

`maevepaint.exe` is there so version 0.1.14 and older can update themselves. To install
MaevePaint, use `maevepaint-setup.exe`.

## Coloring pages and stickers

You pick coloring pages and stickers in the installer on Windows, and the first time the app opens
on Linux. With no stickers yet, the **Stickers** tool has a **Get
stickers** button that downloads them.

To add more at any time, open the grown-ups' window with the gear button at the top right or
**File > Settings**. Go to the **Pictures** or **Stickers** page and click **Install** on the sets
you want. They come from this repo's [picture and sticker
library](https://github.com/BryanCE/maevepaint-releases/releases/tag/library) release.

The sets come from NASA, NOAA, the National Park Service, the USDA Forest Service, Wikimedia
Commons, FreeSVG, OpenMoji, Tux Paint and a few others. Kids pick pictures by topic, like
Dinosaurs, Space, Ocean or Animals. Stickers come in topics too. You can turn any set off to hide
it, and remove any set you downloaded. When a newer version of a set you downloaded comes out, its
row shows **Update**.

## Updates

**Check for updates** on the grown-ups' window's **Updates** page looks for a newer version.
**Update** downloads it, installs it and restarts the app. If the picture has changes that aren't
saved, it asks whether to save them first. On Windows it runs the new version's installer for you,
which downloads no stickers or coloring pages. On Linux it asks for your password to install the
new package, and only a copy installed from the `.deb` can update itself.

## Where things are saved

Pictures are saved only when you use **File > Save**, in the folder you pick. The Save window
starts in the `MaevePaint` folder inside your Pictures folder. A picture you haven't saved is
lost when the app closes.

Settings and downloaded sets go in `%APPDATA%\MaevePaint\data` on Windows and
`~/.local/share/maevepaint` on Linux. The log file, `maevepaint.log`, is in the same folder.

While it runs, the app keeps undo steps on disk, up to 2 GB, in
`%LOCALAPPDATA%\MaevePaint\cache\spill` on Windows and `~/.cache/maevepaint/spill` on Linux. It
deletes them when it closes, or the next time it starts if it crashed.

None of it leaves your computer. [PRIVACY.md](PRIVACY.md) has the details.

## Licenses

MaevePaint is free to use and share. The terms are in [LICENSE](LICENSE).

The app shows each set's license next to the set before you install it, and the license file
travels inside the set. **Help > Credits & licenses** lists everything built into the app, with
the full license texts.

## Changes

[CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

## Bugs and ideas

Found a bug, or want a new brush or sticker set? Open an
[issue](https://github.com/BryanCE/maevepaint-releases/issues/new/choose) and pick **Something's
wrong** or **Idea**. You need a free GitHub account.

Check the [open issues](https://github.com/BryanCE/maevepaint-releases/issues) first. If someone
already reported it, react to theirs with 👍 or add a comment instead of opening a new one.

For a bug, say which version you're running and how to make it happen again. The version is
under **Help > About MaevePaint**. A screenshot helps a lot, and so does `maevepaint.log` from
the folder under [Where things are saved](#where-things-are-saved).
