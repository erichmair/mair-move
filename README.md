# Mair Move

A minimal, dark-mode guided workout site built with HTML, CSS, and vanilla JavaScript. It has no backend, build step, account system, or external runtime dependencies.

## What's included

- **Warm-up:** 10 placeholder movements, advanced manually, with no timer.
- **Strength:** choose 1–5 rounds of five exercises. Each exercise runs a 20-second preview/rest interval followed by a 40-second active interval.
- **Yoga:** five exercises using the same 20-second OFF / 40-second ON rhythm, with no setup screen.
- Pause, resume, and exit controls for timed workouts.
- Subtle synthesized countdown and transition tones using the Web Audio API.
- Completion checkmarks saved in the browser with `localStorage`.
- Responsive dark interface with a muted green palette and subtle pixel-art-inspired placeholder illustrations.

Exercise names, descriptions, and image paths are kept separately in `workouts.js`.

## Run locally

You can open `index.html` directly in a modern browser. For a more representative local web-server experience, use one of these options from the project folder:

### Python

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

### Visual Studio Code

Open the folder in VS Code and use the Live Server extension, if installed.

The first time you start a timed workout, your browser may require the page to be interacted with before it will play audio. The timer itself does not depend on audio being available.

## Customize exercises and images

1. Open `workouts.js`.
2. Edit the `name` and `description` values in the relevant phase's `exercises` array.
3. To use an image or GIF, place the file in `assets/images/` and set its relative path, for example:

   ```js
   { name: 'Example Movement', description: 'Movement notes.', image: 'assets/images/example.gif' }
   ```

4. Leave `image: ''` to use the built-in placeholder illustration.

Strength is designed around five exercises per round, and Yoga around five exercises. You can change the exercise arrays; the timer reads their lengths automatically. The Strength setup duration label assumes five exercises per round, so update that display calculation in `app.js` if you change the intended round length.

## Completion data

Completion marks are stored locally in the current browser under `mair-move-completions-v1`. They persist between visits in that browser. Clearing site data or using another browser/device will clear or not share those marks. There is intentionally no reset/settings interface in this first version; to clear the marks manually, open the browser developer console on the site and run:

```js
localStorage.removeItem('mair-move-completions-v1');
location.reload();
```

## Publish with GitHub Pages

1. Sign in to GitHub and create a **new repository** (for example, `mair-move`). For a personal project, a public repository is the simplest option; a private repository may require a plan that supports Pages for private repositories.
2. Extract the ZIP. The `mair-move` folder contains the site files.
3. Open the new repository on GitHub. Choose **Add file → Upload files**.
4. Upload the *contents* of the `mair-move` folder (so `index.html`, `styles.css`, `app.js`, `workouts.js`, `README.md`, and `assets/` appear at the repository's top level), then commit the changes to the `main` branch.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then select **Save**.
8. Wait for the Pages deployment to finish. The site URL will be shown in the Pages settings; it usually looks like `https://YOUR-USERNAME.github.io/mair-move/`.
9. Open that URL and test each phase, including pause/resume and completion. GitHub Pages can take a few minutes to publish after the first setup.

For future updates, upload/commit the changed files to the same branch. GitHub Pages will publish the update automatically.

## Project structure

```text
mair-move/
├── index.html
├── styles.css
├── app.js
├── workouts.js
├── README.md
└── assets/
    ├── favicon.svg
    ├── images/
    └── sounds/
```

The `sounds/` folder is intentionally empty because all countdown tones are generated in-browser with Web Audio.
