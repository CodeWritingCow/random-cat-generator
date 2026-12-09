# random-cat-generator
React application that generates random cat facts and photos. MEOW! 🐈

## Screenshots

Use the switch in the header to toggle between dark and light mode. Your choice is remembered; on a first visit the app follows your OS setting.

| Dark mode (toggle on) | Light mode (toggle off) |
|---|---|
| ![Random Cat Generator in dark mode](docs/screenshot-dark.png) | ![Random Cat Generator in light mode](docs/screenshot-light.png) |

## Running locally

There is no build step or dependency install. The app is a single `index.html` that loads React, Material UI and Babel from CDNs.

Serve the repo folder with any static web server (opening `index.html` directly from disk won't load the cat facts, because browsers block `fetch` on `file://` pages):

```sh
# Python
python -m http.server 8000

# or Node
npx http-server -p 8000
# or
npx serve .
```

Then open http://localhost:8000 (or http://localhost:3000 if you used `npx serve`, which defaults to port 3000).
