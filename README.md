<p align="center"><img src="aquaris/icon-256.png" width="96" alt=""></p>

<h1 align="center">Aquaris</h1>

<p align="center"><b>A whole desktop made of web apps, running on one browser engine.</b><br>
Windows · macOS · Linux · iPad</p>

<p align="center"><img src="docs/minimal-light.png" alt="Aquaris with Notepad and Calculator open"></p>

---

## What is Aquaris?

Apps like Discord, WhatsApp, Zoom and VS Code on your computer are really **websites**, each packed
with its own copy of a whole browser. Five of them means five browsers running at once, eating
memory.

Aquaris is a desktop (windows, a dock, a menu bar, a start menu, settings) where those apps run
as their **website versions, all sharing one engine**. It looks and works like an operating system,
so you open it and live in it, but it uses far less memory than the usual desktop apps.

Aquaris is built into **[Aeris](https://github.com/aarshabhpeeyush/aero-browser)**, a browser
based on Firefox. On a computer, Aeris *is* the engine underneath Aquaris, and the real Aeris
browser opens inside it as one of its apps.

### Not a new-tab page: a desktop on Firefox's engine

Lots of "web desktops" are a **Google Chrome extension** that swaps your new-tab page for a pretty
screen. They live inside one Chrome tab, can't run real apps in windows, and Chrome decides what
they may do.

Aquaris is different. It runs on **Gecko**, Firefox's own engine (the part that draws web pages
and runs them), so it is its own program, not something inside Chrome:

- every app gets a **real window** with its own web engine view, not a picture inside a tab;
- it can do **system things** a tab can't: Wi-Fi, Bluetooth, volume, brightness, your files,
  starting your PC games, screenshots and screen recording;
- **Firefox extensions** like uBlock Origin work across the whole desktop at once;
- it doesn't depend on Google: Gecko is made by Mozilla, a non-profit.

## Download

Get the files from the **[latest release](../../releases/latest)**.

