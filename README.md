# random-cat-generator
React application that generates random cat facts and photos. MEOW! 🐈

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
