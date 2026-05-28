# Maximilian Hagerf Personal Website

A modern single-page personal website for Maximilian Hagerf, built with plain HTML, Tailwind CSS v4, and pnpm.

## Stack

- Single source HTML file: `src/index.html`
- Tailwind CSS v4 CLI: `src/styles.css` to `dist/assets/styles.css`
- Static serving with `serve`
- pnpm scripts for install, build, preview, and production start

## Local Development

```bash
pnpm install
pnpm build
pnpm preview
```

The preview server uses `PORT` when provided and otherwise listens on `3000`.

## Dokploy Deployment

This repository can be deployed on Dokploy as a simple Node static server.

- Install command: `pnpm install --frozen-lockfile`
- Build command: `pnpm build`
- Start command: `pnpm start`
- Port: set `PORT` to the port Dokploy exposes, or let Dokploy inject it.
- Static output directory: `dist`

For a purely static Dokploy setup, build the app with `pnpm build` and serve the `dist` directory.

## Project Structure

```text
src/
  assets/
    hero-workspace.png
  index.html
  styles.css
package.json
README.md
```
