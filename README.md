# OSC Sender

OSC Sender is an app for sending Open Sound Control (OSC) messages over UDP, to test or trigger lighting desks, sound and video software, and any other OSC device. Save the messages you use as preset pads and fire each one with a click or a keyboard shortcut.

**Download the Mac and Windows versions from [Releases](../../releases/latest). On iPhone and iPad, get it from the [App Store](https://apps.apple.com/nz/app/osc-sender/id6848044329).**

OSC Sender for Mac and Windows is free. If you find it useful, you can [support it on Ko-fi](https://ko-fi.com/adamd9922).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/adamd9922)

![OSC Sender with the message editor on the left and coloured preset pads on the right](screenshots/main-window.png)

## Mac

- Needs macOS 13 (Ventura) or later on Apple silicon (M1 or newer).
- Download `OSC-Sender-mac-<version>.zip` (for example `OSC-Sender-mac-1.8.2.zip`), unzip it, and move **OSC_Sender.app** to Applications.
- From version 1.8.2 the app is signed with an Apple Developer ID and notarized by Apple, so it opens with a double-click. macOS may ask you to confirm it was downloaded from the internet: click **Open**.
- If you are on an older version (1.8.1 or earlier, signed only ad hoc), macOS may say it's from an unidentified developer. Right-click (or Control-click) the app, choose **Open**, then **Open** again, or go to System Settings ▸ Privacy & Security and click **Open Anyway**.

## Windows

- Needs Windows 10 or 11 (64-bit). Nothing else to install.
- Download `OSC-Sender-windows-<version>.zip`, extract it (right-click the zip, choose **Extract All**), and run **OSC_Sender.exe**.
- If Windows SmartScreen warns about an unknown publisher, click **More info** ▸ **Run anyway**.

## iPhone and iPad

- Get it from the [App Store](https://apps.apple.com/nz/app/osc-sender/id6848044329). Needs iOS or iPadOS 17 or later.
- It has the same message editor, argument types, colour-coded preset pads, list view and drag-to-reorder as the desktop app, plus light and dark mode and a larger layout on iPad. Tap a pad to send it, and long-press a pad to change its colour, edit or delete it.
- The first time you send to a device on your network, iOS asks for **Local Network** access. Tap **Allow**. You can change this in Settings ▸ Privacy & Security ▸ Local Network.
- **Send repeatedly** works as on the desktop: tick it, tap **Send** to start and **Stop** to end. iOS pauses apps in the background, so a repeating send stops when you leave the app.
- Your presets and settings stay on your device. The app collects no data. See the [privacy policy](https://www.splashaudio.co.nz/osc-sender-ios-privacy.html).

<p>
  <img src="screenshots/ios-iphone.jpg" alt="OSC Sender on iPhone" height="420">
  <img src="screenshots/ios-ipad.jpg" alt="OSC Sender on iPad" height="420">
</p>

## Using OSC Sender

The message editor is on the left and your preset pads are on the right.

1. Enter the destination: an IPv4 address or a hostname such as `localhost`, and the UDP port the receiver listens on. IPv4 broadcast addresses such as `255.255.255.255` work too.
2. Enter an OSC address starting with `/`, and any arguments, separated by commas.
3. Click **SEND**, or press Return. Turn on **Send repeatedly** to keep sending at an interval until you click **STOP** or press Esc.

The light in the top right flashes green on each send, stays green while repeating, and turns red if a send fails. **Last sent** at the bottom shows what went where.

### Arguments

With the type set to **Auto (mixed)**, each value's type is detected, so one message can mix types:

| You type | Sent as |
|---|---|
| `1` | Integer (32-bit) |
| `0.5` or `1e5` | Float |
| `true` / `false` | Boolean |
| `kick` | String |
| `"a, b"` or `'2'` | String. Quotes keep commas and stop numbers being converted. |
| `i:5`, `f:1`, `s:true`, `b:false` | Integer, Float, String, Boolean. The prefix forces the type. |

For example, `1, 0.5, "Lead vocal", true` sends an integer, a float, a string and a boolean. You can also choose a single type (String, Integer, Float or Boolean) for every value.

### Preset pads

- **Save as New…** saves the current message as a pad. The suggested name is the address and its arguments, such as `/fader/1 0.5`, so one address can have several presets.
- **Click a pad** to send it once. **Cmd+1 to Cmd+9** (Ctrl+1 to Ctrl+9 on Windows) send pads 1 to 9.
- **Cmd-click a pad** (Ctrl-click on Windows) to load it into the editor, change it, and click **Update**.
- **Right-click a pad** to send, edit, rename or delete it, or to give it a **Colour**.
- **Pads / List** switches between a grid of pads and a list with one row per preset.
- **Rearrange** lets you drag pads into a new order.
- **Hide Presets** (Shift+Cmd+P) hides the pads and makes the window narrower. Cmd+1 to Cmd+9 still work.
- **Hide Editor** does the opposite: it hides the message settings and the Send bar, leaving only the presets. **Show Editor** brings them back.

<p>
  <img src="screenshots/hide-editor.png" alt="Hide Editor: only the coloured preset pads are shown" height="420">
  <img src="screenshots/hide-presets.png" alt="Hide Presets: only the message editor is shown" height="420">
</p>

*Left: **Hide Editor** leaves only the presets. Right: **Hide Presets** leaves only the message editor.*

Your settings and presets are saved automatically on your computer.

## Troubleshooting

- **Nothing arrives:** check the address and port match the receiver, that the receiver is listening for OSC over UDP, and that a firewall isn't blocking UDP. For software on the same computer, use `127.0.0.1`.
- **Nothing arrives from iPhone or iPad:** check that Local Network access is allowed for OSC Sender in Settings, and that the device is on the same Wi-Fi network as the receiver.
- **"Invalid settings":** the OSC address must start with `/`, quotes must be closed, and integers must be between -2147483648 and 2147483647 (use a float for bigger numbers).
