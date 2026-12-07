# Neon Snakes

A beginner-friendly remix of the classic Snake game, styled like a neon arcade cabinet. Steer around the board, eat the glowing fruit, and try to beat your best score.

![Neon Snakes arcade game](https://img.shields.io/badge/game-Snake-63f4a1?style=for-the-badge)
![Built with](https://img.shields.io/badge/built%20with-JavaScript%20%2B%20CSS-62eaff?style=for-the-badge)

## Play locally

The game has no runtime network dependencies. After downloading or cloning the project, open `index.html` in a modern browser to play offline. The root page opens the game in `src/index.html`; if your browser blocks local files, serve the folder locally instead.

To run it with the development server, you’ll need [Node.js](https://nodejs.org/) and npm:

```sh
npm install
npm start
```

Open the local address printed in the terminal. You can also publish the repository with GitHub Pages; its root `index.html` forwards visitors to the game. To create a production build:

```sh
npm run build
```

## How to play

- Choose from three modes (**Easy**, **Normal**, or **Hard**) and three themes on the start screen.
- Use the **arrow keys** or **WASD** to steer. On phones and tablets, use the on-screen arrows.
- Press **Space** to pause.
- Easy and Normal wrap at the edges; Hard has walls, three fruits, and one rival worm that chases fruit. When they collide, the longer snake pushes the shorter one back up to three spaces; equal lengths bounce apart. Biting your own tail is fatal in every mode.
- Eat fruit to grow. Rival worms grow when they eat fruit too.
- Your best score is saved in this browser.
- If browser privacy settings block local storage, the game still works and keeps the best score in memory for the current page.

## Beginner-friendly edits

- Change the arcade colors and board styling in `src/css/arcade-snake.css`.
- The three themes are Neon Arcade, The Matrix, and Theme by afiqanuwar. Add a stylesheet and an entry to the `THEMES` list in `src/index.html` to make another.
- Adjust the welcome instructions and default difficulty in `src/index.html` and `src/js/snake.js`.
- The existing game logic is in `src/js/snake.js`; try small changes and test each one.

## Credits and license

This project is a customized learning remix of [Patrick Gillespie’s JavaScript Snake](https://github.com/patorjk/JavaScript-Snake), originally created by Patrick Gillespie with contributions from the upstream project’s contributors. The original MIT license is kept in [`LICENSE`](./LICENSE); retain it and its copyright notice when redistributing this project.

The DOS UI styles are based on [TuiCss](https://github.com/vinibiavatti1/TuiCss), whose MIT license is included at `src/css/tuicss/LICENSE.md`. Existing theme files and game assets retain their upstream credits and notices.

The pixel-art direction takes general inspiration from [eBoy’s detailed pixel worlds](https://www.eboy.com/) and [Derek Yu’s compact game sprites](https://www.derekyu.com/). The snake and fruit sprites are original CSS pixel art; no artwork is copied.

The Matrix theme’s potion collectible is from [tstamborski/pixelart-icons](https://github.com/tstamborski/pixelart-icons), released under CC0 1.0. It is included locally at `src/css/images/matrix-potion32.png`, so the game does not need a network connection to load it.
