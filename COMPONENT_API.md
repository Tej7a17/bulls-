# 🎮 BULLS & BEARS - COMPONENT API REFERENCE

## 📖 Complete Component Documentation

---

## 1. LoginScreen Component

**File:** `src/components/LoginScreen.js`

### Purpose
Displays login interface where users enter username before starting the game.

### Props
```javascript
{
  onStartGame: function(username: string) // Called when user clicks "Start Game"
}
```

### State
```javascript
{
  username: string  // Current username input value
}
```

### Features
- Text input for username
- "Start Game" button (disabled if empty)
- Game rules display
- Enter key support
- Input validation
- Responsive design

### Example Usage
```jsx
<LoginScreen onStartGame={(username) => {
  setGameState('playing');
  setUsername(username);
}} />
```

---

## 2. GameBoard Component

**File:** `src/components/GameBoard.js`

### Purpose
Main game interface displaying grid, keyboard, and timer.

### Props
```javascript
{
  username: string,                    // Player's username
  guesses: array[{                     // Array of previous guesses
    word: string,                      // Guessed word
    status: array[string]              // Status for each letter
  }],
  currentGuess: string,                // Currently typed letters
  gameOver: boolean,                   // Game finished?
  won: boolean,                        // User won?
  onAddLetter: function(letter: string),
  onRemoveLetter: function(),
  onSubmitGuess: function(word: string),
  onTimerEnd: function(),
  letterStatus: object                 // Global letter feedback
}
```

### Features
- 6×5 grid display
- Real-time tile updates
- Physical keyboard support (A-Z, Enter, Backspace)
- On-screen keyboard
- Timer integration
- Game status display
- Responsive layout

### Example Usage
```jsx
<GameBoard
  username="Player1"
  guesses={guesses}
  currentGuess={currentGuess}
  gameOver={gameOver}
  won={won}
  onAddLetter={addLetter}
  onRemoveLetter={removeLetter}
  onSubmitGuess={submitGuess}
  onTimerEnd={handleTimerEnd}
  letterStatus={letterStatus}
/>
```

---

## 3. Tile Component

**File:** `src/components/Tile.js`

### Purpose
Individual letter tile with color feedback.

### Props
```javascript
{
  letter: string,                      // Single letter to display
  status: string,                      // 'correct', 'present', 'absent', 'empty'
  isFlipped: boolean                   // Should show flip animation?
}
```

### Constants
```javascript
LETTER_STATUS = {
  CORRECT: 'correct',   // 🟩 Green
  PRESENT: 'present',   // 🟨 Yellow
  ABSENT: 'absent',     // ⬜ Gray
  EMPTY: 'empty'        // Blank
}

COLORS = {
  CORRECT: '#6aaa64',   // Green
  PRESENT: '#c9b458',   // Yellow
  ABSENT: '#787c7e',    // Gray
  EMPTY: '#ffffff'      // White
}
```

### Features
- Color-coded display
- Flip animation on feedback
- Responsive sizing
- Border styling

### Example Usage
```jsx
<Tile 
  letter="R"
  status="correct"
  isFlipped={true}
/>
```

---

## 4. Keyboard Component

**File:** `src/components/Keyboard.js`

### Purpose
On-screen QWERTY keyboard for letter input.

### Props
```javascript
{
  onLetterClick: function(letter: string),  // Called when letter clicked
  onBackspace: function(),                  // Called when BACK clicked
  onEnter: function(),                      // Called when ENTER clicked
  letterStatus: object,                     // Object with letter statuses
  disabled: boolean                         // Disable all buttons?
}
```

### Layout
```
Row 1: Q W E R T Y U I O P
Row 2:  A S D F G H J K L
Row 3: BACK Z X C V B N M ENTER
```

### Features
- QWERTY layout
- Three rows (properly staggered)
- Color feedback for letters
- BACK and ENTER control buttons
- Click support
- Disabled state

### Example Usage
```jsx
<Keyboard
  onLetterClick={addLetter}
  onBackspace={removeLetter}
  onEnter={() => submitGuess(currentGuess)}
  letterStatus={letterStatus}
  disabled={gameOver}
/>
```

---

## 5. Timer Component

**File:** `src/components/Timer.js`

### Purpose
Countdown timer with visual feedback.

### Props
```javascript
{
  duration: number,           // Initial duration in seconds (default: 120)
  onTimerEnd: function()      // Called when timer reaches 0
}
```

### Features
- Countdown from configured duration
- MM:SS format display
- Warning animation at <20 seconds
- Pulse effect when low
- Auto-stops at 0
- Cleanup on unmount

