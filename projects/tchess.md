# TCHESS

TCHESS is a Windows prototype for analyzing chess positions in Azerbaijani. A user can set up a position on a local board or import a FEN position or PGN game.

## Implementation

The Tauri interface sends requests to a Python analysis process using newline-delimited JSON. This keeps chess engine integration separate from the desktop interface. Stockfish is configured through UCI, and the code also includes a configurable Maia model path.

The prototype focuses on local position analysis. Stockfish and Maia resources are installed separately, and browser-board recognition is incomplete.

**Stack** · Tauri, TypeScript, Rust, Python, Stockfish UCI
