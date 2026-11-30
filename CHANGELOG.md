# MPC Remote Screen Viewer: release notes

## 1.6.0

- **New: Terminal button.** A new toolbar button, left of About, opens a terminal window with an ssh
  session to the connected device (Terminal on macOS, a command prompt on Windows, or your terminal application on Linux).
- The frame rate limit (device default, 15 fps or 5 fps) is now a choice in Settings.
- Windows and Linux no longer show a menu bar. Everything is on the toolbar or has a shortcut: P screenshot,
  R refresh, S statistics, F or F11 full screen, F12 remote control, Ctrl+, Settings.
- The window now opens at the same size on Windows as on macOS.
- The gap under the audio section of Settings is gone.

## 1.5.0

- The Device Information window closes when the connection stops or drops.
- While audio is playing, a stereo level meter with a volume slider appears at the right of the status bar
  (drag, scroll, or double-click for full volume). The volume is remembered, and a new "Show volume and
  level meter" setting, on by default, turns the meter off.
- The first connection after launch is retried before an error is shown. It sometimes failed at once with
  "No route to host" and worked a couple of seconds later; the window now says "Connecting" until a second
  attempt has also failed.
- The Settings window now looks like the Device Information and About windows.
- Device Information shows the level of the audio received, as a small graph in the Audio section and a
  larger one beside the audio latency graph. The graphs are coloured from green to red as the signal gets
  hotter.

## 1.4.0

- The audio settings window is now called Settings, with an "Audio Output" section and a new "General"
  section. All choices are remembered. Open it with Cmd+, (macOS) or Ctrl+, (Windows), or from the
  application menu on macOS.
  - "Show mouse presses on screen": while remote control is on, a press shows a white ring round the
    pointer. Video recordings include it.
  - "Show connection information": the figures in the status bar.
  - "Show port number" (off by default): hides the port field to keep the toolbar simple. The saved port is
    still used.
- While connected, the toolbar shows only the device you are attached to. The port and password fields
  come back when you disconnect.
- Device Information is much more informative:
  - It shows the screen size and rotation, whether the device accepts control and shares audio, the frame
    rate limit you chose, and live figures: frame rate, video data rate, quality, round-trip time and, for
    audio, its format, output rate, delay, dropouts and delay corrections. Small graphs sit beside the
    figures that change.
  - A button at its top right opens a side panel of graphs for the last two minutes. They are already
    filled in when you open the panel.
  - The panel also has a map showing where the picture has changed lately ("Screen updates"), and a map of
    where the pointer was sent: blue for moves, green for drags and pink for clicks.
  - The window no longer blocks the main window: it stays open, updating, while you carry on. Its toolbar
    button is highlighted while it is open, and clicking the button again closes it.
- A device that does not report its model is now called "MPC" in Device Information and the recent hosts
  list.

## 1.3.0

- While not connected, the window background is a dark grey panel patterned with Akai Professional logos.
- New Scale button, between Control and Full Screen. When it is on (the default) the picture is scaled to fit
  the window. When it is off the picture is shown at actual size: where it is larger than the window, scroll
  with the mouse wheel and, with remote control off, drag to pan. Shift-click or double-click the button to
  size the window to show the whole picture at 100%. The setting is remembered.
- Fixed the last picture from a lost connection flashing on and off while the viewer retries.
- Esc now always leaves full screen, even while remote control is on.
- In full screen, moving the mouse to the top-left corner shows a button that leaves full screen.
- Shift-clicking the Full Screen button also scales the picture to fit the screen.
- Clicking the picture while remote control is off now pulses the red dot in the status bar to draw
  attention to the message.
- The viewer remembers whether audio and remote control were on, and switches them back on the next time it
  connects, if the device offers them.
- New Device Info button, beside Full Screen. It shows the device's model, serial number, firmware version
  and protocol version. Anything an older device does not report shows as "unknown".
- The recent hosts list shows each device's model, and the viewer remembers its serial number and firmware
  version.
- The output channels list in the audio settings now matches the rest of the viewer.

## 1.2.0

- Menus and drop-down lists, including the recent hosts list, now match the toolbar's look, and so does the
  Audio Output settings window.
- Fixed the toolbar sometimes not coming back after leaving full screen. Esc or F11 now always leave full
  screen, and entering full screen shows "Press Esc (or F11) to exit full screen mode" for a few seconds.
- Clicking the picture while remote control is off now says so in the status bar, with a small red dot.
- New Record button (a video camera), beside Screenshot, and File > Start/Stop Recording. It records the
  screen to a QuickTime .mov on the Desktop, with the device's audio if the Audio button is on. The button
  pulses red while recording. Recording stops, and the file is finished, if the connection ends, and the
  finished video opens in your default player.

## 1.1.0

- New Full Screen button on the toolbar, beside the remote control button. It does the same as F11 and
  View > Full Screen.
- New Licence window, opened from About, listing the licence agreement and the third-party licences the
  viewer uses.

## 1.0.0

- Initial recorded version.
