## Navigation
- [[Home](./Tic‐Tac‐Toe-with-AI-(Minimax))]
- [[Gameplay Instructions](./Gameplay-Instructions)]
- [[AI and Minimax](./AI-and-Minimax)]
- [[API Reference](./API-Reference)]

---

#### Overview
The AI player uses the **Minimax algorithm**, a decision rule used for minimizing the possible loss while maximizing the potential gain.

---

#### How It Works
- The AI simulates all possible moves and their outcomes.
- It assigns scores based on:
  - Win: +1
  - Draw: 0
  - Loss: -1
- It chooses the move with the best outcome assuming the opponent also plays optimally.

---

#### Why It’s Effective
Tic-Tac-Toe is a game with a small and complete decision tree. Minimax guarantees optimal play and cannot be defeated—only tied at best.