| Your device | Download | How to install |
|---|---|---|
| **Windows** 10/11 (64-bit) | `Aeris-Setup-1.3.0.exe` | Run it. It installs Aeris and puts **Aquaris** in the Start menu. Aquaris can start itself when your PC starts (you can turn that off in Settings). |
| **Mac** with an Apple chip (M1 or newer) | `Aeris-1.3.0-mac-arm64.dmg` | Open it and drag **Aeris** and **Aquaris** into Applications. The apps aren't signed by Apple, so the first time, **right-click → Open** on each one. |
| **Linux** (64-bit) | `Aeris-1.3.0-x86_64.AppImage` | Make it runnable (`chmod +x`), then right-click → **Aquaris**, or run it with `--aquaris`. There's also a `.tar.xz` if you prefer to unpack it. |
| **iPad** (and iPhone) | `Aquaris-iPad-1.3.0.ipa` | Install it with **[AltStore Classic](https://altstore.io)** or SideStore and your free Apple ID (steps below). |

### Installing on an iPad

Apple only lets App Store apps in normally, so the iPad version is installed the way developers test
their own apps:

1. On a Windows PC or Mac, install **AltServer** from [altstore.io](https://altstore.io). It needs
   **iTunes and iCloud from Apple's website** (not the Microsoft Store versions).
2. Plug the iPad in with a cable (one that carries data), unlock it and tap **Trust**.
3. AltServer → **Install AltStore** → pick the iPad → sign in with an Apple ID.
4. On the iPad: **Settings → General → VPN & Device Management** → trust your Apple ID, and turn on
   **Settings → Privacy & Security → Developer Mode**.
5. Back on the computer: **Shift + click AltServer → Sideload .ipa** → choose `Aquaris-iPad-1.3.0.ipa`.

Apps installed with a free Apple ID need refreshing every 7 days. AltStore does that by itself when
the iPad and computer are on the same Wi-Fi.

## What's inside

- **Windows on a desktop**: move, resize, snap to halves and quarters, split screen, minimise into
  the dock, with smooth animations. Your windows come back where you left them.
- **A dock, a Mac-style menu bar and a start menu** (the grid button on the dock): a full-screen
  page of every app, with search.
- **Aqua Player**: videos, music and photos in one app. A playlist, repeat and shuffle, speed,
  subtitles (it finds a matching .srt by itself), snapshots, a music visualiser, photo zoom and a
  slideshow, and videos carry on where you stopped. Files opens media in it.
- **A first-time tour** shows the everyday things and the shortcuts; after each update a small
  *What's new* window says what was added (both are in the Aquaris menu too).
- **Firefox extensions**: Aqua Store → *Extensions* finds and adds extensions like uBlock Origin and
  Dark Reader from addons.mozilla.org, and says in plain words what each may do first. They work
  everywhere in Aquaris: every app, window and Aeris tab.
- **Internet speed test** in the Wi-Fi menu: download, upload and ping, like fast.com.
- **A Bauhaus clock**: three faces (shapes, rings, blocks) in four colour sets, with a stopwatch
  and timer.
- **The Aquaris pointer** is on by default, stays the same inside app windows, and turns into a
  hand over links and buttons. You can use your own picture instead.
- **More web apps** in the Aqua Store that do the job of computer programs, sorted into sections and
  private where possible: CryptPad, Proton Mail, Calendar and Drive, Standard Notes, BentoPDF,
  Jitsi Meet, Penpot, Ente Photos, OpenStreetMap, Bitwarden; plus Teams, Classroom, Meet, Canva,
  StreamYard (instead of OBS), Excalidraw, draw.io, AudioMass, BandLab, Squoosh, Desmos,
  Tinkercad, Python (JupyterLite), Scratch, and Claude, Gemini and ChatGPT.
- **App folders**, like on a phone: drag an app onto another (on the desktop or in the start menu)
  to make a folder. Drag an app out of an open folder to take it out.
- **Spotlight searches everything** (an add-on, on by default): <kbd>Ctrl</kbd>/<kbd>Alt</kbd> +
  <kbd>Space</kbd> finds apps, settings, open windows and tabs, notes and to-dos, captures, files in
  your home folders and the web, and does sums.
- **Widgets**: right-click the desktop → *Add a widget*: clock, weather, calendar, quick note,
  Now Playing and to-do. Drag them by their title.
- **Aeris inside Aquaris** follows what you pick in Aeris's Customize panel (tab layout, shape,
  buttons, colours), has tab groups, and right-click on a link opens it in a new tab, window,
  desktop or tab group. <kbd>Ctrl</kbd>+<kbd>Tab</kbd> shows pictures of your tabs, newest first:
  hold <kbd>Ctrl</kbd>, tap <kbd>Tab</kbd> to move, let go to switch.
- **Spaces**: several desktops, each with its own windows. Switch from the top bar, with
  <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>←</kbd>/<kbd>→</kbd>, or a three-finger swipe on the iPad.
- **Clipboard history**: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> shows what you copied lately;
  pick one to paste it.
- **Mini player**: the little button on a window's title bar shrinks a video to a floating player
  that stays on top.
- **AquaDrop**: send links, text and files (up to 8 MB) between your computer and your iPad over
  Sync: from the AquaDrop app, Spotlight, or right-click → *Send to iPad / Send to computer*. On the
  iPad, files open the share sheet (save to Files or Photos).
- **Continue where you left off**: what you had open on the other device shows as a card (and at
  the top of Spotlight); one click opens it here, in its own app if you have it.
- **Wallpaper menu** in the top bar: built-in wallpapers and your own pictures, one click to
  change with a soft crossfade, and a slideshow. <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>]</kbd> /
  <kbd>[</kbd> next and back, <kbd>\</kbd> random.
- **Focus**: blur everything except the window you're using (shake the pointer or
  <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd>), with your own blur and darkness.
