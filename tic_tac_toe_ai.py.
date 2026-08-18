import math

# Board positions:
# 0 | 1 | 2
# ---------
# 3 | 4 | 5
# ---------
# 6 | 7 | 8

board = [" " for _ in range(9)]

HUMAN = "X"
AI = "O"


# -----------------------------
# Display the board
# -----------------------------

def print_board():
    print()
    print(f" {board[0]} | {board[1]} | {board[2]} ")
    print("---+---+---")
    print(f" {board[3]} | {board[4]} | {board[5]} ")
    print("---+---+---")
    print(f" {board[6]} | {board[7]} | {board[8]} ")
    print()


# -----------------------------
# Check for winner
# -----------------------------

def check_winner(player):

    winning_combinations = [
        (0, 1, 2),
        (3, 4, 5),
        (6, 7, 8),
        (0, 3, 6),
        (1, 4, 7),
        (2, 5, 8),
        (0, 4, 8),
        (2, 4, 6)
    ]

    for combination in winning_combinations:

        if all(board[i] == player for i in combination):
            return True

    return False


# -----------------------------
# Check whether board is full
# -----------------------------

def is_board_full():

    return " " not in board


# -----------------------------
# Minimax with Alpha-Beta Pruning
# -----------------------------

def minimax(depth, is_maximizing, alpha, beta):

    # AI wins
    if check_winner(AI):
        return 10 - depth

    # Human wins
    if check_winner(HUMAN):
        return depth - 10

    # Draw
    if is_board_full():
        return 0

    # AI's turn
    if is_maximizing:

        best_score = -math.inf

        for i in range(9):

            if board[i] == " ":

                board[i] = AI

                score = minimax(
                    depth + 1,
                    False,
                    alpha,
                    beta
                )

                board[i] = " "

                best_score = max(
                    best_score,
                    score
                )

                alpha = max(
                    alpha,
                    best_score
                )

                # Alpha-Beta pruning
                if beta <= alpha:
                    break

        return best_score

    # Human's turn
    else:

        best_score = math.inf

        for i in range(9):

            if board[i] == " ":

                board[i] = HUMAN

                score = minimax(
                    depth + 1,
                    True,
                    alpha,
                    beta
                )

                board[i] = " "

                best_score = min(
                    best_score,
                    score
                )

                beta = min(
                    beta,
                    best_score
                )

                # Alpha-Beta pruning
                if beta <= alpha:
                    break

        return best_score


# -----------------------------
# Find the AI's best move
# -----------------------------

def get_best_move():

    best_score = -math.inf
    best_move = None

    for i in range(9):

        if board[i] == " ":

            board[i] = AI

            score = minimax(
                0,
                False,
                -math.inf,
                math.inf
            )

            board[i] = " "

            if score > best_score:

                best_score = score
                best_move = i

    return best_move


# -----------------------------
# Human player's move
# -----------------------------

def human_move():

    while True:

        try:

            move = int(
                input(
                    "Enter your position (1-9): "
                )
            ) - 1

            if move < 0 or move > 8:

                print(
                    "Please enter a number "
                    "between 1 and 9."
                )

            elif board[move] != " ":

                print(
                    "That position is already occupied."
                )

            else:

                board[move] = HUMAN
                break

        except ValueError:

            print(
                "Please enter a valid number."
            )


# -----------------------------
# Main Game
# -----------------------------

def play_game():

    print(
        "\n=============================="
    )

    print(
        "      TIC-TAC-TOE AI"
    )

    print(
        "=============================="
    )

    print(
        "\nYou are X."
    )

    print(
        "AI is O."
    )

    print(
        "\nBoard positions:"
    )

    print(
        " 1 | 2 | 3 "
    )

    print(
        "---+---+---"
    )

    print(
        " 4 | 5 | 6 "
    )

    print(
        "---+---+---"
    )

    print(
        " 7 | 8 | 9 "
    )

    print()

    while True:

        # Human turn
        human_move()

        print_board()

        if check_winner(HUMAN):

            print(
                "🎉 Congratulations! "
                "You won!"
            )

            break

        if is_board_full():

            print(
                "🤝 It's a draw!"
            )

            break

        # AI turn
        print(
            "AI is thinking..."
        )

        ai_move = get_best_move()

        board[ai_move] = AI

        print_board()

        if check_winner(AI):

            print(
                "🤖 AI wins!"
            )

            break

        if is_board_full():

            print(
                "🤝 It's a draw!"
            )

            break


# -----------------------------
# Start the game
# -----------------------------

if __name__ == "__main__":

    play_game()
