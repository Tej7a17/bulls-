# Project Structure Visualization

## 📦 Complete Directory Tree

```
bulls-bears-game/
│
├── 📄 package.json                          (Dependencies & scripts)
├── 📄 .gitignore                            (Git ignore rules)
├── 📄 README.md                             (Full documentation)
├── 📄 SETUP_GUIDE.md                        (Setup instructions)
│
├── 📁 public/
│   └── 📄 index.html                        (HTML entry point)
│
└── 📁 src/
    │
    ├── 📁 components/
    │   ├── LoginScreen.js                   (Login UI component)
    │   │   - Username input
    │   │   - Start Game button
    │   │   - Game rules display
    │   │   - Props: onStartGame(username)
    │   │
    │   ├── GameBoard.js                     (Main game interface)
    │   │   - 6×5 grid display
    │   │   - Game header with timer
    │   │   - Keyboard input handler
    │   │   - Game status display
    │   │   - Props: guesses, currentGuess, gameOver, etc.
    │   │
    │   ├── Tile.js                          (Letter tile)
    │   │   - Single letter display
    │   │   - Color feedback (Green/Yellow/Gray)
    │   │   - Flip animation
    │   │   - Props: letter, status, isFlipped
    │   │
    │   ├── Keyboard.js                      (On-screen keyboard)
    │   │   - QWERTY layout
    │   │   - Three rows with staggered layout
    │   │   - BACK and ENTER control buttons
    │   │   - Color-coded letter feedback
    │   │   - Props: onLetterClick, onBackspace, onEnter, letterStatus
    │   │
    │   ├── Timer.js                         (Countdown timer)
    │   │   - 120-second countdown
    │   │   - Warning animation at <20s
    │   │   - MM:SS format display
    │   │   - Props: duration, onTimerEnd
    │   │
    │   └── EndScreen.js                     (Results screen)
    │       - Win/Loss message
    │       - Final score display
    │       - Share emoji grid button
    │       - Next Round and Exit buttons
    │       - Props: won, score, attempts, secretWord, username
    │
    ├── 📁 hooks/
    │   └── useGameLogic.js                  (Custom game logic hook)
    │       - initializeGame()               (Reset game)
    │       - submitGuess(word)              (Validate & check guess)
    │       - addLetter(letter)              (Add to current guess)
    │       - removeLetter()                 (Remove last letter)
    │       - getLetterStatus(guess)         (Calculate feedback)
    │       - isValidWord(word)              (Validate word in list)
    │       - calculateFinalScore()          (Score calculation)
    │
    ├── 📁 constants/
    │   ├── gameConfig.js                    (Game settings)
    │   │   - WORD_LENGTH: 5
    │   │   - MAX_ATTEMPTS: 6
    │   │   - TIMER_DURATION: 120
    │   │   - COLOR definitions
    │   │   - LETTER_STATUS values
    │   │
    │   └── wordList.js                      (1000+ valid 5-letter words)
    │       - All uppercase
    │       - Common English words
    │       - No duplicates
    │
    ├── 📁 styles/
    │   ├── App.css                          (Global styles)
    │   │   - Root styles
    │   │   - Typography
    │   │   - Button base styles
    │   │   - Responsive grid
    │   │
    │   ├── LoginScreen.css                  (Login screen styles)
    │   │   - Login box container
    │   │   - Form styling
    │   │   - Input field styles
    │   │   - Rules section
    │   │   - Mobile responsive
    │   │
    │   ├── GameBoard.css                    (Game board styles)
    │   │   - Game container layout
    │   │   - Header styling
    │   │   - Grid display
    │   │   - Info box
    │   │   - Responsive breakpoints
    │   │
    │   ├── Tile.css                         (Tile styles)
    │   │   - Tile dimensions (60×50×40px)
    │   │   - Color states
    │   │   - Flip animation
    │   │   - Border/shadow styling
    │   │
    │   ├── Keyboard.css                     (Keyboard styles)
    │   │   - Keyboard container
    │   │   - Key button styling
    │   │   - Row layout (staggered)
    │   │   - Control buttons (BACK, ENTER)
    │   │   - Color feedback
    │   │   - Mobile responsive
    │   │
    │   ├── Timer.css                        (Timer styles)
    │   │   - Timer display
    │   │   - MM:SS format
    │   │   - Warning animation
    │   │   - Pulse effect at <20s
    │   │
    │   └── EndScreen.css                    (End screen styles)
    │       - Result section (Won/Lost)
    │       - Score card with gradient
    │       - Share button
    │       - Action buttons
    │       - Mobile responsive
    │
    ├── 📄 App.js                            (Main app component)
    │   - Game state management
    │   - Route between screens
    │   - Passes props to children
    │   - Handles screen transitions
    │
    └── 📄 index.js                          (React entry point)
        - ReactDOM.createRoot()
        - App component rendering
```

