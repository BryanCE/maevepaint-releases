# Privacy

MaevePaint collects nothing. It has no accounts, no ads, no analytics and no tracking.

Pictures, settings, downloaded sets and the app's log file stay on your computer. Pictures go in the
folder you save them to. Everything else goes in `%APPDATA%\MaevePaint\data` on Windows and
`~/.local/share/maevepaint` on Linux.

While it runs, the app keeps undo steps, which are parts of the picture, in
`%LOCALAPPDATA%\MaevePaint\cache\spill` on Windows and `~/.cache/maevepaint/spill` on Linux. It
deletes them when it closes, or the next time it starts if it crashed.

MaevePaint goes online only for these, and only to this repo's releases on GitHub:

- **The Windows installer** downloads the stickers and coloring pages left checked in it from the
  `library` release. With none checked, it doesn't go online.
- **Set up MaevePaint**, the window Linux shows the first time the app opens, reads the list of sets
  from the same place and downloads the ones left checked.
- **Get stickers**, a button the **Stickers** tool shows when there are no stickers yet, downloads
  a set of stickers from the same place.
- **The Pictures and Stickers pages** of the grown-ups' window read the list of sets from there
  when one of them first opens, and download the sets the grown-up installs or updates.
- **Check for updates** on the grown-ups' window's **Updates** page asks for a newer version, and
  **Update** downloads it.

GitHub sees your IP address, as it does for any download, and its [privacy
statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
covers what it does with it. The app sends nothing about you or your pictures.