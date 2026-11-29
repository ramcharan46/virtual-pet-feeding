# Virtual Pet — Feeding — PRO-C34

A p5.play virtual dog exercise that reads food stock from Firebase Realtime Database and updates the food count when the pet is fed.

## Preview locally

From the repository root, start a static HTTP server with Python 3 and open <http://localhost:8000> in a browser.

```sh
python -m http.server 8000
```

The page loads scripts from a CDN and needs network access.

For a local demo with persistent state, configure a Firebase Realtime Database that you control in `index.html`. Use the paths read and written by the sketch and game scripts.

## Source guide

- [index.html](index.html)
- [sketch.js](sketch.js)
- [style.css](style.css)

The repository also includes artwork, models, or audio loaded by the scene. Keep assets at their checked-in paths when serving the project.