### State
```javascript
{
  timeRemaining: number,      // Seconds left
  isWarning: boolean          // <20 seconds?
}
```

### Example Usage
```jsx
<Timer 
  duration={120}
  onTimerEnd={() => handleTimerEnd()}
/>
```

---

## 6. EndScreen Component

**File:** `src/components/EndScreen.js`

### Purpose
Game result screen with score and action buttons.

### Props
```javascript
{
  won: boolean,               // Did user win?
  score: number,              // Final calculated score
  attempts: array,            // Array of all guesses
  secretWord: string,         // The secret word (for loser display)
  username: string,           // Player's username
  timeRemaining: number,      // Seconds remaining (for score)
  onNextRound: function(),    // Called when "Next Round" clicked
  onExit: function()          // Called when "Exit" clicked
}
```

### Features
- Win/Loss message
- Score display with breakdown
- Secret word reveal (only if lost)
- Share emoji grid button
- Clipboard copy feedback
- Next Round button
- Exit Game button

### Share Feature
```javascript
// Generates emoji grid without revealing word
const shareText = `🟩🟨⬜🟩⬜
🟨⬜🟩🟨⬜
...`;

// Copies to clipboard
navigator.clipboard.writeText(shareText);
```

### Example Usage
```jsx
<EndScreen
  won={won}
  score={2.5}
  attempts={guesses}
  secretWord="REACT"
  username="Player1"
  timeRemaining={45}
  onNextRound={handleNextRound}
  onExit={handleExit}
/>
```

---

## 7. useGameLogic Hook

**File:** `src/hooks/useGameLogic.js`

### Purpose
Custom React hook managing all game logic and state.

### Returned State
```javascript
{
  secretWord: string,                 // Current secret word
  guesses: array[{                    // All guesses made
    word: string,
    status: array[string]             // Feedback for each letter
  }],
  currentGuess: string,               // Currently typed word
  gameOver: boolean,                  // Game finished?
  won: boolean,                       // User won?
  score: number,                      // Points earned
  letterStatus: object                // Global letter feedback
}
```

### Returned Functions
```javascript
{
  // Initialize new game
  initializeGame: function(): void
  
  // Submit a guess and check validity
  submitGuess: function(guess: string): boolean
  
  // Add letter to current guess
  addLetter: function(letter: string): void
  
  // Remove last letter from current guess
  removeLetter: function(): void
  
  // Calculate final score with time bonus
  calculateFinalScore: function(timeRemaining: number): number
}
```

### Internal Logic

#### Guess Validation
```javascript
isValidWord(word: string): boolean
// Checks if word exists in WORD_LIST
```

#### Letter Status Calculation
```javascript
getLetterStatus(guess: string): array[string]
// Pass 1: Mark correct positions
// Pass 2: Mark present positions
// Pass 3: Mark absent (remaining)
// Handles Wordle-style duplicate letters
```

#### Scoring
```javascript
calculateFinalScore(timeRemaining: number): number
// Points = 1 (guess) + (time/duration)*5 + (attempts_saved)*0.5
```

### Example Usage
```jsx
const {
  secretWord,
  guesses,
  currentGuess,
  gameOver,
  won,
  score,
  letterStatus,
  initializeGame,
  submitGuess,
  addLetter,
  removeLetter,
  calculateFinalScore
} = useGameLogic();

// Add letter
addLetter('A');

// Remove letter
removeLetter();

// Submit guess
const isValid = submitGuess('HELLO');

// Get final score
const finalScore = calculateFinalScore(45);

// Reset game
initializeGame();
```

---

## 📋 Constants Reference

### gameConfig.js

```javascript
// Game rules
GAME_CONFIG = {
  WORD_LENGTH: 5,                    // Words must be 5 letters
  MAX_ATTEMPTS: 6,                   // Maximum guesses allowed
  TIMER_DURATION: 120                // Seconds for timer
}

// Color definitions
COLORS = {
  CORRECT: '#6aaa64',    // Green - right letter, right position
  PRESENT: '#c9b458',    // Yellow - right letter, wrong position
  ABSENT: '#787c7e',     // Gray - letter not in word
  EMPTY: '#ffffff',      // White - empty tile
  BORDER: '#d3d6da'      // Light gray - tile border
}

// Letter status values
LETTER_STATUS = {
  CORRECT: 'correct',    // Correct position
  PRESENT: 'present',    // Wrong position
  ABSENT: 'absent',      // Not in word
  EMPTY: 'empty'         // No letter (yet)
}
```

### wordList.js

