# ChessSynthEngine

*Ever wonder what your chess sounds like ?*

Paste a chess game (PGN, English or French piece letters) and the page turns it into ambient music. The same game always gives the same music.

## What is in this folder
- `index.html`: the whole app in a single file (no libraries, no server, no tracking).
- `RELEASE_NOTES.md`: what changed in this version.

## Try it locally
Double-click `index.html` (Chrome, Edge, Firefox or Safari, recent versions). Press **Play**: browsers only allow sound after a click.

## Put it online
Any static host works; upload `index.html` as is.
- **GitHub Pages**: add `index.html` to a repository, then Settings, Pages, deploy from the main branch.
- **Netlify / Cloudflare Pages / Vercel**: drag the folder into the dashboard.
- **Your own web space**: copy `index.html` into the site folder.

No build step, no back end. HTTPS is not required for the sound.

## Sharing a game
Use **Export shareable HTML** in the page: it downloads one file with the game already pasted in and your current drone, percussion, delay and reverb settings. Send that file or host it the same way.

## Also exports
MIDI (one channel per piece, see the rules in the source) and WAV.
