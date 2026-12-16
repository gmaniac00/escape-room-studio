# Escape Room Builder

Build picture-based digital escape rooms in your browser and drop them straight into **Google Sites**. There's no account, no server and nothing to install. Upload a picture of a room, draw clickable hotspots, add locks, and export one block of code that you paste into a Sites embed box.

Made by a teacher for grades 5–8 classrooms, but it works for any age.

## Features

**Scenes and hotspots**
- Upload a picture for each scene (room). Large photos are resized and compressed automatically, so exported games stay small (often under 300 KB).
- Drag on the picture to draw a hotspot. Drag a hotspot to move it, and drag its corner to resize it.
- Each hotspot can do one of three things:
  - **Show a clue:** text, a close-up picture, and/or an embedded YouTube video
  - **Pick up an item:** it goes into the player's backpack
  - **Go to another scene:** a door between rooms
- **Fractions:** click **Fraction** above a text box (clues, item descriptions, hints, lock messages, start and win messages) to insert a fraction or mixed number. You can also type one like `{3/4}` or `2{1/2}`. Players see it stacked, with the top number over the bottom number.
- Hotspot positions are stored as percentages, so they stay on target on Chromebooks, laptops and large displays.

**Locks**
- Four lock types: **number code**, **word**, **arrow directions** and **color sequence**.
- Each lock can have an optional hint (shown only when players ask) and a message that appears when it opens.
- Mark one lock as **the way out**. Opening it wins the game.
- Word answers ignore capital letters and spaces.

**Puzzle order**
- Any hotspot or lock can stay hidden until another lock is opened, so the puzzles play out in the order you choose.

**Player experience**
- Start screen, optional timer, a sidebar with locks and the backpack, and a win screen with the finish time.
- Optional hotspot outlines for younger players.
- Works with mouse, touch and keyboard, and stacks into one column on narrow screens.

**Answers kept out of sight**
- Lock answers are stored only as SHA-256 hashes in the exported game, so students can't find them with Inspect or View Source.
- Clue text can still be read in the page source, since the game has to show it.

## Getting started

1. Download `Escape_Room_Builder.html` (or clone this repo).
2. Open it in Chrome, Edge or Firefox. Double-clicking the file works.
3. Click **How it works** in the top bar for a quick walkthrough.

You can also host it with GitHub Pages (Settings → Pages) and open the builder from a link.

## Building a room

1. **Add a scene.** Upload a picture. Add more scenes for more rooms. The first scene in the list is where players start.
2. **Draw hotspots** over anything students should click, then fill in the details in the **Hotspot** tab.
3. **Add locks** in the **Locks** tab. Tick "This lock is the way out" on the final lock.
4. **Set the order** (optional) with the *Visible* / *Shows up* menus.
5. **Customize the game** in the **Game** tab: title, start message, win message, timer and outlines.
6. Click **Preview** to play it yourself.

### Testing deep into a game

You don't have to replay the whole game to test a later puzzle. At the top of the Preview window:

- **Start in:** pick the scene to start in.
- **Locks already open:** tick the locks that should already be solved. Ticking a lock also ticks the locks it waits on, and unticking one also unticks the locks that come after it, so the preview always matches a point students could really reach.
- **From the beginning:** go back to a normal start.

Your choices are remembered until you close the builder, so you can edit a clue, open Preview again, and land in the same spot. Test mode only affects your preview. The exported game always starts from the beginning.

### Keyboard shortcuts (builder)

| Key | Action |
| --- | --- |
| Arrow keys | Nudge the selected hotspot (hold Shift for bigger steps) |
| Delete / Backspace | Delete the selected hotspot |
| Esc | Deselect the hotspot or close a dialog |

## Publishing to Google Sites

1. Click **Export for Google Sites**. The builder checks for problems first, such as a lock with no answer or no exit lock.
2. Click **Copy code**.
3. In Google Sites, choose **Insert → Embed → Embed code**, paste, then **Next → Insert**.
4. Drag the embed box's corner so it fills the page width and is tall enough to show the whole picture. A wide 16:9 shape works best.
5. Click **Publish**.

If you change the game later, export again and replace the embed code.

You can also click **Download .html file** to get a standalone game file that can be hosted anywhere.

## Saving your work

- **Save project** downloads a `.escaperoom.json` file. Use **Open** to load it later and keep editing.
- The builder also autosaves in your browser, but rooms with lots of pictures can be too big for that. Save a project file for anything you want to keep.
- The exported game doesn't save player progress. Refreshing the page starts the game over, which keeps it working reliably inside Google Sites.

## Tips for school networks

- **YouTube:** clue videos play as privacy-enhanced embeds (`youtube-nocookie.com`). These often work on networks where youtube.com itself is blocked.
- **Fonts and icons** load from Google Fonts and jsDelivr. If those are blocked, the game still works and falls back to system fonts.
- Everything else, including all pictures, is built into the exported code. Nothing is hosted elsewhere.

## How it works (for developers)

- One self-contained HTML file: plain HTML, CSS and JavaScript, with no build step and no dependencies to install.
- The builder generates the player by serializing its own `playerMain` function, the game data (JSON) and the player stylesheet into a new HTML document.
- Images are compressed with `<canvas>` to WebP (or JPEG as a fallback) at a maximum of 1600 px wide for scenes and 1000 px for clue pictures, then embedded as data URLs.
- Lock answers are normalized (uppercased, spaces handled), salted with a per-game salt and the lock ID, and hashed with a bundled pure-JavaScript SHA-256. This works without the Web Crypto API, which isn't always available in sandboxed iframes.
- Game state lives in memory only, because `localStorage` is unreliable inside the Google Sites embed iframe.

## Project files

| File | What it is |
| --- | --- |
| `Escape_Room_Builder.html` | The builder (and the player it exports) |
| `README.md` | This file |
