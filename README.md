# ImBored — tigersmith12.github.io

A small project directory for [tigersmith12.github.io](https://tigersmith12.github.io/). The site is plain HTML and CSS: no JavaScript, package installs, or build step are required.

## Files

- `index.html` — project descriptions and links.
- `styles.css` — layout, colors, and responsive styling.

## Edit the project list

1. Edit `index.html` to change a title, description, or URL.
2. To add a project, copy an `<article class="project-card">` and update its label, description, live-page link, and source-repository link.
3. Keep URLs case-sensitive and test the live page before adding an active **Preview** or **Open** link. For an in-progress project, show a disabled **Preview** button beside its repository link; replace it with an active preview link after deployment is verified.
4. Preview locally with Python:

   ```sh
   python3 -m http.server 8000
   ```

   Then open `http://localhost:8000` in a browser.

The site is published by GitHub Pages from the `main` branch at the repository root. After pushing edits to `main`, Pages publishes the static files; there is no build command to run.

## Linked-repository follow-ups

Checked against the linked public repositories on 2026-11-28. These are small maintenance suggestions, not requirements for the directory itself.

- **DragCalc** — Its Pages entry exists at [the offline calculator](https://tigersmith12.github.io/DragCalc/drag-calculator-offline.html), but the repository currently has no README. Add a short overview, usage/offline notes, and the live link. Its GitHub description is currently a Replit URL; a plain-language summary would be more useful in search results.
- **MatrixRain** — Both browser pages are available: [`matrix_widget.html`](https://tigersmith12.github.io/MatrixRain/matrix_widget.html) and [`matrix_fall.html`](https://tigersmith12.github.io/MatrixRain/matrix_fall.html). The README refers to `matrix_screensaver.sh`, while the repository currently contains `matrix.sh` and `Matrix_svr.sh`; update the instructions to match the actual filenames and link the two demos near the top.
- **_NUL** — The README already explains the project well. Add its [browser version](https://tigersmith12.github.io/_NUL/) near the top so visitors can find the demo quickly.
- **Nebula Lab** — The directory marks this as **In progress** and links to the [repository](https://github.com/tigersmith12/realtime-exposure-time-view-). Its `main` branch currently contains only a README, and Pages is configured for an Actions-based deployment with no recorded deployment. Add/restore the app and a working Pages workflow, confirm a successful deployment, then replace the card's disabled **Preview** button with a link to `https://tigersmith12.github.io/realtime-exposure-time-view-/`.

For any build-based project hosted at `/<repo-name>/`, make sure the Pages workflow publishes the built output and the app uses that repository path as its asset base (for example, Vite's `base: '/<repo-name>/'`). This prevents assets from incorrectly loading from the site root.