- **Keyboard sounds**: the sound of a real mechanical keyboard as you type (linear, tactile,
  clicky or typewriter).
- **Prompter**: a teleprompter with smooth scrolling, speed, text size and mirror mode.
- **Volume mixer** (the speaker in the top bar): the computer's volume, which speakers play it, a
  volume and mute for each open app, and which microphone listens.
- **Tidy** (in the task manager): cleans the web cache, old temporary files, the Recycle Bin, old
  installers and idle apps, always asking first. **See what fills your drive…** opens Storage: a
  map of every folder and file by size, big files, old files, duplicates (compared by their
  contents) and each app's saved data. Files only ever go to the Recycle Bin.
- **Files toolbox** (right-click in Files): convert pictures, compress to ZIP, rename many files at
  once, Move to / Copy to, a new Markdown file and a file from what you copied.
- **Capture editor**: record the screen (with your voice and camera if you like), then put the
  recording in a window or laptop frame on a background, add your camera in a bubble, zoom in on
  the parts that matter, trim it and export a new video.
- **Island** (an add-on): a pill at the top middle that grows for music, timers, recordings,
  charging and notifications. Point at it for controls; swipe sideways on it to skip tracks.
- **PC Games**: start your computer's games from Aquaris; they're linked to it (minimise, come back
  and close with Aquaris) and their play time is kept.
- **Terminal**: Aquaris commands (`help`, `open`, `windows`, `vol`, `ls`, `find`…) plus your computer's
  own shell (PowerShell on Windows, bash on Linux and Mac).
- **Add-ons** (the Add-ons app): change how Aquaris itself works. Each one has its own **Look**
  settings, so you can style everything it adds.
  - **Aqua Bar**: the top bar as a status bar made of modules (desktops, window title, clock,
    weather, processor, memory, Wi-Fi, sound, battery…). Drag them between left, middle and right;
    pick islands, a floating bar or full width; choose its colour, corners, text size and clock.
  - **Tide Tiler**: a tiling window manager. Windows share the screen without overlapping
    (dwindle, main + stack, columns, grid, one at a time). <kbd>Alt</kbd>+arrows (or H J K L)
    moves between windows, <kbd>Alt</kbd>+<kbd>Shift</kbd>+arrows swaps them,
    <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Space</kbd> floats one, <kbd>Alt</kbd>+<kbd>1</kbd>…<kbd>9</kbd>
    goes to a desktop. A coloured border shows the window you're using.
- **Theme Studio**: design your own look (light or dark, accent colour, glass tint and amount,
  window corners, icon shape, font and wallpaper) and save it as a theme. Your themes sync too.
- **Window switcher**: hold <kbd>Alt</kbd>+<kbd>Shift</kbd> and press <kbd>T</kbd>. The window you
  used just before is already picked; press <kbd>T</kbd> again for the next one (or use the arrow
  keys, or click one), and let go of <kbd>Alt</kbd> to switch. <kbd>Esc</kbd> cancels.
- **Apps included**: Aeris (the browser), Discord, WhatsApp, YouTube, YouTube Music, Zoom, Gmail,
  Google Docs, Photopea, OpenCut, VS Code, and you can add any website as an app, with its own icon
  (there's an icon maker).
- **Aquaris's own apps**, made by Aquaris with nothing from the internet: Files (like Windows File
  Explorer, with Quick access), Notepad, Calculator, Clock, Paint, Weather, and the **Aqua Store**,
  to get more apps and extensions.
- **Now Playing**: whatever is playing music or video (YouTube Music, YouTube, an Aeris tab) shows
  in the top bar with ⏮ ⏯ ⏭, even when its window is minimised. Click it for a bigger card.
- **Notifications**: apps show red unread badges on the dock and desktop (from "(3) Discord" style
  titles); new messages pop up with a little jingle and collect in the **Notification Centre**
  (the bell), which has Do Not Disturb and a sound switch.
