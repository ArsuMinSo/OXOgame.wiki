## Navigation
- [[Home](./Tic‐Tac‐Toe-with-AI-(Minimax))]
- [[Gameplay Instructions](./Gameplay-Instructions)]
- [[AI and Minimax](./AI-and-Minimax)]
- [[API Reference](./API-Reference)]

---

#### How to Play
This is a classic 3×3 Tic-Tac-Toe game. The game is played on a 3x3 board. Two players take turns placing their symbols ("X" and "O") into empty cells.

- The human player is assigned "O".
- The AI player is assigned "X".
- The game starts with the human player's move.
- A player wins by aligning three of their symbols in a row, column, or diagonal.
- The game ends in a draw if all cells are filled without a winner.

---

#### Controls
During your turn:
- Input a number between 1 and 9 to indicate your move.
- The numbers map to the board as follows:

```
1 | 2 | 3
---------
4 | 5 | 6
---------
7 | 8 | 9
```

Invalid or occupied moves will prompt a retry.