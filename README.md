# 8-Bus Recall

A single-file, browser-based recall sheet for a Mackie-style 8-bus mixing console. Set every channel's trim, EQ, aux sends, Mix-B, pan, and bus assigns, plus the master section — then save named sessions and recall them later.

No build step, no dependencies, no server. It's one `.html` file.

## Using it

Open `8bus_recall.html` in any modern browser (Chrome, Firefox, LibreWolf, Safari, Edge). That's it.

- **Save** stores the current session under a name you choose.
- **Recall** loads a previously saved session back in.
- **New** clears the board to a blank session.
- **Export All** downloads every saved session as one `.json` file — use this as a backup, or to move sessions to a different browser or computer.
- **Import** loads sessions from a previously exported `.json` file into the current browser.

## How saving works

Sessions are stored in the browser's `localStorage` — locally, on your machine, in whatever browser you're using. That means:

- Sessions saved in one browser (say, Firefox) won't show up in a different browser (say, LibreWolf) or on a different computer, even for the same person.
- Clearing that browser's site data/history will erase saved sessions.
- Nothing is sent anywhere — this is fully offline and private.

Use **Export All** regularly if you want a backup that survives a browser change or a wipe. The exported `.json` file can be re-imported into any browser via **Import**.

## Hosting it (optional)

Since it's a static file with no server dependency, you can serve it with GitHub Pages if you want a shareable link:

1. Push this repo to GitHub.
2. In the repo's **Settings → Pages**, set the source to your default branch, root folder.
3. GitHub will give you a URL like `https://internetuser22.github.io/Mackie-8bus-recall/8bus_recall.html`.

Anyone who opens that link gets their own local sessions (stored in their own browser) — nothing is shared between visitors.
