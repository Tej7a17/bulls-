# Bulls & Bears - Wordle-Style Word Puzzle Game

A complete frontend-only implementation of a Wordle-style word puzzle game built with React.

## Features

✅ **Login Screen** - Username input (UI only)  
✅ **Game Board** - 6x5 grid with color-coded feedback  
✅ **On-Screen Keyboard** - Click or use physical keyboard  
✅ **Timer** - 120-second countdown with visual warning  
✅ **Scoring System** - Points for guesses + time bonuses  
✅ **End Screen** - Results, score, and share functionality  
✅ **Share Feature** - Copy emoji grid (word not revealed)  
✅ **Responsive Design** - Desktop and mobile friendly  
✅ **Client-Side Only** - No backend or APIs required  

## Game Rules

- Guess a 5-letter English word
- You have 6 attempts maximum
- Color feedback:
  - 🟩 **Green**: Correct letter in correct position
  - 🟨 **Yellow**: Correct letter in wrong position
  - ⬜ **Gray**: Letter not in the word
- Beat the clock for bonus points

## Tech Stack

- **React 18** - Functional components with hooks
- **JavaScript (ES6+)** - Core game logic
- **CSS3** - Styling and responsive design
- **No external dependencies** beyond React

## Project Structure

```
bulls-bears-game/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── LoginScreen.js      # Login UI
│   │   ├── GameBoard.js        # Main game interface
│   │   ├── Tile.js             # Single letter tile
│   │   ├── Keyboard.js         # On-screen keyboard
│   │   ├── Timer.js            # Countdown timer
│   │   └── EndScreen.js        # Game result screen
│   ├── hooks/
│   │   └── useGameLogic.js     # Game logic hook
│   ├── constants/
│   │   ├── wordList.js         # 5-letter word list
│   │   └── gameConfig.js       # Game configuration
│   ├── styles/
│   │   ├── App.css             # Global styles
│   │   ├── LoginScreen.css
│   │   ├── GameBoard.css
│   │   ├── Tile.css
│   │   ├── Keyboard.css
│   │   ├── Timer.css
│   │   └── EndScreen.css
│   ├── App.js                  # Main app component
│   └── index.js                # Entry point
├── package.json
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Steps

1. **Clone/Navigate to project directory:**
   ```bash
   cd bulls-bears-game
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Open in browser:**
   - Navigate to `http://localhost:3000`
   - App will auto-reload on changes

## How to Play

1. **Login** - Enter your username and click "Start Game"
2. **Guess** - Type letters on keyboard or click on-screen buttons
3. **Submit** - Press Enter to submit your guess
4. **Get Feedback** - See color-coded tiles showing accuracy
5. **Win or Lose** - Try to guess within 6 attempts before time runs out
6. **Share** - Copy emoji grid result to clipboard (word not revealed)
7. **Next Round** - Play again or exit

## Game Components

### LoginScreen
- Username input field
- Start Game button
- Game rules display

### GameBoard
- 6x5 letter grid
- Current guess display
- Keyboard input support
- Timer display
- Physical + on-screen keyboard support

### Keyboard
- QWERTY layout
- Real-time color feedback
- Control buttons (BACK, ENTER)
- Click or keyboard input

### Timer
- 120-second countdown
- Color warning at <20 seconds
- Pulse animation when low

### EndScreen
- Win/Loss status
- Final score calculation
- Share emoji grid feature
- Next Round and Exit buttons

## Scoring System

- **1 point** for successful guess
- **Up to 5 points** bonus for time remaining
- **0.5 points** per correct attempt efficiency
- **Total Score** = Guess Bonus + Time Bonus + Efficiency Bonus

## Word List

The game includes 1000+ common 5-letter English words. The word list is hardcoded in `constants/wordList.js` for offline play.

## Features Breakdown

### 1. Game Logic (`useGameLogic.js`)
- Random word selection
- Letter status calculation (correct/present/absent)
- Duplicate letter handling (Wordle rules)
- Word validation
- Game state management

### 2. Keyboard Support
- Physical keyboard input (A-Z, Enter, Backspace)
- On-screen keyboard with click support
- Real-time visual feedback on key colors
- Disabled during game over

### 3. Timer System
- Countdown from 120 seconds
- Visual warning at <20 seconds
- Ends game when time expires
- Bonus points calculation

### 4. Share Feature
- Generate emoji grid (🟩🟨⬜)
- Copy to clipboard
- Doesn't reveal actual word
- Shareable on social media

### 5. Responsive Design
- Mobile-first approach
- Desktop, tablet, and phone optimized
- Touch-friendly buttons
- Flexible grid layout

## Color Theme

- **Primary**: `#667eea` (Purple-Blue)
- **Secondary**: `#764ba2` (Purple)
- **Green**: `#6aaa64` (Correct)
- **Yellow**: `#c9b458` (Present)
- **Gray**: `#787c7e` (Absent)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Build for Production

```bash
npm run build
```

Generates optimized build in `build/` directory.

## Troubleshooting

**App won't start:**
```bash
npm install
npm start
```

**Word list too small:**
- Add more words to `src/constants/wordList.js`
- Ensure all words are uppercase and 5 letters

**Timer not working:**
- Check browser console for errors
- Ensure timer duration is set in `gameConfig.js`

**Keyboard input not detected:**
- Click on game area to ensure focus
- Check if NumLock is on for number keys

## Future Enhancements

- Difficulty levels
- Statistics tracking (localStorage)
- Daily challenges
- Multiplayer mode
- Custom word lists
- Sound effects
- Dark mode
- Animations improvements
- Leaderboard

## License

This project is open source and available for educational purposes.

## Developer Notes

### Component Architecture
- Functional components with React Hooks
- Custom `useGameLogic` hook for state management
- CSS modules for styling isolation
- Props-based component communication

### Game Algorithm
- Wordle-style letter status calculation
- Proper handling of duplicate letters
- Case-insensitive word matching
- Real-time validation

### Performance Optimizations
- useCallback for event handlers
- useEffect cleanup
- Memoized word list
- Efficient re-renders

### Accessibility
- Keyboard support
- Clear visual feedback
- ARIA-friendly button labels
- High contrast colors

---

**Enjoy the game! 🎮**
