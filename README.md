# 🎮 Tic-Tac-Toe AI Using Minimax Algorithm

## 📌 Project Overview

The **Tic-Tac-Toe AI** is a Python-based game application that uses Artificial Intelligence to make intelligent decisions and compete against a human player.

The project implements the **Minimax Algorithm**, a popular decision-making algorithm used in Artificial Intelligence for two-player games.

Unlike a traditional computer opponent that makes random moves, this AI evaluates possible future game states and selects the best possible move to maximize its chances of winning or achieving a draw.

The project was developed as part of the **CodSoft Artificial Intelligence Internship – Task 2**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To develop an AI-based Tic-Tac-Toe game using Python.
- To understand the fundamentals of Artificial Intelligence.
- To implement the Minimax decision-making algorithm.
- To explore game trees and recursive algorithms.
- To develop an intelligent computer opponent.
- To understand how AI evaluates different possible outcomes before making decisions.

---

## ✨ Key Features

### 1. Human vs AI Gameplay
- Play Tic-Tac-Toe against an AI opponent.
- Take turns placing marks on a 3×3 game board.
- Compete against an intelligent computer player.

### 2. Intelligent AI Opponent
- Uses the Minimax Algorithm to evaluate possible moves.
- Considers different future game states.
- Selects moves based on the best possible outcome.
- Plays optimally when the algorithm is implemented correctly.

### 3. Game State Evaluation
- Checks whether a player has won.
- Identifies draw situations.
- Determines whether the game is still in progress.
- Evaluates possible winning and losing outcomes.

### 4. Interactive Game
- Displays the game board.
- Accepts player moves.
- Updates the board after every valid move.
- Displays the final result of the game.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Artificial Intelligence | Intelligent decision-making |
| Minimax Algorithm | Evaluating possible game moves |
| Recursion | Exploring future game states |
| Game Theory | Understanding optimal strategies |
| Conditional Statements | Implementing game rules |
| Lists and Arrays | Representing the game board |

---

## 🧠 Understanding the Minimax Algorithm

The **Minimax Algorithm** is a decision-making algorithm used in two-player, zero-sum games.

It helps an AI player select the best possible move by exploring different possible future game states.

In Tic-Tac-Toe:

- **MAX Player:** The AI tries to maximize its score.
- **MIN Player:** The opponent tries to minimize the AI's score.

The algorithm assumes that both players make optimal decisions.

### How Minimax Works

1. The AI examines the current game board.
2. It generates all possible legal moves.
3. It explores the game states resulting from those moves.
4. It evaluates terminal states using a scoring system.
5. It chooses the move that provides the best outcome.

### Example Scoring System

| Game Outcome | Score |
|---|---:|
| AI Wins | +10 |
| Opponent Wins | -10 |
| Draw | 0 |

The AI tries to select the move with the highest achievable score, assuming the opponent also plays optimally.

---

## 🔄 Minimax Algorithm Workflow

The general workflow is:

```text
          Start Game
              |
              v
       Display Game Board
              |
              v
        Human Player Move
              |
              v
       Check Game Status
              |
       +------+------+
       |             |
    Game Over      Continue
       |             |
       v             v
     Result     AI Evaluates Moves
                     |
                     v
              Minimax Algorithm
                     |
                     v
              Select Best Move
                     |
                     v
              Update Game Board
                     |
                     v
              Check Game Status
                     |
                     v
                Repeat
```

---

## 📂 Project Structure

```text
CODSOFT_TASKSNO-TASK2/
│
├── tic_tac_toe_ai.py.
│
├── How the AI works
│   The important part is the Minimax algorithm
│
├── RESULT
│
├── roject requirements covered
│
├── run
│
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `tic_tac_toe_ai.py.` | Python implementation of the Tic-Tac-Toe AI |
| `How the AI works...` | Explanation and flowchart of the Minimax algorithm |
| `RESULT` | Project execution results |
| `roject requirements covered` | Project requirements and implementation status |
| `run` | Instructions or script for running the project |
| `README.md` | Project documentation |

---

## 💻 Installation and Execution

### Prerequisites

Make sure Python 3 is installed on your computer.

### Step 1: Clone the Repository

```bash
git clone https://github.com/btech1517725-wq/CODSOFT_TASKSNO-TASK2.git
```

### Step 2: Navigate to the Project Directory

```bash
cd CODSOFT_TASKSNO-TASK2
```

### Step 3: Run the Python Program

If the actual filename is `tic_tac_toe_ai.py`:

```bash
python tic_tac_toe_ai.py
```

On some systems, use:

```bash
python3 tic_tac_toe_ai.py
```

**Note:** Check the exact filename in your repository before running the command. If the filename includes a trailing period, rename it to `tic_tac_toe_ai.py` for convenience.

---

## 📊 Expected Results

After successful execution:

- The Tic-Tac-Toe board is displayed.
- The human player can enter a move.
- The AI calculates its next move using Minimax.
- The board updates after each turn.
- The game identifies a win, loss, or draw.

When the AI uses standard Minimax with correct scoring and explores all possible game states, it should never lose against an optimal opponent.

---

## 📚 Learning Outcomes

Through this project, I explored:

- Fundamentals of Artificial Intelligence.
- Minimax decision-making algorithm.
- Recursive problem-solving.
- Game trees and state-space exploration.
- Two-player zero-sum games.
- Optimal decision-making strategies.
- Python programming and game development.
- Evaluation of possible future outcomes.

---

## 🚀 Future Improvements

The project can be enhanced with:

- Graphical User Interface using Tkinter or Pygame.
- Difficulty levels for different player experiences.
- Alpha-Beta Pruning to optimize Minimax.
- Improved user interface and game animations.
- Score tracking across multiple rounds.
- Support for larger board sizes.
- Additional AI game strategies.

---

## ⚠️ Disclaimer

This project is developed for educational purposes as part of the CodSoft AI Internship Task.

It demonstrates the use of Artificial Intelligence and the Minimax Algorithm in a simple two-player game. It is not intended to represent a general-purpose AI system.

---

## 👨‍💻 Author

**Raunak**

GitHub: https://github.com/btech1517725-wq

---

## ⭐ Acknowledgement

This project was developed as part of the CodSoft Artificial Intelligence Internship.

Working on this project provided practical experience in implementing AI decision-making algorithms and understanding how intelligent systems evaluate possible outcomes before selecting an action.
