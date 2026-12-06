![Mobile navigation menu](images/closed.png)

![Mobile navigation menu](images/open.png)

# Header Component

A responsive header component built with plain HTML and CSS.

## Features

- Logo linking to the home page.
- CSS-only hamburger menu with a full-screen mobile navigation overlay.
- Inline navigation links on screens at least 48em wide.
- Courier New typography and a dark background.

## Customise

Add your own page content in `index.html` after the `.header-container` block. You can also replace the logo and edit the links in the navigation; keep the checkbox, label and nav elements together for the mobile menu to work.

## Run locally

With Python 3 installed, run:

```sh
sh serve.sh
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. Press Ctrl+C in the terminal to stop the server. To use a different port, pass it as an argument, for example `sh serve.sh 8001`.

## Files

- `index.html` — header markup.
- `css/styles.css` — layout, responsive styles and menu interaction.
- `images/logo.png` — header logo.
- `images/closed.png` — mobile menu closed state screenshot.
- `images/open.png` — mobile menu open state screenshot.
