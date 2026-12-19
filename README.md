# Online Chess

Two-player online chess in Python (pygame). `server.py` hosts the game, `client.py` is the player window; `board.py`, `piece.py` and `game.py` hold the board/piece/game logic.

## Run
```bash
pip install -r requirements.txt   # pygame
python server.py                  # terminal 1 - start the server first
python client.py                  # terminal 2 - player 1
python client.py                  # terminal 3 - player 2
```

Notes (2026-12-19): README/specs were empty (0 bytes) and have been converted into real documentation; `get_pip.py` and `__pycache__/` are kept as-is per Linn's instruction not to delete anything (`get_pip.py` is the standard pip bootstrap script and is not needed when pip is already installed). The game still needs pygame plus a running server+client pair, so it cannot run headless.
