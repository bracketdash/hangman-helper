# Hangman Helper

Suggests the best letter to guess next in a game of hangman, and the chance of every other letter.

1. Go here: https://bracketdash.github.io/hangman-helper/
2. Type the board as it looks: the letters showing, `?` (or `_`) for each blank, and spaces between words, such as `??E?E ??E?E`. Or tap **random puzzle** for a saying part way through a game.
3. Tap each letter you've guessed that missed, to cross it off. Letters on the board are taken care of for you.
4. The best guess is highlighted, and each letter still open shows its chance of being somewhere on the board.

**start over** empties the board and brings back every letter. The board and the letters crossed off are saved in your browser.

## Words

Words come from two lists: `all`, every word allowed (about 349,000, packed into `all.js` in this folder), and `common`, the 46,000 most used words, most used first, from AnnaGram, with word frequencies from [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords) (CC BY-SA 4.0), plus contractions such as DON'T.

## How it works

Under hangman's rules a guessed letter shows up everywhere it belongs, so a blank can't be a letter already on the board or one crossed off. For each word with blanks, every dictionary word that fits counts in proportion to how often it's used, with a little room left for a word that isn't in any list, such as a name. From that the helper works out each open letter's chance of being somewhere in the phrase. It suggests the likeliest letter, and between letters that are about as likely, the one whose answer would tell you most. Once only a few words fit, it plans ahead, picking the letter that leads to the fewest misses on average.

## Built with

[Playset](https://bracketdash.github.io/playset/) draws the page: its stylesheet, the help window and the light / dark / system switch. Its utils plugin saves the board and picks a random puzzle, and [AnnaGram](https://bracketdash.github.io/anna-gram/), a word library that plugs into Playset, brings the `common` list, the contractions and the word weights. All of it loads from jsDelivr, so the folder is just the page, `app.js` (the page's code), `solver.js` (the odds and the look-ahead), `puzzles.js` (the random puzzles), `all.js` (the `all` list, packed by AnnaGram) and `styles.css`. Open `index.html` straight from disk, or see it live.

Tests: `npm install`, then `npm test`. `tests/solver.test.js` checks reading the board, the word weights, which words fit, the odds, the look-ahead on a classic trap (eight words that differ in one letter), simulated games, and the random puzzles in `puzzles.js`. `tests/page.test.js` checks that `index.html` asks for the newest copy of each file. Run `npm run stamp` after changing one, so nobody's browser mixes the new page with an old file it had saved.
