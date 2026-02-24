# Word Game Decoder

A sleek, modern web application that analyzes shared emoji results from popular word games (Wordle and Connections) to detect various achievements and patterns, displayed as memorable acronyms.

![Interface Overview](interface-overview.png)

## ✨ Features

### 🎯 **Wordle Analysis**
- **HM** - Hard Mode detection
- **BM** - Bitch Mode (non-hard mode)
- **X/6** - Failed to solve
- **5g** - First 5 greens (no prior green hints)
- **NY** - No Yellow tiles anywhere
- **LG** - Lucky Guess (solved with minimal hints)

### 🔗 **Connections Analysis**
- **YL** - Yellow Last (solved easiest category last)
- **PF** - Purple First (solved hardest category first)
- **R** - Full Reverse (solved in P→B→G→Y order)
- **MT** - Mouse Trap (first guess had one from each category)

### 🚀 **Combined Analysis**
- **5+** - Total combined guesses across both games (5, 6, 7, 8, etc.)

![Results Example](results-example.png)

## 🎮 How to Use

1. **Copy your game results** from Wordle and/or Connections (the emoji grid shares)
2. **Paste into the respective input areas** on the decoder
3. **Click "Decode"** to analyze your performance
4. **View your achievements** as acronym cards with explanations
5. **Copy & Share** your achievement summary with friends

### Example Wordle Share
```
Wordle 1,051 4/6*

⬜🟨⬜🟨⬜
⬜⬜🟨🟩🟨
🟨🟩🟩🟩⬜
🟩🟩🟩🟩🟩
```

### Example Connections Share
```
Connections
Puzzle #259
🟨🟨🟨🟨
🟩🟩🟩🟩
🟦🟦🟦🟦
🟪🟪🟪🟪
```

## 🏗️ Technical Details

### **Architecture**
- **Single-file application** - Everything contained in `index.html`
- **Zero dependencies** - Pure HTML, CSS, and JavaScript
- **Client-side only** - No server required, works offline
- **Mobile responsive** - Optimized for all screen sizes

### **Key Components**
- **Emoji Parser** - Converts game emojis to structured data
- **Pattern Detection Engine** - Analyzes gameplay patterns
- **Achievement System** - Detects and categorizes accomplishments
- **Visual Renderer** - Creates animated result cards
- **Share Generator** - Builds shareable achievement summaries

### **Color Coding**
- 🟩 **Green** - Positive achievements (Hard Mode, 5 greens)
- 🟨 **Yellow** - Notable patterns (Yellow Last, Lucky Guess)
- 🟦 **Blue** - Strategic plays
- 🟪 **Purple** - Expert-level achievements (Purple First)
- ⚫ **Gray** - Neutral or negative patterns (Bitch Mode, failures)
- 🌈 **Multi** - Special combinations (Full Reverse)

## 🚀 Getting Started

### **Quick Start**
1. Download or clone this repository
2. Open `index.html` in any modern web browser
3. Start decoding your word game achievements!

### **Hosting**
Since this is a single HTML file with no dependencies, you can:
- Open directly in a browser from your file system
- Host on any web server (Apache, Nginx, GitHub Pages, Netlify, etc.)
- Deploy to CDN services for global distribution

## 🔧 Development

### **Project Structure**
```
acronym_game/
├── index.html          # Complete application (HTML + CSS + JS)
├── interface-overview.png  # Main interface screenshot
├── results-example.png     # Results view screenshot
├── README.md           # This file
└── CLAUDE.md          # Development guidance for Claude Code
```

### **Adding New Acronyms**
To add new achievement detection patterns:

1. **Add detection logic** in the `detectAcronyms()` function:
```javascript
if (condition) {
  out.push({
    code: 'XX',
    desc: 'Achievement description',
    game: 'wordle|connections|both',
    color: 'c-green|c-yellow|c-purple|c-blue|c-gray|c-multi'
  });
}
```

2. **Update the reference table** in the HTML section:
```html
<tr>
  <td><span class="ref-code" style="color:var(--color)">XX</span></td>
  <td>Achievement description</td>
  <td><span class="ref-tag g-game">Game</span></td>
</tr>
```

### **Data Flow**
```
User Input (emoji shares)
    ↓
parseWordle() / parseConnections()
    ↓
extractCells() [emoji → color mapping]
    ↓
detectAcronyms() [pattern analysis]
    ↓
renderResults() [UI generation]
    ↓
Display achievement cards + share summary
```

## 🎉 Recent Updates

### **Latest Addition: Mouse Trap (MT)**
We've added detection for the "Mouse Trap" scenario in Connections - when a player's first guess contains exactly one word from each of the four categories. This typically happens when players fall for the editor's deliberate misdirection, choosing diverse words instead of finding the connecting theme.

**Detection criteria:**
- First row contains exactly 4 different colors (🟨🟩🟦🟪)
- No failed attempts (⬛) in the first guess
- Indicates the player spread their initial guess across all categories

## 🤝 Contributing

This project welcomes contributions! Whether you want to:
- Add new acronym detection patterns
- Improve the visual design
- Optimize performance
- Fix bugs or add features

### **Development Workflow**
1. Fork the repository
2. Make your changes to `index.html`
3. Test thoroughly in multiple browsers
4. Update documentation if needed
5. Submit a pull request

### **Coding Standards**
- Keep everything in the single HTML file
- Use clear, descriptive function names
- Follow the existing code organization
- Test with various game share formats
- Ensure mobile responsiveness

## 📝 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

## 🎯 Roadmap

Future enhancement ideas:
- Support for additional word games
- Historical achievement tracking
- Social sharing integrations
- Achievement statistics and trends
- Custom achievement creation tools
- Dark/light theme toggle

---

**Made with ❤️ for word game enthusiasts everywhere!**

*Decode your achievements, share your victories, and celebrate the art of wordplay.*