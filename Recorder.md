# Recorder

The Recorder captures the aircraft you are flying (and other objects marked for recording) and
plays them back later. Open it from **File → Recorder** in the main window.

## Buttons

| Button | What it does |
|---|---|
| **Record** | Starts a new recording. |
| **Overdub** | Plays the existing recording and records additional aircraft on top of it. With nothing recorded yet it behaves like **Record**. |
| **Play / Pause** | Plays the recording back, or pauses/resumes it. |
| **Stop** | Ends recording or playback. |

Recordings are `.jfs` files. Use the Recorder's **File** menu to open, add (merge in) or save a
recording. Several tracks can be joined later by adding recordings to each other.

## Automatic saving

Starting a new recording while the previous one is unsaved no longer asks you anything: the
previous recording is saved automatically to

    Documents\<JoinFS folder>\yyyy-MM-dd_HHmmss_<callsign>.jfs

where `<callsign>` is the callsign of the first aircraft in the recording (or `recording` if
there is none), and `<JoinFS folder>` is the same folder JoinFS uses for `whazzup.txt`. An
existing file is never overwritten; a number (`-2`, `-3`, ...) is appended instead. The main
window's status bar shows the name of the saved file for a few seconds. Empty recordings are
not saved. If the file can't be written, the old recording is kept and the new one is not
started.

When you close JoinFS with an unsaved recording it still asks whether to save it.

## Keyboard shortcuts

Record, Overdub, Stop and Play/Pause can be assigned to [hotkeys](Hotkeys), for example for VR.

## Replaying for other pilots

A replayed track is only visible to other pilots once they allow it, see
[Recorder Playback: Broadcasting Replayed Tracks as AI Traffic](Recorder-Broadcast-and-AI-Visibility).
