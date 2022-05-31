This is the wiki for OWOP Chess, a bot built by Lapis#7110 on Discord.

**To use this bot, you need a basic understanding of the rules of chess!**
If you don't know them, I recommend reading through this guide: https://www.chess.com/learn-how-to-play-chess

## Basic Usage
- "Pressing" and "clicking" is done by placing any colored pixel. The OWOP cursor tool is recommended.
1. There are 2 join buttons: one on top for black, and one on the bottom for white. If they have green corners, anyone can press them to join.
2. Once someone joins, the button will get a red outline.
3. Once two players join (or the same person joins both colors) the game will begin.
4. To make a move, first click one of your pieces, for example one of the center pawns. Next, click the destination square (valid ones have a green or red dot in the middle of them)
5. If you want to quit, press the "Quit" button on the top left.

## Slightly more advanced usage
- Colored corners indicate who can use something
  - `Red`: Nobody can use it
  - `Yellow`: Some people can use it (probably the people in the game)
  - `Green`: Anyone can use it
- When someone joins a game, their ID will appear adjacent to their join button in blue. Only that player will be able to make moves for that side.
- The Status text above the board indicates the current game status. Below that, if the game is over, a line of text will indicate _why_ the game ended.
  - `Waiting`: One or more players need to join before the game starts.
  - `Ongoing`: The game is currently being played.
  - `White victory`: The game ended with white winning.
  - `Black victory`: The game ended with black winning.
  - `Draw`: The game ended in a draw.
- To the left of the words "White" and "Black", a small square indicates whose turn it is. If the square is gray, it is neither player's turn (a game is not ongoing). If the square is green, it's that player's turn. If the square is red, it's the other player's turn.
- If you push a pawn to the end of the board, the board will freeze when you click the destination square. You must select a piece to promote to below the board. 4 options are available: queen, knight, rook, and bishop. Click one of those to choose a piece, then your move will be complete.
- The "Offer Draw" button can be used to offer a draw to your opponent.
  - If you're able to claim a draw, by the [50-move rule](https://en.wikipedia.org/wiki/Fifty-move_rule) or [threefold repitition](https://en.wikipedia.org/wiki/Threefold_repetition), the game will immediately end when either player clicks the "Offer Draw" button.
  - Otherwise, a green checkmark will appear on that player's side to indicate the offer. If the opponent also presses the button, the game ends.
  - If you're lonely and playing both sides, the game immediately ends when you press the button.

### Credits:
- ReDeL#1892 on Discord
  - help with shading for the pieces

### Ideas for the future:
- Time controls and configuration before the game starts
- A button to upload a completed game to lichess.org for analysis