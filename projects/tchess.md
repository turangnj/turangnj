# TCHESS

TCHESS is a Windows prototype for analyzing chess positions in Azerbaijani. It pairs a compact desktop interface with a Python worker that accepts board positions in FEN, a standard text representation for chess positions.

## Implementation

The Tauri interface sends requests to a Python analysis process using newline-delimited JSON. This keeps chess engine integration separate from the desktop interface. The worker connects to Stockfish through UCI and returns suggested moves in chess notation.

Board recognition is experimental. Stockfish is installed separately, and the Maia option currently uses a deterministic test provider.

**Stack** · Tauri, TypeScript, Rust, Python, Stockfish UCI

[Source code and setup](https://github.com/turangnj/tchess)
