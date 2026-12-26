# Board Wall

A full-screen collage of Pinterest pins that drifts slowly upward, made to run on an iPad like a screensaver.

## What's in this folder

- `index.html`: the whole app (collage, pin viewer, clock, night dimming, status bar, Boards screen).
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: let it open full screen from the iPad Home Screen with its own icon.

## How it gets pins

The iPad reads each board from Pinterest's public widget feed (the same feed Pinterest's embeddable board widget uses). Boards must be public. A board section link (`pinterest.com/you/board/section`) loads just that section, through the section feed Pinterest's own widget uses. Secret boards don't work. If no board can be read, the page shows the last pins it read successfully, and otherwise sample images, and the status bar says so.

## Put it online (GitHub Pages, free)

1. On github.com, create a new public repository, for example `board-wall`.
2. Upload these files to it (Add file > Upload files), then commit.
3. In the repository: Settings > Pages > Build and deployment > Source: Deploy from a branch. Branch: `main`, folder `/ (root)`. Save.
4. After a minute or two the page is at `https://YOUR-GITHUB-NAME.github.io/board-wall/`.

## Set it up on the iPad

1. Open that address in Safari.
2. Tap Share > Add to Home Screen. Keep "Open as Web App" on, then tap Add.
3. Open Board Wall from the Home Screen. Tap anywhere, then Boards, to save boards and pick which ones show. The Home Screen app keeps its own saved boards, separate from Safari.
4. Keep the screen on: Settings > Display & Brightness > Auto-Lock > Never. Leave the iPad plugged in.
5. Optional, to stop the app being swiped away: Settings > Accessibility > Guided Access > on, set a passcode, and set Display Auto-Lock to Never. Open Board Wall, triple-click the top button, tap Start. Triple-click again and enter the passcode to end.

## Saved boards

Tap the wall > Boards. Every board you save stays in the list.
- **Save a board:** paste its link (and an optional name), tap Save board.
- **Switch to one board:** tap Show next to it.
- **Mix boards:** tick several, then tap Save and show.
- **Remove:** tap Remove, then Save and show to keep the change.
- **Sections:** paste a section link the same way as a board link.

You can also open the address with `?boards=` and comma-separated links, for example `?boards=pinterest.com/dankong2004/2027,pinterest.com/dankong2004/another-board`.

Boards are re-read every 6 hours while the app is open. Nothing appears on screen unless you tap, or a board can't be read.

## Tapping

- **Tap a pin:** it opens big, with its title and description when the pin has them. Open in Pinterest takes you to the pin; Boards opens the settings; Close (or a tap outside the card) goes back to the wall.
- **Tap a gap between pins:** shows the status bar with Pause and Boards.

## Display settings (bottom of the Boards screen)

- **Night dimming:** Off, Dim the wall, or Turn the wall dark, between the From and Until times (default 10 PM to 7 AM, off until you pick a mode). The change fades in slowly. While it's on, a tap brings the wall back for 2 minutes. When the wall is dark the drift rests. On most iPads a black screen still has its backlight on, so Dark lowers the light but the screen stays lit.
- **Show the clock and date:** a large clock in the lower left. Off by default.
- **Protect the screen:** on by default. Every 3 minutes the whole collage (and the clock) slides a few pixels to a new spot over about 90 seconds, so the gaps between columns and the clock never sit in one place for hours.
