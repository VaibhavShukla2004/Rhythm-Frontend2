# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

# Pages

1. `/register` page
2. `/login` page
3. `/homepage` - profile / create / join
4. `/room` - a list of all the players (should show host), instructions on how to play, setting maximum choosing and maximum guessing time, copy and display code, for the host - start game
5. `/choosingSongPage` - select song and artist name, a pop-up showing state of other players
6. `/choosingHintPage` - select playerHint, pop-up
7. `/standbyPage` - list of players (and their states, guessed / guessing / chooser / waiting), empty block for AILyrics (center)
8. `/guessing` page - form for guessedArtist, guessedTitle, the AI lyrics (similar to standby page), submit button
9. `/guessed` page - guessedArtist, guessedSong, states of other players (similar to standby), AILyrics in block
10. `/failed` page - generation failed text (upper), retry turn button (lower), skip turn button (lower)
11. `/score-page` - score-card, ranking, finish-game button (bottom)

> **Note:** Go back to the homepage after finish-game.