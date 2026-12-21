# DeepBoardGO User Guide

## 01 Getting started
Enter the game room to play both sides, face an AI opponent or review a saved game.

- **Game Room** — Choose this from the main menu. After the greeting, click an intersection to play. If editing is off, use the edit button at the upper left.
- **Left click or Space / A** — During the greeting, press once to reveal the text and again to skip
- **Game** — AI Game · Free Style Game · AI vs AI · Open SGF
- **System** — Show Controls Help

## 02 Mouse & Keyboard
Use the mouse on the board. Camera locks in settings limit rotation.

- **Left click** — Play a stone or use the selected editing tool
- **Left mouse drag** — Orbit / rotate view
- **Right mouse drag** — Pan across the board
- **Scroll wheel** — Zoom in or out
- **← →** — Previous / next move in free play
- **Space** — Next move in free play · Pause or resume AI vs AI
- **Esc** — Close the current panel or open Advanced Settings

## 03 Controller · Steam Deck
On Steam Deck use L1/R1 for LB/RB and L2/R2 for LT/RT. In the default gamepad layout, A places a stone.

- **D-pad / Left stick** — Move the cursor or menu focus
- **A** — Show the cursor, play a stone or confirm
- **B** — Hide the cursor, cancel or go back
- **X** — Open or exit the bottom menu
- **↑ ↓** — Choose a submenu item, press A to use it or B to go back one level.
- **LB RB** — Switch menu groups or tabs
- **Y** — Game Info
- **Menu** — Advanced Settings (ESC)
- **View** — Show the return-to-menu prompt. Press again to cancel.
- **Adjust values** — A to edit, arrows to adjust, A to apply, B to undo
- **Right stick** — Tilt up or down. Unlock horizontal rotation to orbit left or right.
- **LT RT** — Zoom out / in
- **R3 · Press right stick** — Recenter and restore the default view
- **L3 · Press left stick** — In free play, tap to toggle editing or hold for 0.5 s to choose a tool.
- **Controls Help** — LB/RB switch tabs · ↑ ↓ scroll · A or B close
- **Steam Deck** — With a mouse layout you can use the right trackpad as a pointer and R2 as a click if mapped. Touch controls depend on your Steam layout.
- **macOS** — When launched through Steam, the game may not detect a wired PDP Xbox controller. Mouse and keyboard remain available.

## 04 AI Game
Game → AI Game → Board Size · Rule Set · Komi · AI Plays

- **Style** — Human-like / AI — Choose a style first, then a rank. Try a higher kyu number for an easier game.
- **Handicap Stones** — Black starts with extra stones in a handicap game. Check komi before starting.
- **Undo** — Allow undo · Enable before starting.
- **Pass** — Two consecutive passes lead to scoring. Review the position before confirming.
- **Resign** — Confirm to end the game immediately.

## 05 AI vs AI
Game → AI vs AI — Choose each side’s style and strength independently. These shortcuts apply while watching the board.

- **Min interval (s) / Max interval (s)** — Set the pace in seconds. Even without a minimum, moves are spaced at least 0.5 seconds apart.
- **A** — Pause or resume play
- **RB** — While paused, play one move and stay paused
- **B** — Show or hide stone dialogue
- **Hold Y for 0.5 s** — Show or hide live estimates
- **Live estimate** — Winrate / point lead

## 06 AI Analysis
In free play, select Analyze with a game record open. Analysis closes editing and the game tree. Turn on Move Suggestion to explore alternatives without changing the record.

- **Hold Y for 0.5 s** — With moves in free play, open or start analysis. Tap for game info.
- **Winrate / point lead** — The graph previews Black’s win rate and point lead. A negative lead favors White.
- **↑ ↓** — ↑ ↓ select a control, A confirm. B returns to the board. Select × and press A to close.
- **← →** — On the graph, preview a move with ← → and press A to jump. LB/RB step immediately.
- **Move Suggestion** — Hover over a suggested point to preview the variation (PV).
- **Hold left click for 3 seconds** — Hold on a suggested point to extend the variation. Release when calculation starts.
- **↓** — Enable Move Suggestion and press ↓ to enter the list. Once calculation begins, release A and stay on the move.
- **A** — ↑ ↓ Select a suggestion to loop its variation. Hold A for 3 seconds to request more moves.

## 07 Free play · Review and editing
In free play, use the edit button at the upper left. Select a tool, then an intersection. Closing editing also closes the tree.

- **Board Annotation** — Alternate · Triangle · Square · Circle · Letters in sequence · Numbers in sequence · Erase
- **LB RB** — Free play: previous / next move. Hold to speed up.
- **L3 · Press left stick** — In free play, tap to toggle editing or hold for 0.5 s to choose a tool.
- **Editing tools** — A selects a tool. RB opens the game tree. LB returns to tools.
- **Game tree** — ← → moves · ↑ ↓ variations · A jump · B return to board

## 08 SGF
Export your current game before loading another. The system file picker may require a mouse or keyboard.

- **Game → Open SGF** — Select an .sgf file, check Game Info and confirm. Reopen analysis if needed.
- **Game → Export SGF** — The suggested file name includes the board size and date.
- **← →** — Previous / next move in free play

## 09 Advanced Board Settings
Esc / Menu → Advanced Board Settings

- **Board Set** — Wood Type · Stone Set · Bowl Style · Board Wear
- **Camera** — Top · Angle · Low · Lock Horizontal Rotation
- **System** — Retro Graphics Mode · Fullscreen
- **AI Opponent** — Disable AI opponent dialogue
- **AI Opponent → KataGo model** — B18 · Lightweight (recommended) / B28 · Full. Applies to games and analysis the next time the engine starts.
- **Controller** — Cursor speed · Show controller hints · Controller Vibration
