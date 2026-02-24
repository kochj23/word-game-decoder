# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Word Game Decoder** - a single-file HTML application that analyzes shared emoji grids from Wordle and Connections games to detect various achievements and patterns, displayed as "acronyms" (like HM for Hard Mode, YL for Yellow Last, etc.).

## Architecture

**Single File Structure**: The entire application is contained in `index.html` with three embedded sections:
- **CSS Styles** (lines 10-532): Complete styling with CSS variables for theming
- **HTML Structure** (lines 533-605): Input forms, results display, and reference table
- **JavaScript Logic** (lines 606-930): All application functionality

**No Build System**: This is a pure client-side application with:
- No dependencies (except Google Fonts CDN)
- No package.json or build tools
- No external JavaScript libraries
- Can be served directly from any web server or opened as a file

## Core JavaScript Architecture

**Key Functions by Purpose:**

**Parsing & Data Extraction:**
- `parseWordle(text)` (lines 625-649): Parses Wordle emoji shares into structured data
- `parseConnections(text)` (lines 651-676): Parses Connections emoji shares into structured data
- `extractCells(line)` (lines 619-622): Converts emoji characters to color codes (G/Y/B/P/X)

**Pattern Detection:**
- `detectAcronyms(w, c)` (lines 678-762): **Core logic** - analyzes parsed game data to detect achievement patterns
- Returns array of acronym objects with `{code, desc, game, color}` structure

**UI Rendering:**
- `runDecode()` (lines 772-785): Main entry point triggered by form submission
- `renderResults(acronyms)` (lines 840-886): Generates animated result cards and summary
- `makeTileGrid(rows)` (lines 765-769): Creates visual emoji grid representations

**State Management:**
- `_lastWordleText` and `_lastConnectionsText`: Store raw input for share text generation
- No complex state - mostly stateless functional processing

## Adding New Acronyms

**Two Required Changes:**

1. **Detection Logic** in `detectAcronyms()`:
   ```javascript
   // Add your condition check and push to out array
   if (condition) {
     out.push({
       code: 'XX',
       desc: 'Description',
       game: 'wordle|connections|both',
       color: 'c-green|c-yellow|c-purple|c-blue|c-gray|c-multi|c-both'
     });
   }
   ```

2. **Reference Table** (HTML section, lines 534-596):
   ```html
   <tr>
     <td><span class="ref-code" style="color:var(--color)">XX</span></td>
     <td>Description of what this acronym means</td>
     <td><span class="ref-tag g-game">Game</span></td>
   </tr>
   ```

## Data Structures

**Wordle Parse Result:**
```javascript
{
  gridRows: [['G','Y','X','G','G'], ...],  // Each guess as color array
  guessCount: 4,                           // Number of guesses made
  hardMode: true,                          // Hard mode enabled
  failed: false                            // Whether player failed to solve
}
```

**Connections Parse Result:**
```javascript
{
  rows: [['Y','Y','Y','Y'], ['G','B','P','X'], ...], // All rows including mistakes
  solved: ['Y','G','B','P'],                          // Order categories were solved
  mistakes: 1,                                        // Number of mixed-color rows
  total: 5                                            // Total rows attempted
}
```

## Color Coding System

**Emoji to Code Mapping:**
- 🟩 → 'G' (Green)
- 🟨 → 'Y' (Yellow)
- 🟦 → 'B' (Blue)
- 🟪 → 'P' (Purple)
- ⬛⬜🟫 → 'X' (Miss/Unknown)

**CSS Color Classes:**
- `c-green`, `c-yellow`, `c-blue`, `c-purple`: Category colors
- `c-gray`: Neutral/negative achievements
- `c-multi`: Multi-color gradient effects
- `c-both`: Combined game achievements

## Testing

Since this is a single HTML file with no build system, testing is manual:
1. Open `index.html` in a browser
2. Paste sample Wordle/Connections shares into the input fields
3. Click "Decode" to see detected acronyms
4. Verify new acronyms appear correctly in both results and reference table

## Common Patterns

**Game Data Conditions:**
- `w.hardMode` - Wordle hard mode detection
- `w.failed` - Player didn't solve Wordle
- `c.solved[0] === 'P'` - Purple solved first in Connections
- `c.mistakes > 0` - Player made mistakes in Connections
- `c.rows[0]` - First attempt/guess in Connections