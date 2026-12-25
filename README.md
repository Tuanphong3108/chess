# Chess — Phong VN

Responsive browser chess game. White is the player; Black uses Gemini when configured and a local alpha-beta fallback otherwise.

## Run
Open `index.html` through a local static server (recommended) or deploy with GitHub Pages. The app loads chess.js from jsDelivr and Google Fonts, so internet access is needed.

## Gemini setup
1. Create a key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Open AI settings in the game, paste the key, and apply.
3. Choose a model available to your API project.

The key is stored only in the current tab's sessionStorage and is not committed to this repository. This browser-only integration is for local testing: users can inspect client-side keys. Before public deployment, move Gemini requests behind a server-side proxy and store the key in a server environment variable.

Gemini is asked for one legal UCI move and a short strategic explanation. The app validates the move against the current legal move list. If Gemini fails or returns an invalid move, the local engine takes over.

## Current scope
- Standard rules through chess.js: castling, en passant, promotion and game-ending conditions.
- White player vs Black AI.
- Gemini strategic move selection with legal-move validation.
- Local alpha-beta fallback engine.
- Move history, undo, board flip, hint, resign and PGN copy.
- Responsive Material 3-inspired interface, Google Sans Flex, Material Symbols Rounded, reduced-motion support.

This is the first playable foundation, not a production-strength chess engine.