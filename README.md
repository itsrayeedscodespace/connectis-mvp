# Connectis MVP

Connectis is a standalone React prototype built with Vite. Everything currently runs in the browser; there is no backend, database, login setup, or `.env` file required.

## Run locally

You need Node.js 24 LTS (see `.nvmrc`) and npm.

```bash
git clone <repository-url>
cd connectis-mvp
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). Press `Ctrl+C` to stop the server.

If the repository is already on your computer, start with `cd connectis-mvp` and run the last two commands.

## Before handing off changes

```bash
npm run lint
npm run build
npm audit --audit-level=moderate
```

The production build is written to `dist/`. To test that build locally:

```bash
npm run preview
```

## Project map

- `src/App.jsx` contains nearly all application screens, components, sample data, and styling.
- `src/main.jsx` starts the React app.
- `src/index.css` contains global page styles.
- `src/assets/` contains local images.
- `public/` contains files copied directly into the build.
- `vite.config.js` contains Vite configuration. Its relative `base` setting lets the built app work from a subdirectory.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server with hot reload |
| `npm run lint` | Check the source with ESLint |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run deploy` | Build and publish `dist/` with `gh-pages` |

## Notes for the next developer

- The current experience uses in-memory/sample data, so browser refreshes reset the app.
- Google Fonts are loaded over the internet from within `src/App.jsx`; the app still runs offline, but those fonts may fall back.
- Install dependencies with `npm ci` to reproduce the versions in `package-lock.json`.
- Do not edit `dist/` or `node_modules/` by hand. Update the source and rebuild instead.

CI runs the same clean-install, lint, production-build and security checks on pushes and pull requests. Dependabot checks npm packages and GitHub Actions weekly.