```javascript
// Array of 1000+ valid 5-letter English words
export const WORD_LIST = [
  'ABOUT', 'ABOVE', 'ABUSE', 'ACTOR', ...
  'ZEBRA', 'ZONED', 'ZONES'
]
```

---

## 🎯 Component Integration Example

```jsx
import App from './App';
import LoginScreen from './components/LoginScreen';
import GameBoard from './components/GameBoard';
import EndScreen from './components/EndScreen';
import useGameLogic from './hooks/useGameLogic';
import { GAME_CONFIG } from './constants/gameConfig';

function App() {
  const [gameState, setGameState] = useState('login');
  const [username, setUsername] = useState('');
  const [timeRemaining, setTimeRemaining] = useState(GAME_CONFIG.TIMER_DURATION);

  const {
    secretWord,
    guesses,
    currentGuess,
    gameOver,
    won,
    score,
    letterStatus,
    initializeGame,
    submitGuess,
    addLetter,
    removeLetter,
    calculateFinalScore
  } = useGameLogic();

  const handleStartGame = (playerUsername) => {
    setUsername(playerUsername);
    setGameState('playing');
    setTimeRemaining(GAME_CONFIG.TIMER_DURATION);
    initializeGame();
  };

  const handleTimerEnd = () => {
    if (!gameOver) {
      setGameState('ended');
    }
  };

  const handleSubmitGuess = (guess) => {
    if (guess.length === GAME_CONFIG.WORD_LENGTH) {
      const isValid = submitGuess(guess);
      if (!isValid) {
        alert('Invalid word!');
      }
    } else {
      alert('Word must be 5 letters');
    }
  };

  return (
    <div className="App">
      {gameState === 'login' && (
        <LoginScreen onStartGame={handleStartGame} />
      )}

      {gameState === 'playing' && (
        <GameBoard
          username={username}
          guesses={guesses}
          currentGuess={currentGuess}
          gameOver={gameOver}
          won={won}
          onAddLetter={addLetter}
          onRemoveLetter={removeLetter}
          onSubmitGuess={handleSubmitGuess}
          onTimerEnd={handleTimerEnd}
          letterStatus={letterStatus}
        />
      )}

      {gameState === 'ended' && (
        <EndScreen
          won={won}
          score={calculateFinalScore(timeRemaining)}
          attempts={guesses}
          secretWord={secretWord}
          username={username}
          timeRemaining={timeRemaining}
          onNextRound={handleNextRound}
          onExit={handleExit}
        />
      )}
    </div>
  );
}
```

---

## 🔄 Props Flow Diagram

```
App.js (State Manager)
│
├─→ LoginScreen
│    Props: onStartGame
│    ↓ Callback: setGameState('playing')
│
├─→ GameBoard
│    Props: username, guesses, currentGuess, gameOver, won
│            onAddLetter, onRemoveLetter, onSubmitGuess, onTimerEnd
│    │
│    ├─→ Tile (×30)
│    │    Props: letter, status, isFlipped
│    │
│    ├─→ Keyboard
│    │    Props: onLetterClick, onBackspace, onEnter, letterStatus
│    │
│    └─→ Timer
│         Props: duration, onTimerEnd
│
└─→ EndScreen
     Props: won, score, attempts, secretWord, username, timeRemaining
            onNextRound, onExit
     ↓ Callbacks: 
       - handleNextRound() → reset
       - handleExit() → back to login
```

---

## ✅ Testing Component Props

### Example Test for LoginScreen
```javascript
it('should call onStartGame with username', () => {
  const mockHandler = jest.fn();
  const { getByRole, getByPlaceholderText } = render(
    <LoginScreen onStartGame={mockHandler} />
  );
  
  const input = getByPlaceholderText('Enter your username');
  fireEvent.change(input, { target: { value: 'TestUser' } });
  
  const button = getByRole('button', { name: /start game/i });
  fireEvent.click(button);
  
  expect(mockHandler).toHaveBeenCalledWith('TestUser');
});
```

### Example Test for Tile
```javascript
it('should display correct color for status', () => {
  const { container } = render(
    <Tile letter="R" status="correct" isFlipped={false} />
  );
  
  const tile = container.querySelector('.tile');
  expect(tile).toHaveStyle('background-color: #6aaa64'); // Green
});
```

---

## 📚 Additional Resources

For more detailed information about each component, see:
- Component source code (comments included)
- README.md (full documentation)
- QUICK_START.md (quick reference)
- PROJECT_STRUCTURE.md (architecture overview)

---

**This API Reference covers all components, their props, state, and usage patterns.**
