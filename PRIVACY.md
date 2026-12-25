# Privacy

MaevePaint collects nothing. It has no accounts, no ads, no analytics and no tracking.

Pictures, settings, downloaded sets and the app's log file stay on your computer. Pictures go in the
folder you save them to. Everything else goes in `%APPDATA%\MaevePaint\data` on Windows and
`~/.local/share/maevepaint` on Linux.

While it runs, the app keeps undo steps, which are parts of the picture, in
`%LOCALAPPDATA%\MaevePaint\cache\spill` on Windows and `~/.cache/maevepaint/spill` on Linux. It
deletes them when it closes, or the next time it starts if it crashed.

The app goes online only from the grown-ups' window. When the **Pictures** or **Stickers** page
first opens, it reads the list of sets from this repo's `library` release on GitHub. The sets the
grown-up installs or updates download from the same place. **Check for updates** on the
**Updates** page asks this repo's releases on GitHub for a newer version, and **Update** downloads
it from there. GitHub sees your IP address, as it does for any download, and its [privacy
statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
covers what it does with it. The app sends nothing about you or your pictures.