# NEEDLEwork project page

Source of https://jren03.github.io/needlework-site/, published by GitHub Pages from the `main`
branch. The old address, https://needle-work.github.io/, redirects here. The code is at
https://github.com/jren03/needlework.

Preview it locally from this folder:

```sh
tools/serve.sh
```

then open http://127.0.0.1:8765/. It is `python3 -m http.server` plus support for HTTP range
requests, which lets videos seek.

`index.html` holds the page content, `style.css` the layout and typography, `app.js` the
interactive controls, and `charts.js` the SVG charts. `assets/data/` holds chart data;
`assets/figures/` and `assets/media/` hold images and videos.
