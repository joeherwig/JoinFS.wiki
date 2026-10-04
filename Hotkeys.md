# Hotkeys

JoinFS can react to global keyboard shortcuts, so you can control it without leaving the
simulator (handy in VR, where reaching the JoinFS window is awkward).

## Enable and change a hotkey

Open **File → Shortcuts**. Every hotkey is **off by default**. Tick the ones you want and, if
you like, change the key combination. Keys are written like `CTRL+SHIFT+R`.

## Available hotkeys

| Action | Default key |
|---|---|
| Toggle the network on/off | `CTRL+N` |
| Toggle the simulator connection on/off | `CTRL+S` |
| Allow shared cockpit with the selected user | `CTRL+A` |
| Hand over controls to the selected user | `CTRL+H` |
| Enter/leave the cockpit of the selected aircraft | `CTRL+E` |
| Follow the selected aircraft | `CTRL+F` |
| Start recording | `CTRL+SHIFT+R` |
| Start overdub | `CTRL+SHIFT+O` |
| Stop recording/playing | `CTRL+SHIFT+X` |
| Play/pause replay | `CTRL+SHIFT+P` |

## Recorder hotkeys

The four recorder hotkeys do what the buttons in the [Recorder](Recorder) window do, with two
differences that make them usable without touching the mouse:

- **Record while a recording is running** stops it, saves it automatically and starts a new
  one. The saved file is written to your JoinFS documents folder (see
  [Recorder](Recorder#automatic-saving)). No dialog opens.
- **Overdub while a recording or overdub is running** stops it and starts a new overdub pass on
  the same track.
- **Overdub with nothing recorded yet** simply starts a normal recording.
- A hotkey does nothing when the matching Recorder button would be greyed out (for example
  **Play** with nothing recorded), even if the Recorder window is closed.