---

## 🎯 Component Props Flow

```
App.js (State Management)
  ├── username
  ├── gameState (login/playing/ended)
  ├── timeRemaining
  │
  ├── → LoginScreen
  │   Props: onStartGame(username)
  │
  ├── → GameBoard
  │   Props: 
  │   - username
  │   - guesses
  │   - currentGuess
  │   - gameOver
  │   - won
  │   - onAddLetter
  │   - onRemoveLetter
  │   - onSubmitGuess
  │   - onTimerEnd
  │   - letterStatus
  │   │
  │   ├── → Tile (Multiple)
  │   │   Props: letter, status, isFlipped
  │   │
  │   ├── → Keyboard
  │   │   Props: onLetterClick, onBackspace, onEnter, letterStatus
  │   │
  │   └── → Timer
  │       Props: duration, onTimerEnd
  │
  └── → EndScreen
      Props: won, score, attempts, secretWord, username, onNextRound, onExit
```

---

## 🔄 Game State Flow

```
START
  ↓
[LOGIN SCREEN]
  - User enters username
  - Clicks "Start Game"
  - State: gameState = 'login' → 'playing'
  ↓
[GAME BOARD]
  - useGameLogic hook initializes
  - Timer starts (120 seconds)
  - Waiting for user input
  ↓
[USER PLAYS]
  - Adds letters → currentGuess
  - Submits guess → submitGuess()
  ├─ Invalid word? → Alert
  ├─ Valid word? → Calculate status
  ├─ Correct? → won = true, gameOver = true
  ├─ Out of attempts? → gameOver = true
  └─ Time up? → handleTimerEnd()
  ↓
[END SCREEN]
  - Show results (Win/Loss)
  - Display final score
  - Share button available
  ↓
[OPTIONS]
  ├─ "Next Round" → Reset game → Back to [GAME BOARD]
  └─ "Exit" → Clear state → Back to [LOGIN SCREEN]
```

---

## 📊 Data Structures

### Game State (useGameLogic)
```javascript
{
  secretWord: "REACT",           // Randomly selected word
  guesses: [
    { word: "HELLO", status: ['absent', 'absent', 'present', 'absent', 'correct'] },
    { word: "BREAD", status: ['absent', 'correct', 'absent', 'correct', 'absent'] }
  ],
  currentGuess: "REA",            // Currently typed letters
  gameOver: false,                // Game finished?
  won: false,                     // Guessed correctly?
  score: 2.5,                     // Points earned
  letterStatus: {                 // Global letter feedback
    'H': 'absent',
    'E': 'present',
    'L': 'absent',
    'O': 'absent',
    'R': 'correct',
    'B': 'absent',
    'A': 'absent',
    'D': 'correct'
  }
}
```

### Letter Status Values
```javascript
LETTER_STATUS = {
  CORRECT: 'correct',    // 🟩 Green
  PRESENT: 'present',    // 🟨 Yellow
  ABSENT: 'absent',      // ⬜ Gray
  EMPTY: 'empty'         // Blank tile
}
```

---

## 🎨 Styling Breakdown

### Color Scheme
```
Primary Brand: #667eea (Purple-Blue)
Secondary: #764ba2 (Purple)
Success/Correct: #6aaa64 (Green)
Warning/Present: #c9b458 (Yellow)
Absent/Gray: #787c7e (Gray)
Background: #ffffff (White)
Grid Border: #d3d6da (Light Gray)
```

### Typography
```
Font Family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
Titles: 600-700 weight
Body: 400 weight
Mono (Timer): 'Courier New'
```

### Responsive Breakpoints
```
Desktop: >768px
  - Tile: 60×60px
  - Full keyboard
  - Maximum spacing

Tablet: 480px-768px
  - Tile: 50×50px
  - Compact keyboard
  - Adjusted spacing

Mobile: <480px
  - Tile: 40×40px
  - Minimal spacing
  - Touch-optimized buttons
```

