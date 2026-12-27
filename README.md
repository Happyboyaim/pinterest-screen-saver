# Pinterest Screen Saver

*An independent project. Not made by, endorsed by or affiliated with Pinterest.*

Turn any public Pinterest board into a slow, full-screen collage. It's made for an iPad on a stand or a spare screen, and works like a screensaver: pins drift upward, nothing else is on screen until you tap, and it can dim itself at night.

![Pinterest Screen Saver running full screen on an iPad, showing a collage of pins](docs/ipad.jpg)

**Try it:** open <https://happyboyaim.github.io/pinterest-screen-saver/>, paste the link to a public Pinterest board, and tap **Save and show**. To see it with sample images and no board, open <https://happyboyaim.github.io/pinterest-screen-saver/?demo>.

## What it does

- **Drifting collage** of the pins on the boards you pick, in columns that fit the screen.
- **Tap a pin** to see it big, with its title and description, and a button to open it on Pinterest.
- **Saved boards:** keep a list of boards and board sections, and switch between them or mix several.
- **Night dimming:** dims the wall, or turns it dark, between the hours you set. A tap brings it back for 2 minutes.
- **Screen protection:** the whole collage slides a few pixels every few minutes so nothing sits in one place for hours.
- **No account, no server:** your boards and settings are saved in the browser on that device only.

| Tap a pin | First visit and display settings |
| --- | --- |
| ![A pin opened big with its title and buttons](docs/pin.png) | ![The Boards screen asking for a first board, with display settings](docs/settings.png) |

*The top picture is a real iPad. These two use the built-in sample images.*

## Set it up on an iPad

1. Open <https://happyboyaim.github.io/pinterest-screen-saver/> (or your own copy, see below) in Safari.
2. Tap **Share > Add to Home Screen**. Keep **Open as Web App** on, then tap **Add**.
3. Open **Screen Saver** from the Home Screen (you can rename the icon when you add it). Paste a board link and tap **Save and show**. The Home Screen app keeps its own saved boards, separate from Safari.
4. Keep the screen on: **Settings > Display & Brightness > Auto-Lock > Never**. Leave the iPad plugged in.
5. Optional, to stop the app being swiped away: **Settings > Accessibility > Guided Access**, turn it on, set a passcode, and set **Display Auto-Lock** to **Never**. Open the app, triple-click the top (or Home) button and tap **Start**. Triple-click again and enter the passcode to end.

iPadOS doesn't allow third-party screensavers, so this runs as a Home Screen web app. The iPad's own time and battery bar can't be hidden from a web page.

On a computer, open the page in any modern browser and use the **Full screen** button (click a gap between pins to show it).

## Using it

- **Tap a pin:** opens it big. **Open in Pinterest** goes to the pin, **Boards** opens the settings, **Close** (or a tap outside the card) goes back.
- **Tap a gap between pins:** shows the status bar with **Pause** and **Boards**.
- **Save a board:** on the Boards screen, paste its link (and an optional name), then tap **Save board**.
- **Board sections:** paste a section link, like `pinterest.com/you/board/section`, the same way.
- **Switch to one board:** tap **Show** next to it.
- **Mix boards:** tick several, then tap **Save and show**.
- **Remove:** tap **Remove**, then **Save and show**.
- **Display settings** (bottom of the Boards screen): drift speed, night dimming (Off, Dim the wall, or Turn the wall dark, with From and Until times), and Protect the screen. When the wall is dark the drift rests. On most iPads a black screen still has its backlight on.

You can also put boards in the address with `?boards=` and comma-separated links, for example `?boards=pinterest.com/someone/travel,pinterest.com/someone/recipes`. Add `&speed=slow`, `medium` or `fast` to set the drift speed.

## How it gets pins

Each board is read straight from Pinterest's public widget feed, the same feed Pinterest's own embeddable board widget uses. That means:

- Boards must be **public**. Secret boards can't be read.
- Boards are re-read when the app opens and every 6 hours while it's open. Tap **Boards > Save and show** to reload now.
- If a board can't be read, the status bar says which one. The wall then shows the last pins it read on that device, or sample images.
- Short `pin.it` links don't work. Open the board in Pinterest and copy the full `pinterest.com` link.

Pinterest Screen Saver isn't made by, endorsed by or affiliated with Pinterest. Pinterest is a trademark of Pinterest, Inc.

## Host your own copy

Everything is one page with no build step.

1. Fork this repository (or create a new public repository and upload these files).
2. In the repository: **Settings > Pages > Build and deployment > Source: Deploy from a branch**. Branch `main`, folder `/ (root)`. Save.
3. After a minute or two the page is at `https://YOUR-GITHUB-NAME.github.io/pinterest-screen-saver/`.

Any static host works the same way, and so does a local web server (for example `python3 -m http.server` in this folder).

### Files

- `index.html`: the whole app (collage, pin viewer, night dimming, status bar, Boards screen).
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: let it open full screen from a Home Screen with its own icon.
- `docs/`: the screenshots in this README.

## License

MIT. See [LICENSE](LICENSE).
