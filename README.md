# Dots & Boxes — AI Challenge

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-rendering-FFB13B?logo=svg&logoColor=black)

**CSE366 (Artificial Intelligence) lab project · Group 9 · East West University**

A browser game in which you play the classic **Dots & Boxes** against an AI opponent driven by
**Minimax search with Alpha-Beta pruning**. The board is drawn live with SVG, and the AI shows its
search statistics (depth, nodes evaluated, branches pruned) after every move.

![Gameplay screenshot](docs/screenshot.png)

## Play

No installation or build step is needed. Everything is in one self-contained HTML file.

```bash
git clone https://github.com/zi-uday/dots-and-boxes-ai-game.git
cd dots-and-boxes-ai-game
```

Then open `index.html` in any modern browser.

The original Colab/Jupyter version is in [`notebook/dots_and_boxes_ai.ipynb`](notebook/dots_and_boxes_ai.ipynb).
It renders the same game inside the notebook with `IPython.display.HTML`.

## Rules

Players take turns drawing a line between two adjacent dots. Whoever draws the fourth side of a
box captures it and moves again. When every line has been drawn, the player with more boxes wins.

## Features

- **Human vs AI**: your lines are blue and the AI's are red
- **Three difficulty levels** and board sizes from **4×4 to 6×6** dots
- **AI Demo** mode: the AI makes a move for you so you can watch the algorithm play
- **AI transparency panel**: live search depth, nodes evaluated and branches pruned
- Hover preview and wide invisible hit areas for precise clicking

## How the AI decides

`findAIMove()` uses a priority ladder:

1. **Take a free box.** If any move completes a box, it plays the move that captures the most.
2. **Easy:** picks among reasonably ordered moves while still avoiding obviously bad ones.
3. **Medium / Hard:** runs **Minimax with Alpha-Beta pruning**. A capture keeps the same player's
   turn inside the search tree, which models the "go again" rule correctly.

**Evaluation function:**

```js
value  = (aiScore - humanScore) * 100;   // real score gap
value += dangerousBoxes * 2;             // boxes with 3 sides drawn
value += safeBoxes * 0.05;               // boxes with ≤ 1 side drawn
```

**Search depth** (`getDepth()`) is matched to the board size so the game stays responsive:

| Difficulty | Board ≤ 5×5 | Board 6×6 |
|---|:---:|:---:|
| Easy | 1 | 0 |
| Medium | 2 | 1 |
| Hard | 3 | 2 |

## Implementation

| Part | Approach |
|---|---|
| Board state | 2-D arrays for horizontal/vertical lines, line owners and box owners |
| Rendering | `renderBoard()` rebuilds the SVG from state after every move |
| Move handling | `playMove()` marks the line and checks the one or two boxes it touches |
| AI | `findAIMove()`, `minimax()`, `evaluate()`, `getDepth()` |
| Stack | HTML5, CSS3, SVG, vanilla JavaScript, no frameworks or dependencies |

## Project structure

```
dots-and-boxes-ai-game/
├── index.html                                  the complete game (open in a browser)
├── notebook/dots_and_boxes_ai.ipynb            Colab/Jupyter version
└── docs/
    ├── Dots_and_Boxes_AI_Presentation.pptx     project presentation
    └── screenshot.png
```

## Team — Group 9

| Name | ID |
|---|---|
| Chayan Das | 2023-2-60-167 |
| Md. Zahidul Islam Uday | 2023-2-60-007 |
| Jannatul Afnan Afrin | 2023-2-60-008 |
