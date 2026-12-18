# Black Hole Patience Search

A solution checker and depth-first-search solver for the Black Hole patience (solitaire) game, plus the "Worm Hole" variant.

## 🎓 About

CS3105 (Artificial Intelligence) Practical 1, University of St Andrews, 2021. Solo project. The assignment is in [`guidelines/CS3105-AI-P1-BlackHole.pdf`](./guidelines/CS3105-AI-P1-BlackHole.pdf) and the write-up is [`report/CS3105 Report - P1.pdf`](./report/CS3105%20Report%20-%20P1.pdf).

## 🃏 The game

The Ace of Spades sits in the middle as the "black hole". The other cards are dealt into fans (piles) of three. Only the top card of each pile can be played, and it goes onto the hole if its rank is one above or one below the current hole card, with ranks wrapping between Ace and King and suits ignored. The aim is to play every card. In **Worm Hole**, one extra rule adds a single-card "wormhole" slot that can temporarily hold a pile's top card.

## ⚙️ What it does

* **Check**: replays a list of moves (`pile card` pairs) on a copy of the layout and reports `true` if the game ends cleared (extra moves after that are ignored).
* **Solve**: depth-first search for a winning move list, printing `1` followed by the moves, or `0` if there is none.
* **Worm Hole** versions of both.
* **Generate**: random layouts from a seed (starter code, with configurable cards, ranks, suits and piles).

## 🧠 How it works

* A `Game` interface (`BHGame`, `WHGame`) exposes `play`, `possibleMoves`, `gameOver` and `copy`, so a single `depthfirstsearch` works for both variants.
* Both games extend `BHLayout` (the starter-code layout class), so the Worm Hole rules are kept separate from Black Hole.
* The search is iterative, using a stack of `DFSState` objects (a game plus the moves that led to it). A recursive version (`depthfirstsearchrec`) is also in `BHMain`.
* `Move` stores a pile and a card.

## 🏗️ Run it

Needs a JDK.

```bash
cd src
./build.sh                                  # javac *.java
java BHMain GEN <seed> [numcards=51] [numranks=13] [numsuits=4] [numpiles=17] > layout.txt
java BHMain SOLVE layout.txt                # prints "1 <pile card> ..." or "0"
java BHMain CHECK layout.txt solution.txt   # prints true/false
java BHMain SOLVEWORM layout.txt
java BHMain CHECKWORM layout.txt solution.txt
```

`solution.txt` is the list of `pile card` pairs, so drop the leading `1` from `SOLVE` output before checking. A `-` as a file name reads from standard input. For example, `java BHMain GEN 1`, `SOLVE` and `CHECK` on the result prints `true`.

## 📊 Results

The report lists the course's `stacscheck` run: the checker and Worm Hole tests pass, and Part 2 passes apart from two of the hardest 51-card layouts (seeds 51 and 951 with 51 cards, 13 ranks, 4 suits, 17 piles), which hit the 60 second timeout (plain DFS can be slow on hard layouts).
