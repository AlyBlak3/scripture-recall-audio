# Scripture Recall — lesson audio

Narrated MP3s for [Scripture Recall](https://github.com/AlyBlak3/scripture-recall).
Nothing here but audio; the app itself lives in that repository.

They are served from GitHub Pages rather than from a release. Release assets are
sent as `Content-Disposition: attachment` with `Content-Type:
application/octet-stream` and no CORS header, which desktop browsers will play
anyway but mobile Safari treats as a download — so the app worked on a laptop
and silently fell back to live speech on a phone, which is the one place a
recording actually matters. Pages serves `.mp3` as `audio/mpeg`, inline, with
range requests for seeking.

It is also the same origin as the app (`alyblak3.github.io`), so cross-origin
rules do not apply at all.

## How these are made

Rendered offline from the lesson scripts with the macOS speech engine, by
`tools/build_audio.py` in the app repository — no paid voice service, and
nothing about the listener leaves their device. Voice: Evan (Enhanced).
64 kbps mono, 22.05 kHz, loudness-normalised to `I=-16, TP=-1.5`.

## Replacing them

This repository is kept to a single commit. A re-render replaces every file, so
keeping the history would add a few hundred megabytes each time; instead the
history is rebuilt and force-pushed, and the repository stays flat at about
180 MB. Nothing here is irreplaceable — every file can be regenerated from the
scripts.
