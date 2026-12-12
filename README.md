# MUSTAFA.EXE

An interactive 2D pixel-art game portfolio. Walk through Developer City with a
small character; each building opens a section of the portfolio. A plain text
version of the same content is one click away.

**Live:** https://mostafaa963.github.io/mustafa-exe/

## What is in this repository

This repository holds the **built site** that GitHub Pages serves: `index.html`,
one hashed JavaScript bundle, one hashed CSS file, the favicon, the social
preview image and `.nojekyll`. There is no build step here and nothing to
install.

The source project (Vue 3 + Vite + Phaser 3: the game scenes, the Vue
components, the portfolio data and the full documentation) lives outside this
repository. To update the site, rebuild that project and replace the files in
the repository root.

## Controls

- WASD or the arrow keys to move
- E to open the building you are standing next to
- ESC to close a window
- On a phone: the on-screen pad and the round E button

## Stack

Vue 3 (Composition API), Vite, Phaser 3, plain JavaScript. No backend, no
database, no external assets: the art and the sounds are generated at runtime.
