# Save the Man

A Hangman-style word guessing game built to practice React. The project uses a class component to track game state and an on-screen keyboard to accept guesses.

## How to play

Click a letter to guess it. Correct guesses reveal matching letters. A wrong guess updates the drawing and the wrong-guess counter. Reveal the whole word to win, or see the answer after six wrong guesses. Choose **Restart** to play with a new word.

The [game component](src/Hangman.js) handles guesses and rounds, and [the word list](src/words.js) supplies random words.

## Historical local setup

The original React 16 project used `npm install` followed by `npm start`. The build and browser gameplay have not been retested on current Node.js.
