# Timebox Countdown

**A countdown timer for exams, talks, meetings and focus sessions. Open it, say what it is for and when it ends, pick a theme, and it starts.** One HTML file. No install, no libraries, no accounts, nothing uploaded.

[![Live demo](https://img.shields.io/badge/live%20demo-open%20the%20timer-22d3ee?style=for-the-badge)](https://mursalfk.github.io/timebox-countdown/)
[![License: MIT](https://img.shields.io/badge/license-MIT-818cf8?style=for-the-badge)](LICENSE)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-34d399?style=for-the-badge)

<p align="center">
  <img src="docs/screenshots/theme-neon.jpg" alt="Timebox Countdown in the Neon theme, counting down a chemistry exam with a QR code beside it" width="860">
</p>

## What is it?

Timebox Countdown is a full-screen timer made to be put on a projector, a classroom screen or a second monitor. It shows the time left in big digits, turns amber and then red as the end gets close, and can show a QR code or a picture beside the clock (for example "scan to submit your answers").

The first thing you see is a short setup form, so you never edit code to use it:

1. **What is this timer for?** A test, an exam, a talk, a break, a workout, or anything you type.
2. **When does it end?** A clock time ("09:45") or a duration ("45 minutes from now").
3. **Which timezone?** The end time is fixed to that timezone, so every device shows the same countdown.
4. **Which theme?** Five looks. The page behind the form previews your choice.
5. **An image? (optional)** A QR code made from a link, or a picture.

Press **Start timer** and the countdown begins with your details.

<p align="center">
  <img src="docs/screenshots/setup.jpg" alt="The setup screen: purpose, end time, timezone, theme and image" width="520">
</p>

## Try it

- **Online:** <https://mursalfk.github.io/timebox-countdown/>
- **Offline:** download [`index.html`](index.html) and double-click it. Everything is inside that one file.
- **Your own copy:** fork this repo, then turn on GitHub Pages (see [Host it yourself](#host-it-yourself)).

## Features

- **Setup screen first.** No code, no config files. Skip it any time with a link (see [Share a timer](#share-a-timer-or-skip-the-setup-screen)).
- **Timezone-proof.** The end time is pinned to the timezone you choose, including daylight saving. A laptop set to the wrong timezone still counts down correctly.
- **Five themes.** Aurora, Neon, Terminal, Paper and Contrast. Press `T` to switch live.
- **Image slot in every theme.** A QR code generated in your browser from any link, a picture from a link, or a picture dropped onto the page.
- **Clear urgency.** The status text and colours change at 10 minutes left (amber) and 5 minutes left (red). Both limits are yours to change.
- **Readable from the back of a room.** Huge digits, the time left written in words, and a 60-segment ruler that empties as time passes.
- **Refresh-safe.** A "45 minutes" timer is saved in the address as an exact end time, so reloading the page does not restart it.
- **Private.** No network requests, no cookies, no storage, no analytics. Your settings live only in the address bar.
- **Works everywhere.** Landscape, portrait and phones. Fullscreen with `F` or a double-click.

## Themes

| | |
|---|---|
| <img src="docs/screenshots/theme-aurora.jpg" alt="Aurora theme" width="420"><br>**Aurora**: calm glowing colour (default) | <img src="docs/screenshots/theme-neon.jpg" alt="Neon theme" width="420"><br>**Neon**: synthwave sun and grid |
| <img src="docs/screenshots/theme-terminal.jpg" alt="Terminal theme" width="420"><br>**Terminal**: falling hex digits, monospace | <img src="docs/screenshots/theme-paper.jpg" alt="Paper theme" width="420"><br>**Paper**: clean and light, good in bright rooms |
| <img src="docs/screenshots/theme-contrast.jpg" alt="Contrast theme, no image" width="420"><br>**Contrast**: plain black and white, maximum legibility | <img src="docs/screenshots/phone.jpg" alt="Phone layout" width="150"><br>**Phones and portrait screens** stack the timer above the image |

As time runs out every theme changes colour and speeds up:

<p align="center">
  <img src="docs/screenshots/state-last-5-minutes.jpg" alt="Last five minutes: red" width="420">
  <img src="docs/screenshots/state-time-up.jpg" alt="Time's up: grey" width="420">
</p>

## Images and QR codes

Every theme has an image slot beside the timer. It stays hidden until you give it something:

| You want | Do this |
|---|---|
| A QR code for a link | Setup screen, step 5, **QR code from a link**. Or add `?qr=https://your.link` to the address. It is generated in your browser, so nothing is sent anywhere. |
| A picture from the web | Setup screen, **A picture**, then paste the image link. |
| A picture from your computer | **A picture**, then **Choose a file**. Or drag the image onto the running timer. It lasts until you close the tab and is not part of shared links. |
| A picture in a single-file copy | Convert the picture to a `data:` address (any "image to base64" tool) and put it in `image`. |

The box behind the image is white so QR codes stay scannable. For a logo with a transparent background, set `imageBg` to `transparent`. Add a caption ("Scan to submit") in the form or with `caption`.

## Share a timer, or skip the setup screen

Once the timer starts, the address bar holds all your settings. Copy it (or press **Copy link**) and anyone who opens it gets the same countdown with no setup screen. Bookmark it for a timer you use every week.

You can also write the address yourself:

```
https://mursalfk.github.io/timebox-countdown/?title=Chemistry%20exam&end=09:45&timezone=Asia/Karachi&theme=neon&qr=https://example.com&caption=Scan%20to%20submit
```

| Parameter | Meaning | Example |
|---|---|---|
| `title` | What the timer is for. Used in the labels. | `Chemistry exam` |
| `end` | `HH:MM` or `HH:MM:SS` (24-hour, in `timezone`), or `45m` for 45 minutes from opening. Without it, the setup screen shows. | `09:45` |
| `start` | Optional start time. The rings and ruler then measure the whole session instead of the last 60 minutes. | `09:00` |
| `timezone` | Any [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). Empty means the device's own timezone. | `Europe/Rome` |
| `tzLabel` | Text shown after the clock. Empty means automatic. | `PKT` |
| `hour12` | `false` for a 24-hour clock display. | `false` |
| `theme` | `aurora`, `neon`, `terminal`, `paper` or `contrast`. | `terminal` |
| `qr` | A link to show as a QR code. | `https://example.com` |
| `image` | An image link, or a file next to the page (`logo.png`). Wins over `qr`. | `logo.png` |
| `imageBg` | Box colour behind the image. | `transparent` |
| `caption` | Text under the image. | `Scan to submit` |
| `warnAt` | Minutes left when the timer turns amber. | `15` |
| `dangerAt` | Minutes left when it turns red. | `5` |

**A timer per room.** Make one bookmark per room, each with its own `title` and `end`, and open each on its own screen.

## Timezones

The page does not trust the device's timezone setting. It works out the end time as an exact moment in the timezone you chose (daylight saving included) and counts down to that moment. If you set "09:45 in Asia/Karachi", a laptop in Rome, a phone in New York and a projector set to UTC all show the same time left.

The top right shows the current time in that timezone. Compare it with a clock you trust. The countdown follows the device's clock, so if the device's date or time is wrong, the countdown is wrong too.

## Keyboard and mouse

| Key | Action |
|---|---|
| `F` or double-click | Fullscreen on and off |
| `T` | Next theme |
| Drop an image on the page | Show it in the image slot |
| Move the mouse | Shows the **Edit**, **Copy link** and **Fullscreen** buttons. They hide again after 3 seconds. |

## Host it yourself

1. Fork this repository (or create one and upload `index.html`).
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and press **Save**.
4. After a minute your timer is at `https://<your-username>.github.io/<repo-name>/`.

No build step, no Actions workflow, no dependencies.

## Change the defaults

Open `index.html` in any text editor. Near the top of the `<script>` there is a `CONFIG` block with every setting in one place, each with a comment. Set `end` there to skip the setup screen for everyone who opens your copy.

**Change the wording or language.** Every label is in `CONFIG.text`. For example:

```js
text: {
  running: '{title} in corso',
  warn: '{title} in corso · Ultimi {warnAt} minuti',
  danger: '{title} in corso · Ultimi {dangerAt} minuti',
  done: 'Tempo scaduto',
  label: 'Tempo rimanente', doneLabel: '{title} terminato',
  units: ['Ore', 'Minuti', 'Secondi'],
  /* ...the other keys as in the file */
}
```

The sentence under the digits ("43 minutes 56 seconds remaining") builds its unit words in English.

**Add a theme.**

1. In the CSS, copy a `body[data-theme=...]` block, rename it and change the colours, font, glow and radius.
2. In `THEMES`, add a line with a name, three colours and a `scene` (`aurora`, `rings`, `rain`, `neon`, or `null` for a plain background).
3. It now appears on the setup screen.

**Add a timezone abbreviation.** The browser only knows some zones as "GMT+5". Add your own to `ZONE_NAMES`, for example `'Asia/Karachi': 'PKT'`.

## How it works

- **One file.** HTML, CSS and JavaScript in `index.html`. No frameworks, fonts or images are loaded.
- **Time.** Every 250 ms the display is calculated from the device clock and the end moment. It is never "counted", so a throttled background tab, a sleeping laptop or a slow screen cannot make it drift.
- **Animation.** A single `<canvas>` behind the page draws the theme's scene. It slows down when time is plentiful and speeds up as the end gets close. It respects the "reduce motion" system setting.
- **QR codes.** A small built-in encoder (byte mode, versions 1 to 40, error correction level M) draws an SVG. During development its output was decoded with an independent QR reader for every version at every error-correction level.
- **Storage.** None. Settings travel in the address bar only.

## Browser support

Current Chrome, Edge, Safari 16.4+ and Firefox 128+. Older browsers still count down correctly but may lose the smooth colour fades or glow.

## FAQ

**It says "Time's up" the moment it opens.** The end time has already passed in the chosen timezone, or the device's clock is wrong. Check the "Now" time in the top right.

**Does it work without internet?** Yes, once the file is open. The only thing that needs a network is an image you load from a web link.

**My uploaded picture disappeared after a refresh.** Files you choose from your computer exist only while the tab is open and cannot be put in a link. Use an image link, or a `data:` address in `image`.

**Can two people look at the same timer?** Yes. Send them the link from **Copy link**. Both see the same time left, wherever they are.

**Does it keep data about me or the people watching?** No. There is no server, analytics or storage.

## Project layout

```
index.html           the whole app
README.md            this file
LICENSE              MIT
.nojekyll            tells GitHub Pages to serve the files as they are
docs/
  social-preview.jpg 1280x640 image to use as the repository's social preview
  screenshots/       images used in this README
```

## Contributing

Ideas, bug reports and pull requests are welcome. Please keep it a single dependency-free HTML file. If you add a theme, include a screenshot.

## Author

Created with ❤️ by [mursalfk](https://mursalfk.vercel.app) (Mursal Furqan Kumbhar) · [LinkedIn](https://linkedin.com/in/mursalfurqan)

The same byline shows on both screens of the app. To remove or change it, search `class="by"` in `index.html`.

## License

[MIT](LICENSE). Use it, change it, share it.
