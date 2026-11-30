# ChessSynth

*Ever wonder what your chess sounds like ?*
*Turn any chess game into a unique soundscape !*

**Live site: https://hijolgit.github.io/ChessSynth/**

![ChessSynth preview](preview.png)

Paste a chess game (PGN, English or French piece letters) and the page turns it into ambient music, with an animated board. The same game always gives the same music: there is no randomness anywhere.

## What is in this folder
- `index.html`: the whole app in a single file (no libraries, no server, no tracking).
- `preview.png`: the screenshot shown above.
- `RELEASE_NOTES.md`: what changed in each version (this one is v2.3).

## Try it locally
Double-click `index.html` (Chrome, Edge, Firefox or Safari, recent versions). Press **Play**: browsers only allow sound after a click.

## Put it online
Any static host works; upload `index.html` as is.
- **GitHub Pages**: add `index.html` to a repository, then Settings, Pages, deploy from the main branch.
- **Netlify / Cloudflare Pages / Vercel**: drag the folder into the dashboard.
- **Your own web space**: copy `index.html` into the site folder.

No build step, no back end. HTTPS is not required for the sound.

## Sharing a game
Use **Export > shareable HTML** in the page: it downloads one file with the game already pasted in and your current drone, drums, delay, reverb and low-pass settings. Send that file or host it the same way.

## Also exports
MIDI (one channel per piece, see the rules in the source) and WAV.
