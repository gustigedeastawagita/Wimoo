<div align="center">

# Videoboard!

**Big reactions, one tiny click.**

A Windows app that turns your video clips into a soundboard-style overlay for OBS.
Trigger clips with a click, a hotkey, or your phone.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-6C4FE0)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![License](https://img.shields.io/badge/license-MIT-37B678)

**English** | [Bahasa Indonesia](README.id.md)

<!-- TODO: put a screenshot (or GIF) of the video board at docs/screenshots/video-board.png -->
![Video board](docs/screenshots/video-board.png)

</div>

---

## Features

**A soundboard for video**
- 8 video slots shown as cards with a thumbnail, duration, name, and slot number.
- Play a clip by clicking its card, pressing its global hotkey, or tapping it on your phone.
- Several clips can play at once and stack on top of each other. "Exclusive" mode hides all other clips when one starts.
- A live **PLAYING** badge and a green outline show which clips are on screen, and a small play/stop button on each card controls it.

**Per-video settings**
- Volume, mute, and loop.
- Transitions: fade, slide (left, right, up, down), and zoom, with separate appear and disappear durations.
- **Chroma key** for green screen videos (key color, tolerance, edge softness), rendered on the GPU.
- Size, position (X and Y), and opacity, so a clip can sit in a corner instead of covering the whole screen.
- Visual filters: None, Punchy, Mono, and Retro.
- A global hotkey per video.

**Phone remote**
- Scan a QR code (or open a link) on your phone and tap any of your videos from there. No app download needed.
- Protected by a random key in the link. Reset it any time with **New link**.

**Everyday comfort**
- A switch to turn all hotkeys off, so you can type normally.
- One "Stop all" hotkey (default `Ctrl+Alt+0`).
- Status in the header shows when OBS has loaded the overlay.
- Settings are saved automatically.
- The window keeps a 16:9 shape and scales its whole interface when you resize it.

## Screenshots

<!-- TODO: add these images to docs/screenshots/ -->

| Video board | Add or edit a video |
|---|---|
| ![Video board](docs/screenshots/video-board.png) | ![Editor](docs/screenshots/editor.png) |

| OBS settings | Phone remote |
|---|---|
| ![OBS settings](docs/screenshots/obs-settings.png) | ![Phone remote](docs/screenshots/phone-remote.png) |

## Quick start

1. Download the latest zip from the [Releases page](../../releases/latest) and extract it anywhere.
2. Run `Videoboard.exe`. No installation or .NET runtime is needed.
   Windows may show a blue **"Windows protected your PC"** screen because the app is not code-signed. Click **More info**, then **Run anyway**.
3. Add the overlay to OBS:
   1. In OBS, click **+** under **Sources** and choose **Browser**.
   2. Set the URL to `http://127.0.0.1:5000/overlay.html` (you can copy it from the **OBS settings** tab in the app).
   3. Set width to `1920` and height to `1080`.
   4. Tick **Control audio via OBS** so the videos' sound shows up in the Audio Mixer.
   5. Keep this source at the top of your scene.
4. In Videoboard, click an empty slot, choose a video, and press **Save video**.
5. Click the card (or press its hotkey). The video appears in OBS, and the header turns green once OBS has loaded the overlay.

> **Tip:** OBS sometimes keeps an old version of the page. If something looks stale, click **Refresh cache of current page** in the Browser Source properties, or create a new Browser Source with the same URL.

## Using Videoboard

### Adding and editing a video

Click an empty slot to add a video, or open the **...** menu on a card and choose **Edit**.

| Setting | What it does |
|---|---|
| Display name | The title shown on the card. |
| Visual filter | None, Punchy, Mono, or Retro, applied to the overlay output. |
| Volume and Mute | Playback volume. Changes apply instantly, even while the clip is playing. |
| Loop until stopped | Repeats the clip until you stop it. |
| **Advanced settings** | |
| Exclusive | Hides every other clip when this one starts. |
| Shortcut | Click the box, then press a key combination. `Esc` clears it. |
| Transitions | Appear and disappear effect plus duration in milliseconds. |
| Chroma key | Removes a background color. Pick the color as hex (default `#00FF00`), then adjust tolerance and edge softness. Turning chroma key on or off applies the next time the clip plays. |
| Layout | Size (%), Position X and Y (%), and Opacity. Size `100` with X `50` and Y `50` means full screen, centered. **Reset position** restores it. |

### Hotkeys

| Action | Default |
|---|---|
| Play video in slot 1 to 8 | `Ctrl+Alt+1` to `Ctrl+Alt+8` |
| Stop all videos | `Ctrl+Alt+0` |

Hotkeys are global, so they work while OBS or a game is focused. A hotkey that is already used by another program is rejected with a message.

**Typing is blocked by single-key hotkeys.** If you assign a plain key (like `C`), that key stops working in every other program while hotkeys are on. Either prefer `Ctrl` or `Alt` combinations, or use the **Enable shortcuts** switch in the **OBS settings** tab to turn all hotkeys off when you need to type.

### Phone remote

1. Open the **Phone remote** tab and click **Connect a phone**.
2. Allow Windows Firewall access for **private networks** when asked (first time only).
3. Scan the QR code with your phone camera, or copy the link.
4. Tap a video on your phone to play it. The tap on a playing video's square button stops it, and **Stop all** is at the top.

Requirements and notes:
- The phone and the PC must be on the same Wi-Fi (or the PC can be connected to the phone's hotspot).
- Turning the remote on or off briefly restarts the local server, so videos currently on screen disappear. Do it before going live.
- **Keep the Phone remote tab off your stream.** Anyone who scans the code or sees the link can control your videos. Use **New link** if it leaks.

### Tips

- **Formats:** MP4 (H.264) and WebM work best. MOV is not reliable in the OBS Browser Source.
- **Faster start for big MP4 files:** export with "Web optimized" in HandBrake, or run
  `ffmpeg -i input.mp4 -c copy -movflags +faststart output.mp4`
  so the browser does not have to read the end of the file first.
- **Green screen:** raise *Tolerance* until the background disappears, then raise *Edge softness* a little to smooth the edges. Too much tolerance makes the subject look hollow.
- **Many chroma key clips at once** use the GPU. If OBS stutters, turn chroma key off on the clips that do not need it.

## How it works

```
Videoboard (WPF app, C#)  ───── WebSocket ─────►  overlay.html  (OBS Browser Source)
     │          ▲                                   plays the videos, chroma key (WebGL),
     │          └──── "playing / stopped" ◄─────── transitions, filters, layout
     │
     └── local web server (ASP.NET Core / Kestrel, port 5000)
              ▲
              └── remote.html on your phone  (protected by a random key)
```

- The app is a **WPF** desktop application on **.NET 10**. It hosts a small local web server.
- OBS shows `overlay.html` as a Browser Source. The app sends commands (play, stop, settings) over a WebSocket, and the page reports back which clips are playing.
- Videos are streamed from your disk over HTTP with range support. Chroma key runs as a WebGL shader in the overlay page.
- Hotkeys use the Windows `RegisterHotKey` API.
- Thumbnails come from the Windows shell, and QR codes from [QRCoder](https://github.com/codebude/QRCoder).
- Only the phone remote page and its API are reachable from other devices on your network. The overlay, video files, and WebSocket stay local to your PC.

### Project structure

```
Videoboard/
├─ App.xaml, Theme.xaml          App entry and the shared look (colors, cards, buttons, menus)
├─ MainWindow.xaml(.cs)          Main window: header, video board, OBS settings, phone remote
├─ SlotEditorWindow.xaml(.cs)    Add / edit video dialog
├─ VideoSlot.cs                  Data and behavior of one slot
├─ SettingsStore.cs              Saving and loading slot settings
├─ AppSettings.cs                App-wide settings (hotkeys switch, remote, key)
├─ OverlayServer.cs              Local web server, WebSocket, and phone remote API
├─ HotkeyManager.cs              Global hotkeys
├─ ShellThumbnail.cs             Thumbnails from the Windows shell
├─ MediaProbe.cs                 Video duration
├─ QrHelper.cs                   QR code image
├─ Assets/                       Logo and app icon
└─ wwwroot/
   ├─ overlay.html               The overlay shown in OBS
   └─ remote.html                The page opened on the phone
```

## Build from source

Requirements:
- Windows 10 or 11 (64-bit)
- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Visual Studio with the **.NET desktop development** workload (or any editor and the `dotnet` CLI)

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
dotnet build
```

Or open the solution in Visual Studio and press **F5**.

To create a release folder that runs on a PC without .NET installed:

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishReadyToRun=true -o ./publish
```

> Do not enable trimming. It can break WPF data bindings.
> The `wwwroot` folder must stay next to the `.exe`.

## Data and privacy

- Everything runs on your PC. There is no account, no telemetry, and no internet connection needed.
- Settings are stored in `%AppData%\Videoboard` (`settings.json` for the slots and `app.json` for app-wide settings). Delete those files to start fresh.
- The phone remote is **off by default**. When it is on, the server accepts connections from your local network, but only the remote page and its API, and only with the correct key.

## Troubleshooting

| Problem | What to try |
|---|---|
| Nothing shows in OBS | Check the URL, click **Refresh cache of current page**, or create a new Browser Source. The header should say **OBS connected**. |
| The header stays on "Waiting for OBS" | OBS has not loaded `overlay.html`. Make sure Videoboard is running before the source loads, and that the URL uses port `5000`. |
| "Could not start the overlay server" | Port `5000` is used by another program. Close it (or another copy of Videoboard) and start again. |
| A hotkey does not work | Another program may already use that combination, or the **Enable shortcuts** switch is off. |
| I cannot type a certain letter | A single-key hotkey is blocking it. Turn off **Enable shortcuts** or change the shortcut. |
| The phone cannot connect | Use the same Wi-Fi, allow the firewall for private networks, and set your Wi-Fi network profile to **Private**. Guest Wi-Fi and "AP isolation" block devices from reaching each other. |
| A video starts late | Re-export big MP4 files as "web optimized" (see Tips). |
| Videos stay on screen after closing the app | Refresh the Browser Source once. The overlay clears itself when the connection to the app is lost. |
| No thumbnail or duration | Windows could not read the file. MP4 (H.264) works best, and WebM may need extra Windows codecs. |

## Roadmap

Ideas for the next versions:

- [ ] Visual position editor: drag and resize the video on a mini 16:9 preview
- [ ] Chroma key eyedropper with a live color preview and green spill reduction
- [ ] Drag and drop video files onto the cards, and reorder cards by dragging
- [ ] A clear marker (and "Locate file") when a video file goes missing
- [ ] Audio-only slots
- [ ] Pages or profiles for more than 8 clips
- [ ] Installer, system tray, single instance, and a log file

## Credits

- Built with C#, WPF, and ASP.NET Core on .NET 10.
- QR codes by [QRCoder](https://github.com/codebude/QRCoder) (MIT).
- Icons use the Segoe MDL2 Assets font that ships with Windows.

## License

Released under the [MIT License](LICENSE).
