# Santorini (console game in C)

A two-player strategy game for the terminal, modelled on the Santorini board game: move your builders around a 5x5
board, build towers, and be the first to climb to the third level.

## How to play

1. Press Enter on the start screen. Each player enters a name and picks a colour (Blue, White or Gray).
2. The players place their workers in turn, two each, by typing `X Y` coordinates (1 to 5).
3. On your turn, choose a worker, **move** it to a free neighbouring square (it can climb at most one level and
   never onto a dome), then **build** one level on a free square next to it. Building on a level-3 square puts a
   dome on it.
4. Before you move and before you build, the board highlights in green the squares you can choose.
5. **You win** when one of your workers stands on level 3, or when your opponent can no longer move either worker.

God powers (each is offered once and is optional):

- **Zeus** (player 1): build one level under your own worker. It cannot lift a worker from level 2 to level 3.
- **Cronus** (player 2): win as soon as there are five or more domes on the board.

```mermaid
flowchart TD
    A[Start: names and colours] --> B[Place the workers in turn]
    B --> T{Can the player move?}
    T -- no --> O([The opponent wins])
    T -- yes --> M[Move: up at most one level, never onto a dome]
    M --> BU[Build next to the worker; on level 3 it becomes a dome]
    BU --> P[Zeus or Cronus, if chosen]
    P --> W{Worker on level 3, or Cronus with five domes?}
    W -- yes --> WIN([Winner])
    W -- no --> T
```

## Build and run

You need a C compiler. The board uses ANSI colours, so use a terminal that shows them (Windows Terminal, Linux,
macOS).

```bash
cd "Santorini Board Game"
gcc Santorini.c -o santorini
./santorini
```
