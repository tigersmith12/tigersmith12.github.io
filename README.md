# ImBored — tigersmith12.github.io

A small project directory for [tigersmith12.github.io](https://tigersmith12.github.io/). The site is plain HTML and CSS: no JavaScript, package installs, or build step are required.

## Files

- `index.html` — project descriptions and links.
- `styles.css` — layout, colors, and responsive styling.

## Edit the project list

1. Edit `index.html` to change a title, description, or URL.
2. To add a project, copy an `<article class="project-card">` and update its label, description, preview, and repository links.
3. Keep URLs case-sensitive. Use a disabled Preview button until the live page has been deployed and checked; the examples below show both states.
4. Preview locally with Python:

   ```sh
   python3 -m http.server 8000
   ```

   Then open `http://localhost:8000` in a browser.

The site is published by GitHub Pages from the `main` branch at the repository root. After pushing edits to `main`, Pages publishes the static files; there is no build command to run.

## Preview states and HTML examples

Project progress and preview availability are separate: an in-progress project can have a live preview. Keep its repository link available in every state. The snippets use existing classes from `styles.css`; only the card markup needs to be copied.

### 1. In progress, preview not deployed

Use a native disabled button instead of linking to a page that is not live. The card text explains why the button is disabled. This example is for any project that is still waiting for its first deployment:

```html
<article class="project-card project-card--pending">
  <p class="card-label">In progress</p>
  <h3>Future Project</h3>
  <p>The live demo is not deployed yet. You can still browse the project repository.</p>
  <div class="card-actions">
    <button class="primary-link" type="button" disabled>Preview</button>
    <a class="primary-link" href="https://github.com/username/repo-name/">
      View project repository <span aria-hidden="true">→</span>
    </a>
  </div>
</article>
```

### 2. In progress, preview deployed

After the Pages URL loads successfully, replace the disabled button with a normal link. Keep the **In progress** label and dashed card style if the project is still being worked on:

```html
<article class="project-card project-card--pending">
  <p class="card-label">In progress</p>
  <h3>Nebula Lab</h3>
  <p>Try the current build; features are still changing.</p>
  <div class="card-actions">
    <a class="primary-link" href="https://tigersmith12.github.io/realtime-exposure-time-view-/">
      Preview <span aria-hidden="true">→</span>
    </a>
    <a class="primary-link" href="https://github.com/tigersmith12/realtime-exposure-time-view-">
      View project repository <span aria-hidden="true">→</span>
    </a>
  </div>
</article>
```

### 3. Published project

For a project that is no longer in progress, remove `project-card--pending`, replace the status label and description, and keep the active preview and source links. Replace the example URLs and text with the project's real details:

```html
<article class="project-card">
  <p class="card-label">Tool · Project category</p>
  <h3>Project name</h3>
  <p>A short, plain-language description of what visitors can do.</p>
  <div class="card-actions">
    <a class="primary-link" href="https://username.github.io/repo-name/">
      Open project <span aria-hidden="true">→</span>
    </a>
    <a class="text-link" href="https://github.com/username/repo-name/">
      Source code
    </a>
  </div>
</article>
```

## Linked-repository follow-ups

Checked against the linked public repositories on 2026-11-28. These are small maintenance suggestions, not requirements for the directory itself.

- **DragCalc** — Its Pages entry exists at [the offline calculator](https://tigersmith12.github.io/DragCalc/drag-calculator-offline.html), but the repository currently has no README. Add a short overview, usage/offline notes, and the live link. Its GitHub description is currently a Replit URL; a plain-language summary would be more useful in search results.
- **FH_Bingo** — The [live bingo generator](https://tigersmith12.github.io/FH_Bingo/) is deployed through GitHub Pages; source is in the [FH_Bingo repository](https://github.com/tigersmith12/FH_Bingo). The repository README explains seeded cards, map/size filters, local game-file loading, win tracking, and saved cards.
- **MatrixRain** — Both browser pages are available: [`matrix_widget.html`](https://tigersmith12.github.io/MatrixRain/matrix_widget.html) and [`matrix_fall.html`](https://tigersmith12.github.io/MatrixRain/matrix_fall.html). The README refers to `matrix_screensaver.sh`, while the repository currently contains `matrix.sh` and `Matrix_svr.sh`; update the instructions to match the actual filenames and link the two demos near the top.
- **_NUL** — The README already explains the project well. Add its [browser version](https://tigersmith12.github.io/_NUL/) near the top so visitors can find the demo quickly.
- **Nebula Lab** — Its Pages workflow has a successful deployment recorded. The directory links to the [live preview](https://tigersmith12.github.io/realtime-exposure-time-view-/) and the [source repository](https://github.com/tigersmith12/realtime-exposure-time-view-). Keep both actions available, and confirm future deployments succeed before leaving the preview link active.

For any build-based project hosted at `/<repo-name>/`, make sure the Pages workflow publishes the built output and the app uses that repository path as its asset base (for example, Vite's `base: '/<repo-name>/'`). This prevents assets from incorrectly loading from the site root.
