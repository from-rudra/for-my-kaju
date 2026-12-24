# A Little Note — Apology & Appreciation Website
A short, responsive personal note made with HTML, CSS, and vanilla JavaScript.

## Personalise
Edit `js/config.js` to change the login username/password, names, welcome text, apology, appreciation notes, and closing. Later sections start hidden and appear only after the username and password match. Since this is a static website, the values and page content remain inspectable in browser tools; this is a casual gate, not secure authentication.

## Spotify playlist
Paste a playlist URL into `spotifyPlaylistUrl` in `js/config.js` (for example, `https://open.spotify.com/playlist/…`). The page converts supported Spotify playlist links into an embedded player. Spotify may ask the visitor to sign in to play some tracks.

## Add photos
Put 2–3 image files in `assets/photos/` (create that folder if needed), then set each `photos` entry's `src` to its relative path, such as `assets/photos/photo-1.jpg`, and edit its caption. The layout shows up to three images.

## Open in VS Code
Extract the ZIP, open `apology-appreciation-website` in VS Code, and edit `js/config.js`. Open `index.html` directly or use the Live Server extension. No build commands are needed.

## Files
`index.html` is the page; `css/style.css` contains layout and responsive styling; `js/config.js` contains content and media settings; `js/main.js` contains gate, card, Spotify, and gallery behavior.
