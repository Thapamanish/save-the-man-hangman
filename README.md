# Save the Man · React Hangman

**Status** · Archived React learning project.

Guess a letter using the on-screen keyboard. Correct guesses reveal matching letters. The drawing and wrong-guess counter advance after a miss. You have six misses before the answer is revealed. Choose **Restart** for another word.

![The original Hangman interface showing one revealed letter, the on-screen keyboard, and the Restart button](docs/gameplay.jpg)

[Hangman.js](src/Hangman.js) manages the round state and [words.js](src/words.js) supplies random words.

## Build the preserved version

The original React build passed on Node.js 16.20.2 with its checked-in lockfile. The screenshot is from that build after a letter guess.

```sh
npm ci
npm run build
```

The build is written to `build/`.