- **Sync between your computer and iPad**: your look, wallpaper, notes, apps, desktop layout and
  Aeris's Customize settings stay the same on both. It works over your home Wi-Fi with a pairing code
  (Settings → Sync), so nothing goes to the internet.
- **Accounts, with Sign in with Google**: a desktop for each person, each with its own apps, look
  and website sign-ins. *Settings → Accounts → Add account with Google* opens Google's own sign-in
  page (your password only ever goes to Google); Aquaris then shows your name and photo, and that
  account is signed in to Gmail, YouTube and Docs. The lock screen picks the account, with an
  optional PIN.
- **Arcade**: three games made for Aquaris: *Bubble Pop* (touching bubbles of a colour pop
  together), *Drop Swap* (line up three or more drops) and *Memory Tides* (find the pairs).
- **Snap layouts**: rest the pointer on a window's maximise button (or right-click it) to pick a
  layout (halves, thirds, a big one and two small, quarters) and a spot; Aquaris then offers your
  other windows for the other spots.
- **Capture**: screenshots of everything, one window or an area you drag
  (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>), and screen recordings. On a computer they're
  saved in *Pictures → Aquaris Captures* (screenshots are copied too); on an iPad, in Photos.
- **Links open in the right app**: a link to a site you have as an app opens in that app (a Zoom
  link from your school's app opens Zoom); other links open in Aeris.
- **Real app icons**: web apps wear their website's own icon, the one in its browser tab.
- **Control Centre**: real Wi-Fi, Bluetooth, volume, brightness and night light on Windows, Linux
  and Mac (wherever the system allows it).
- **Task manager**: memory and processor use for every app, biggest first, plus **RAM and CPU
  limiters** that put hidden apps to sleep (like Opera GX).
- **Napping**: apps you hide fall asleep after a few minutes, so they use no memory, and wake when
  you open them. Music apps keep playing.
- **Video wallpapers and a separate lock screen**: use a video as your wallpaper, and give the lock
  screen its own picture or video.
- **Make it yours**: themes, light/dark, glass amount, corner roundness, dock size, Mac or Windows
  window buttons, your own wallpaper and pointer, desktop text, and a start-up animation and sound.

## Looks

Aquaris has its own **Minimal** style, built from what today's systems do (Windows 11's tinted
windows, macOS's glass for the floating parts, GNOME's grouped settings, Material's bold headings),
and **Frutiger Aqua**. Picking an **Aeris theme** dresses the whole desktop to match:

| | |
|---|---|
| <img src="docs/minimal-dark.png" alt=""><br>**Minimal**, dark | <img src="docs/aero.png" alt=""><br>**Frutiger Aero**: most Aeris themes, in their colours |
| <img src="docs/woodland.png" alt=""><br>**Woodland Hut**: wood, parchment and a forest | <img src="docs/metro.png" alt=""><br>**Frutiger Metro**: flat tiles and a Start screen |
| <img src="docs/gamer.png" alt=""><br>**Neon Gamer**: RGB edges and a neon grid | <img src="docs/xp.png" alt=""><br>**Luna XP**: an early-2000s blue-and-green desktop |
| <img src="docs/w95.png" alt=""><br>**Retro 2000**: grey bevels and a teal desktop | <img src="docs/app-page.png" alt=""><br>The app page (start menu) |

## On an iPad

The iPad version is the same Aquaris, as an app. Websites like Discord refuse to be put inside
another web page, but an app can show them itself, so in the Aquaris iPad app they open **inside
Aquaris windows** with Aquaris's own title bars and dock.

- **Aeris on the iPad**: Aeris's New Tab page, toolbar, address bar and tabs, with its themes and
  Customize panel (tab layouts, tab shapes, Aeris Mods). It runs on Apple's engine, since Apple
  doesn't allow Firefox's on iPads.
- **Touch**: tap to open, hold for the menu, **two-finger tap** for the right-click menu,
  **three-finger tap** for Spotlight, and **swipe sideways with two fingers** for the window
  switcher (right for the next window, left to go back; lift your fingers to switch). With a
  keyboard, <kbd>Option</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> works too.
- **Bluetooth mouse, trackpad and keyboard**: connect them and Aquaris works like on a computer:
  double-click to open, right-click menus, hover, computer-sized controls, and its keyboard
  shortcuts work even while a website has the keyboard (<kbd>Alt</kbd>+<kbd>Space</kbd> for
  Spotlight, since iPadOS keeps <kbd>Cmd</kbd>+<kbd>Space</kbd> for its own search). Unplug them and
  it's touch-friendly again.
- **Game controllers** (PlayStation or Xbox): the controller becomes a mouse.

| Button | Does |
|---|---|
| Left stick / D-pad | Move the cursor |
| **R1** | Click (hold to drag) |
| **L1** | Right-click |
| **X** (Cross on PlayStation) | Spotlight |
| Triangle / Y | App page |
| Circle / B | Back |
| Square (PS) / A (Xbox) | Control Centre |
| R2 / L2 | Next / previous window |
| Right stick | Scroll |
| Options / Menu | Aquaris menu |
| Share / View | Show the desktop |
| Left stick click | Slow, precise cursor |
| Right stick click (R3) | Window switcher: press again to move along; it switches after a moment (or click a tile with R1) |

## Good to know

- **Spotify doesn't play** in Aquaris: it only works in browsers with Google's paid copy-protection
  licence. Aquaris uses **YouTube Music** instead.
- The downloads **aren't signed** by Microsoft or Apple (that costs money every year), so Windows
  SmartScreen and macOS may warn you the first time. They're built in the open by GitHub Actions in
  the [aero-browser](https://github.com/aarshabhpeeyush/aero-browser) repo.
- **Typing with a controller** on the iPad still needs a finger tap on the text box: iPadOS only
  shows the keyboard for a real touch.
- Aquaris keeps its own sign-ins, separate from your normal Aeris.

## How it's put together

```
aquaris/          the desktop itself: one HTML page, its styles (Minimal, Aqua and the theme
                  skins) and aquaris.js (windows, dock, apps, settings, system controls);
                  live.js (Now Playing, notifications, sync), extras.js (Arcade, snap
                  layouts, Capture), accounts.js, wallpapers.js, desk.js (widgets, Spaces,
                  Spotlight, clipboard, mini player), share.js (AquaDrop, Continue), studio.js,
                  addons.js (Aqua Bar, Tide Tiler, Spotlight), media.js (Aqua Player), tour.js (tour, What's new),
                  extensions.js (Firefox extensions),
                  picker.js, terminal.js, browser.js, games.js, tools.js
  system.ps1      the small Windows helper for Wi-Fi, Bluetooth, volume and brightness
                  (Linux and Mac use their own built-in tools)
aquaris-ipad/     the iPad app (Swift): shows Aquaris, and lays real web views over its windows
tools/            builds the web/iPad copy of Aquaris and turns Aeris themes into iPad styles
docs/             the screenshots above
```

On a computer, Aquaris runs as a privileged page inside Aeris (its own window, taskbar entry and
profile), so it can open real browser views in its windows and reach the system. On the iPad it's
the same page inside a small app.

**Building it**: Aquaris is built as part of Aeris. The build scripts and GitHub Actions workflows
for every platform live in **[aero-browser](https://github.com/aarshabhpeeyush/aero-browser)**
(`.github/workflows`: Windows, Linux, Mac and iPad).

## Thanks

Built on **[Firefox](https://www.mozilla.org/firefox/)** by Mozilla and its contributors.
Aeris comes with **[uBlock Origin](https://github.com/gorhill/uBlock)**.
The look of the retro themes is a fond nod to early-2000s desktops. Aquaris isn't made by or connected to Microsoft or Apple.
