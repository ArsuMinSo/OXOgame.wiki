## API Reference

This page provides detailed documentation for the classes and methods available in the Tic-Tac-Toe game. It is organized by class, with method descriptions and parameter details.

---

## Navigation
- [[Home](./Tic‐Tac‐Toe-with-AI-(Minimax))]
- [[Gameplay Instructions](./Gameplay-Instructions)]
- [[AI and Minimax](./AI-and-Minimax)]
- [[API Reference](./API-Reference)]

---

### **Classes**

---

#### **Board**
Represents the Tic-Tac-Toe board and provides methods for handling game logic.

##### **Methods**

<details> <summary><code><b>__init__(self) -> None</b></code></summary>

```python
def __init__(self) -> None:
    self.board: list[list[str]] = [
        ["-" for _ in range(3)]
        for _ in range(3)
    ]
```

</details>
  
  - Initializes the board as a 3x3 grid filled with "-".



<details> <summary><code><b>print_board(self) -> None</b></code></summary>

```python
def print_board(self) -> None:
    for row in range(3):
        for col in range(3):
            if self.board[row][col] in "XO":
                print(self.board[row][col])
            else:
                print(row * 3 + col + 1, end=" ")
        print("")
```

</details>

  - Prints the current state of the board, with numbered positions for empty cells.



<details> <summary><code><b>is_full(self) -> bool</b></code></summary>

```python
def is_full(self) -> bool:
    return all(cell in "XO" for row in self.board for cell in row)
```

</details>
  
  - Checks if the board is full (i.e., no empty spaces left).
  - **Returns**: `True` if the board is full, `False` otherwise.




<details> <summary><code><b>is_winner(self, symbol: str) -> bool</b></code></summary>

```python
def is_winner(self, symbol: str) -> bool:
    for i in range(3):
        if all(self.board[i][j] == symbol for j in range(3)) or \
           all(self.board[j][i] == symbol for j in range(3)):
            return True
    return (
        all(self.board[i][i] == symbol for i in range(3)) or
        all(self.board[i][2 - i] == symbol for i in range(3))
    )
```

</details>
  
  - Checks if a given player (symbol 'X' or 'O') has won the game.
  - **Parameters**:
    - `symbol`: The player's symbol ('X' or 'O').
  - **Returns**: `True` if the player has won, `False` otherwise.




<details> <summary><code><b>available_moves(self) -> list[tuple[int, int]]</b></code></summary>

```python
def available_moves(self) -> list[tuple[int, int]]:
    available = []
    for row in range(3):
        for col in range(3):
            if self.board[row][col] == "-":
                available.append((row, col))
    return available
```

</details>
  
  - Returns a list of available moves on the board.
  - **Returns**: List of tuples representing available (row, column) positions.




<details> <summary><code><b>make_move(self, row: int, col: int, symbol: str) -> bool</b></code></summary>

```python
def make_move(self, row: int, col: int, symbol: str) -> bool:
    if self.board[row][col] == "-":
        self.board[row][col] = symbol
        return True
    return False
```

</details>
  
  - Places a move on the board at the specified position.
  - **Parameters**:
    - `row`: Row index (0-2).
    - `col`: Column index (0-2).
    - `symbol`: The player's symbol ('X' or 'O').
  - **Returns**: `True` if the move was successful, `False` otherwise.




<details> <summary><code><b>undo_move(self, row: int, col: int) -> None</b></code></summary>

```python
def undo_move(self, row: int, col: int) -> None:
    self.board[row][col] = "-"
```

</details>
  
  - Reverts a move at the given position.
  - **Parameters**:
    - `row`: Row index (0-2).
    - `col`: Column index (0-2).

---

#### **`Player`**

Represents a human player in the Tic-Tac-Toe game.

##### **Methods**

<details> <summary><code><b>__init__(self, symbol: str) -> None</b></code></summary>

```python
def __init__(self, symbol: str) -> None:
    self.symbol: str = symbol
```

</details>
  
  - Initializes the player with the given symbol ('X' or 'O').
  - **Parameters**:
    - `symbol`: The player's symbol.




<details> <summary><code><b>get_move(self, board: Board) -> tuple[int, int]</b></code></summary>

