# Tic-Tac-Toe — Java Swing Prototype

## Project retrospective

**Problem.** A board game needs a clear grid and correct game state.

**Engineering decision & trade-off.** Start a Swing grid with stubs for turn and win checks.

**What changed / evidence.** The source initializes window/panels but these methods are empty. A playable game is not verified. See [project source](TicTacToe/src/TicTacToe.java).

**What I would do differently today.** Implement pure board-state logic, test wins/draws/illegal moves, then connect UI.

