## Play locally

[Play now](https://afiqanuwar.github.io/neon-snakes/)

Neon Snakes is an offline-first browser game built with vanilla JavaScript and CSS. It has no runtime network dependencies: the game code, themes, and artwork load from the repository. Open the root `index.html` in a modern browser to play; it forwards to `src/index.html`. If your browser restricts local files, run the game with the development server:

```sh
npm install
npm start
```

For a production build, run `npm run build`. The project uses Parcel to bundle the game and its local assets. The score is saved with `localStorage`, with an in-memory fallback when browser storage is unavailable.

This is a customized learning remix of Patrick Gillespie's JavaScript Snake. The original MIT license and third-party notices are retained in the repository.

## How to play

- Choose Easy, Normal, or Hard, then pick one of the three themes.
- Steer with the arrow keys or WASD; use the on-screen arrows on phones and tablets. Press Space to pause.
- Easy and Normal wrap around the board edges. Hard has walls, three fruits, and one rival worm that pathfinds toward fruit.
- Collisions with the rival use length-based knockback: the longer snake pushes the shorter one up to three grid cells, while equal-length snakes bounce apart.
- Eat fruit to grow. The rival grows when it eats fruit, too.
- Biting your own tail ends the run in every mode.
- Your best score persists in this browser when local storage is enabled.
