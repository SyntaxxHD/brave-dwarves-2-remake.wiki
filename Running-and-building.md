# Running and building

The project has been developed with Node.js 24. Use a browser with WebGL2 and Web Audio support. Chromium has been checked during development. Other browser engines still need their own playtesting.

From the project directory, run:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. The converted assets in `public/assets` are already included, so the original installation is not needed just to run this checkout.

The game keeps its original 4:3 layout and fits it inside the browser window. Use F11 or Alt + Enter for fullscreen. Press a key or click inside the page if audio has not started. Controller access should be tested on localhost or HTTPS.

## Production builds

```sh
npm run build
npm run preview
```

The build runs TypeScript checks and writes the site to `dist`. Preview serves that build locally. A deployed copy needs everything in `dist`, including the asset directory. Opening `index.html` directly from the filesystem is not a substitute for serving the site.

GitHub Pages deployment is handled by the tagged-release workflow described in [Releasing](Releasing). Normal local builds show the package version with a `-dev` suffix. Published builds take their version from the release tag.

`npm run typecheck` checks TypeScript without building. `npm run format` applies the repository's Prettier formatting.

## Assets and saved games

Only run `npm run assets` when you want to regenerate the converted resources. It needs the original extracted data and FFmpeg. It replaces the generated asset directory, so see [Asset conversion](Asset-conversion) before running it.

The browser stores saves, settings, scores and episode progress in local storage. Saves retain the fields used by the remake's existing save format. This is not a direct importer for the original Windows game's `.sav` files.

Using Vite's development server and production preview creates two different website origins because their ports differ. They therefore have separate saved games. The same applies when moving from localhost to a hosted copy.

The original installation, executable dumps and temporary verification tools stay outside the tracked project files. There is no permanent test suite in the repository. The latest verification results are described in [Challenges and accuracy](Challenges-and-accuracy).
