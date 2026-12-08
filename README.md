# pile-finder

A phone web app that tells you which pile you are looking at on a pile field.

Point the camera at a pile (Live), load a photo (Photo), or set a position and direction on the layout (Plan).
The app places you on the pile layout, draws your line of sight and highlights the pile in the crosshair with a
confidence figure. Tapping piles you know in the picture pins down your position and heading.

The pile data for each site is encrypted in `index.html` (PBKDF2-SHA256 + AES-256-GCM) and unlocks only with the
site password. Camera, location and compass readings stay on the phone; the page sends nothing anywhere.

Open on a phone: https://annai-hub.github.io/pile-finder/

Install it from the browser (iPhone: Share → Add to Home Screen; Android: ⋮ → Install app). The installed app works offline;
updates arrive the next time it is opened with signal.