```python
def get_move(self, board: Board) -> tuple[int, int]:
    while True:
        try:
            move = int(input("Enter a number between 1 and 9: ")) - 1
            row, col = move // 3, move % 3
            if (row, col) in board.available_moves():
                return row, col
            print("Invalid move, try again.")
        except ValueError:
            print("Enter a number between 1 and 9.")
```

</details>
  
  - Prompts the player to enter a move (1-9) corresponding to the available cells.
  - **Parameters**:
    - `board`: The game board instance.
  - **Returns**: A tuple (row, column) representing the player's move.

---

#### **`AIPlayer`**

Represents an AI player using the minimax algorithm to decide the best move.

##### **Methods**

<details> <summary><code><b>__init__(self, symbol: str) -> None</b></code></summary>

```python
def __init__(self, symbol: str) -> None:
    super().__init__(symbol)
```

</details>
  
  - Initializes the AI player with the given symbol ('X' or 'O') and uses the minimax algorithm for decision-making.
  - **Parameters**:
    - `symbol`: The player's symbol.




<details> <summary><code><b>minimax(self, board: Board, depth: int, is_maximizing: bool) -> int</b></code></summary>

```python
def minimax(self, board: Board, depth: int, is_maximizing: bool) -> int:
    opponent = "O" if self.symbol == "X" else "X"
    if board.is_winner(self.symbol):
        return 1
    elif board.is_winner(opponent):
        return -1
    elif board.is_full():
        return 0

    if is_maximizing:
        best_score = -float("inf")
        for row, col in board.available_moves():
            board.make_move(row, col, self.symbol)
            score = self.minimax(board, depth + 1, False)
            board.undo_move(row, col)
            best_score = max(score, best_score)
        return best_score
    else:
        best_score = float("inf")
        for row, col in board.available_moves():
            board.make_move(row, col, opponent)
            score = self.minimax(board, depth + 1, True)
            board.undo_move(row, col)
            best_score = min(score, best_score)
        return best_score
```

</details>
  
  - Implements the minimax algorithm to determine the best move for the AI.
  - **Parameters**:
    - `board`: The game board instance.
    - `depth`: The current depth of recursion.
    - `is_maximizing`: Boolean indicating whether to maximize or minimize the score.
  - **Returns**: The score for the current state (1 for win, -1 for loss, 0 for draw).




<details> <summary><code><b>get_move(self, board: Board) -> tuple[int, int]</b></code></summary>

```python
def get_move(self, board: Board) -> tuple[int, int]:
    best_score = -float("inf")
    best_move = None
    for row, col in board.available_moves():
        board.make_move(row, col, self.symbol)
        score = self.minimax(board, 0, False)
        board.undo_move(row, col)
        if score > best_score:
            best_score = score
            best_move = (row, col)
    return best_move
```

</details>
  
  - Determines the best move for the AI player using the minimax algorithm.
  - **Parameters**:
    - `board`: The game board instance.
  - **Returns**: A tuple (row, column) representing the best move.

---

#### **`Game`**

Manages the flow of the Tic-Tac-Toe game.

##### **Methods**


<details> <summary><code><b>__init__(self) -> None</b></code></summary>

```python
def __init__(self) -> None:
    self.board = Board()
    self.player = Player("X")
    self.ai = AIPlayer("O")
```

</details>
  
  - Initializes the game with a board, human player, and AI player.




<details> <summary><code><b>play(self) -> None</b></code></summary>

```python
def play(self) -> None:
    current_player = self.player
    while True:
        self.board.print_board()
        if current_player == self.player:
            row, col = self.player.get_move(self.board)
        else:
            row, col = self.ai.get_move(self.board)
        self.board.make_move(row, col, current_player.symbol)
        if self.board.is_winner(current_player.symbol):
            self.board.print_board()
            print(f"{current_player.symbol} wins!")
            break
        elif self.board.is_full():
            self.board.print_board()
            print("It's a draw!")
            break
        current_player = self.ai if current_player == self.player else self.player
```

</details>
  
  - Runs the game loop, alternating between the human player and the AI, until there is a winner or a draw.

---

### **Example Usage**

```python
# Initialize a game with a board, human player, and AI
game = Game()

# Play the game
game.play()
```