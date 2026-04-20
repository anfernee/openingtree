## **Openingtree Codebase Overview**

This is a **React chess analysis application** that analyzes opening trees from chess games downloaded from multiple sources (Lichess, Chess.com, etc.).

---

### **Project Purpose**
- Downloads chess games in PGN (Portable Game Notation) format
- Applies filters (player, rating, time control, variant)
- Constructs an **opening tree** showing all possible moves
- Visualizes the tree on an interactive chessboard
- Displays statistics: win percentages, draws, opponent ratings, etc.

---

### **Architecture & Tech Stack**

**Frontend:**
- React 16 (class components)
- Material-UI 4 + Reactstrap (components)
- Chessground (interactive chess UI)
- Chess.js (chess logic)
- Font Awesome icons

**Build & Development:**
- Webpack 4 (with legacy OpenSSL provider support needed)
- Babel (transpilation)
- Jest (testing framework)
- Cucumber (functional/UI tests)

**Data Processing:**
- Web Workers for heavy PGN parsing (non-blocking)
- zlib compression for opening tree serialization

---

### **Project Structure**

```
src/
├── index.js                 # Root entry point → MainContainer
├── app/                     # Core business logic
│   ├── OpeningBook.js       # Fetches moves from Lichess explorer API
│   ├── OpeningGraph.js      # Data structure for opening tree
│   ├── OpeningManager.js    # Manages tree construction
│   ├── OpeningTreeSerializer.js  # Save/load .opening files
│   ├── PGNParser.js         # Parse PGN format games
│   ├── PGNReader.js         # Read PGN files
│   ├── PGNReaderWorker.js   # Web worker for async PGN processing
│   ├── ChessLogic.js        # Chess game rules engine
│   ├── Constants.js         # App-wide constants (variants, time controls)
│   ├── Common.js            # Utility functions
│   ├── UserProfile.js       # User data persistence
│   ├── CookieManager.js     # Cookie handling
│   ├── Analytics.js         # Google Analytics integration
│   ├── chess/               # Variant chess rules
│   │   ├── ChessLogic.js
│   │   ├── CrazyhouseChess.js
│   │   └── RacingKingsChess.js
│   └── iterator/            # Data source adapters
│       ├── LichessIterator.js
│       ├── ChessComIterator.js
│       ├── PGNFileIterator.js
│       ├── OnlineTournamentIterator.js
│       └── NotablePlayerIterator.js
├── pres/                    # Presentation layer (React components)
│   ├── MainContainer.js     # Root React component, state management
│   ├── ControlsContainer.js # Tab navigation (User/Moves/Report/Book/Settings)
│   ├── GlobalHeader.js      # Top header
│   ├── Navigator.js         # Move history navigator
│   ├── DarkMode.js          # Dark mode toggle
│   ├── StateManagement.js   # Redux-like state handling
│   ├── moves/
│   │   ├── MovesList.js     # List of moves from analyzed games
│   │   ├── MovesTable.js    # Tabular view
│   │   ├── ResultsTable.js  # Results statistics
│   │   └── BookMoves.js     # Lichess explorer moves
│   └── loader/              # Data loading UI
│       ├── PGNLoader.js     # Main loader orchestrator
│       ├── Source.js        # Choose data source (Lichess, Chess.com, file, etc.)
│       ├── User.js          # Enter player username
│       ├── Filters.js       # Filter games by rating, time control, etc.
│       ├── Actions.js       # Load/Save/Process buttons
│       └── Variants.js      # Select chess variant
tests/
├── functionalTests/         # Cucumber BDD tests
│   ├── pgnParser.feature
│   ├── PGNIterator.feature
│   └── steps.js
└── uiTests/                 # Selenium UI tests
    └── clickalltabs.spec.js
```

---

### **Key Data Flow**

```
User Interface
    ↓
1. [Source Tab] Select data source (Lichess/Chess.com/File)
2. [User Tab] Enter player username
3. [Filters Tab] Select rating ranges, time controls
4. [Actions Tab] Click "Load Games"
    ↓
PGNLoader → Download games via API/file
    ↓
PGNReaderWorker (Web Worker) → Parse PGN format
    ↓
OpeningGraph → Build tree data structure
    ↓
Visualization:
  - Chessboard shows position
  - MovesList shows analyzed moves with %
  - ResultsTable shows W/D/L stats
  - BookMoves fetches from Lichess API
```

---

### **Key Components & Responsibilities**

| Component | Purpose |
|-----------|---------|
| `MainContainer` | Root component, global state, chessboard render |
| `ControlsContainer` | Tab router (User/Moves/Report/Book/Settings) |
| `PGNLoader` | Orchestrates loading flow across all sources |
| `OpeningGraph` | Tree data structure tracking all moves/stats |
| `OpeningBook` | Fetches moves from Lichess explorer API |
| `PGNReaderWorker` | Async parsing of PGN games in web worker |
| `ChessLogic` | Game rules, move validation, FEN parsing |
| `OpeningTreeSerializer` | Compression/decompression for `.opening` files |

---

### **Supported Chess Variants**
- Standard chess
- Racing Kings
- King of the Hill
- Three Check
- Crazyhouse

---

### **Data Sources**
1. **Lichess** - User games, explorer database
2. **Chess.com** - User games, archive
3. **PGN File** - Upload local files
4. **Event Database** - Tournament games
5. **Online Tournaments** - Tournament database
6. **Notable Players** - Famous player games

---

### **Key Technologies & Patterns**
- **Web Workers** - Heavy PGN parsing without blocking UI
- **OAuth2 PKCE** - Lichess authentication
- **Compression** - zlib for serialized opening trees
- **Factory Pattern** - Iterator classes for different data sources
- **Observer Pattern** - Callbacks for async operations
- **Comlink** - Simplified web worker communication

---

### **Current Status** ✅
- Development server running on port 3000
- Production build created in build directory
- Minor linting warnings (unused imports in MainContainer)
- Ready for use and further development