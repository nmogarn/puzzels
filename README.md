# Picture Puzzle

A small browser based jigsaw puzzle game using the two pictures included in this folder. Choose a picture and puzzle size, move the image pieces into place, and submit the board to check your solution.

## Run the game

No install or build step is required.

1. Open `index.html` in a current desktop or mobile browser.
2. Choose the **Scarlet macaw** or **Red panda** picture.
3. Choose **20 pieces** or **50 pieces**.
4. Select **New puzzle** to start. **Shuffle again** starts a fresh shuffled puzzle with the current selections.

Keep the image files in this folder next to `index.html`:

- `closeup-scarlet-macaw-from-side-view-scarlet-macaw-closeup-head.jpg`
- `beautiful-endangered-red-panda-green-tree.jpg`

## How to play

- Click a piece, then click an empty board space to move it there.
- Select a piece already on the board, then click an empty tray space to return it to the pieces area.
- Select one piece and then another piece to swap their positions. This works between the board and tray as well as within either area.
- On desktop, drag and drop pieces between spaces. Clicking also works on touch screens.
- The board counter shows how many pieces are in the correct position and how many are on the board.
- Select **Submit puzzle** to check the arrangement. An incomplete message explains whether pieces are still in the tray or in the wrong positions. A winner message appears when every piece is on the board in its correct position.
- Click the small reference picture to open a larger view. Close it with the **×** button, by clicking outside the picture, or by pressing **Escape**.

## Technologies

- **HTML5** provides the page structure, controls, and accessible dialog markup.
- **CSS3** provides the responsive layout, piece image cropping, and large reference image overlay.
- **Vanilla JavaScript (ES6+)** handles puzzle setup, random shuffling, piece movement and swaps, drag and drop, progress, and solution checking.
- **JPEG images** provide the puzzle artwork.

The game uses no external libraries, frameworks, services, or build tools. The image pieces are displayed as cropped regions of the selected local image.

## Project files

```text
games/puzzels/
├── index.html
├── README.md
├── closeup-scarlet-macaw-from-side-view-scarlet-macaw-closeup-head.jpg
└── beautiful-endangered-red-panda-green-tree.jpg
```
