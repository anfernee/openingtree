
| Component | Dependency | Purpose |
|-----------|-----------|---------|
| **Board Display** | [`react-chessground`](https://www.npmjs.com/package/react-chessground) (v1.0.0) | Interactive chessboard UI. Used in MainContainer.js as the `<Chessground>` component |
| **Most Played Moves** | `OpeningGraph` (custom class) + Lichess API | Internal data structure that tracks all moves and their frequencies. Data displayed via MovesTable.js and BookMoves.js |
| **Piece Move Logic** | `chess.js` (v0.12.0) | Core chess rules engine. Used in ChessLogic.js, with custom wrappers for variants (RacingKingsChess, CrazyhouseChess) |

**Key Details:**
- `chess.js` handles move validation, FEN parsing, and legal move generation
- `react-chessground` provides the visual board with piece dragging and highlighting
- Most played moves come from two sources:
  - **Player games**: Analyzed through `OpeningGraph` data structure
  - **Lichess opening book**: Fetched via OpeningBook.js calling the Lichess explorer API (`explorer.lichess.ovh`)