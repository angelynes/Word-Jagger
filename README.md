# 🔤 Word Jagger

**A multiplayer word game you can play with friends in the browser. Shake the grid, find the words.**

### [▶ Play it here](https://word-jagger.netlify.app)

![Word Jagger home page](screenshots/home.png)

![A round of Word Jagger](screenshots/gameplay.png)

---

## Why I made it

I love playing the Boggle game on Netflix, but it doesn't work well for long-distance friendships. Everyone has to be watching the same screen, so friends in other places only get to play if someone screen-shares. It also isn't available in every country, so some of my friends couldn't play at all.

Word Jagger fixes that. Each person plays on their own phone or laptop, wherever they are, and all it takes to join is a 4-letter code.

## How it works

- **Start a room or join one.** Each game gets a 4-letter code. Friends can type it in or open the invite link, with no account needed.
- **Everyone gets the same grid and the same clock.** Swipe or tap across touching letters, including diagonals, to make words. On a computer you can also just type.
- **Scoring:** longer words score more, and a word nobody else found scores double.
- **Room settings:** 4×4, 5×5 or 6×6 grids, round length, difficulty, and an 18+ words setting (off, allowed, or bonus points).
- **After each round** you can see every player's words, the longest word on the grid, and the words nobody found. Tap any word to see where it was.
- **Solo practice** if you just want to play alone.

## Built with

HTML, CSS and JavaScript · Firebase Firestore (real-time game rooms) · Netlify (hosting)

I designed the game and its rules, built it with AI-assisted coding, and tested it by playing with friends.

## A few things I figured out along the way

- **Keeping players in sync:** each room is one Firestore document, with a document per player, so everyone sees the same grid, timer and scores live.
- **Fair, fun grids:** Easy mode uses friendlier letters and more vowels, and only keeps grids that have plenty of words in them.
- **Keeping the database safe without logins:** the Firestore rules only allow valid 4-letter room codes, cap the size of what each player can write, and lock everything else.

## Files

| File | What it's for |
|---|---|
| `index.html` | The whole game: layout, styles and game logic |
| `words.txt` | The main dictionary |
| `adult.txt` | 18+ words, only counted when a room turns that setting on |
| `firebase-config.js` | Public Firebase web settings (safe to share; the rules below control access) |
| `firestore.rules` | Database rules for game rooms and players |

---

Made by [Angelyne Susanto](https://github.com/angelynes) · [LinkedIn](https://www.linkedin.com/in/angelyne-susanto/)