---

## 📋 Game Logic Algorithm

### Wordle-Style Feedback Calculation

```javascript
getLetterStatus(guess: string): array

1. First Pass - Mark Correct Positions
   for each letter in guess:
     if letter matches secret word at same position:
       status[index] = CORRECT
       remove letter from secret word tracking

2. Second Pass - Mark Present Positions
   for each remaining letter in guess:
     if letter exists in remaining secret word:
       status[index] = PRESENT
       remove letter from secret word tracking

3. Remaining Letters
   All unmarked positions = ABSENT
```

**Example:**
```
Secret: "REACT"
Guess: "TREAT"

Position:   0  1  2  3  4
Secret:     R  E  A  C  T
Guess:      T  R  E  A  T
Status:    [A, A, P, P, C]

- T at 0: Not at position 0 (check later)
- R at 1: Wrong position (R is at 0)
- E at 2: Wrong position (E is at 1)
- A at 3: Wrong position (A is at 2)
- T at 4: Correct position!

Result: Gray, Yellow, Yellow, Yellow, Green
```

---

## 🔧 Setup Commands

```bash
# Navigate to project
cd bulls-bears-game

# Install dependencies
npm install

# Start development server (runs on http://localhost:3000)
npm start

# Create production build
npm run build

# Run tests (if configured)
npm test

# Eject configuration (not recommended)
npm eject
```

---

## 📱 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | Latest | ✅ Full Support |
| Firefox | Latest | ✅ Full Support |
| Safari | Latest | ✅ Full Support |
| Edge | Latest | ✅ Full Support |
| Mobile Chrome | Latest | ✅ Full Support |
| Mobile Safari | Latest | ✅ Full Support |
| IE 11 | - | ❌ Not Supported |

---

## 🚀 Deployment Options

### GitHub Pages
1. Create GitHub repo
2. Push code
3. Enable GitHub Pages in settings
4. Site published automatically

### Netlify
1. Connect GitHub repo
2. Set build command: `npm run build`
3. Set publish directory: `build/`
4. Auto-deploys on every push

### Vercel
1. Import project
2. Auto-detects React setup
3. Auto-deploys on push
4. Optimized for React apps

### Traditional Hosting
1. Run `npm run build`
2. Upload `build/` folder to server
3. Configure server for SPA routing

---

## 🔐 Security Notes

✅ **What's Secure:**
- No external API calls
- No authentication system
- No user data collected
- No backend connection
- Client-side only

⚠️ **Considerations:**
- Word list is visible in source (expected for frontend game)
- Game state in browser memory
- No persistent storage
- No user accounts

---

## 📈 Performance Optimization Tips

### Current Implementation
- useCallback for event handlers
- useEffect for cleanup
- Efficient re-renders
- CSS animations (GPU accelerated)

### Potential Improvements
- Code splitting for routes
- Lazy load components
- Memoize components
- Virtual scrolling (if needed)
- Service Worker for offline
- Progressive Web App (PWA)

---

## 🎓 Educational Value

This project demonstrates:

✅ **React Concepts**
- Functional components
- Hooks (useState, useEffect, useCallback)
- Custom hooks
- Props & state management
- Component lifecycle

✅ **JavaScript**
- ES6+ syntax
- Array methods
- String manipulation
- Game logic algorithms

✅ **CSS**
- Flexbox layout
- CSS Grid
- Animations & transitions
- Responsive design
- Mobile-first approach

✅ **UI/UX**
- Game flow design
- Visual feedback
- Error handling
- Accessibility basics
- User experience

---

## 📞 Quick Reference

| Task | Command |
|------|---------|
| Start dev server | `npm start` |
| Build for production | `npm run build` |
| Install dependencies | `npm install` |
| Update package | `npm update [package-name]` |
| Add new dependency | `npm install [package-name]` |
| Remove dependency | `npm uninstall [package-name]` |

---

## ✨ Final Checklist

Before deployment:

- [x] All 6 components created
- [x] All styles responsive
- [x] Game logic implemented
- [x] Timer working
- [x] Keyboard input working
- [x] Scoring system in place
- [x] Share feature functional
- [x] Mobile responsive
- [x] No console errors
- [x] Documentation complete

---

**Ready to Play! 🎮**

Start the game with:
```bash
cd bulls-bears-game
npm install
npm start
```

Enjoy! 🎉
