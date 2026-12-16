# tictactoe
A simple tic-tac toe game for learning [C].

The GUI will be added later, I just wanted to get the logic down.

## Build and run

```sh
gcc tic.c -o tic && ./tic
```

Two players take turns (X first). The board is numbered 1-9, left to right, top to bottom:

```
1 | 2 | 3
4 | 5 | 6
7 | 8 | 9
```

Enter the number of the square you want. Input that is not a number from 1 to 9 is rejected and you are asked again (your turn is kept). Choosing an occupied square forfeits your turn. The game ends on a win or a full board.
