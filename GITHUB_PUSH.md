# 🚀 GitHub Push Instructions for Bulls & Bears Game

## Prerequisites
- **Git** must be installed on your system
- **GitHub account** with access to https://github.com/internship-league/team9

---

## ⚠️ IMPORTANT: Install Git First!

If `git --version` returns an error, Git is not installed.

### Install Git for Windows:
1. Download: https://git-scm.com/download/win
2. Run installer (accept defaults)
3. **RESTART PowerShell/Terminal completely**
4. Verify installation:
   ```powershell
   git --version
   ```
   Should output: `git version X.XX.X.windows.X`

---

## 📋 Step-by-Step Instructions

### Step 1: Configure Git (One-Time)
```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

**Example:**
```powershell
git config --global user.name "John Developer"
git config --global user.email "john@example.com"
```

### Step 2: Navigate to Project
```powershell
cd "c:\Users\mugga\Desktop\first\bulls-bears-game"
```

### Step 3: Initialize Git Repository
```powershell
git init
```
   
### Step 4: Add All Files
```powershell
git add .
```

### Step 5: Create Initial Commit
```powershell
git commit -m "Initial commit: Bulls & Bears Wordle game - React frontend with QWERTY keyboard, responsive design, and game logic"
```

### Step 6: Add GitHub Remote
```powershell
git remote add origin https://github.com/internship-league/team9.git
```

### Step 7: Rename Branch to Main
```powershell
git branch -M main
```

### Step 8: Push to GitHub
```powershell
git push -u origin main
```

---

## 🔐 Authentication Methods

When you run `git push`, you'll be prompted for credentials. Choose one:

### Option A: GitHub CLI (Easiest) ⭐
1. Install: https://cli.github.com/
2. Run:
   ```powershell
   gh auth login
   ```
3. Select `HTTPS` when prompted
4. Authorize in browser
5. Retry `git push`

### Option B: Personal Access Token
1. Visit: https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a name: `Bulls Bears Push`
4. Select scopes:
   - ☑️ repo (all)
   - ☑️ workflow
5. Copy the token
6. When `git push` prompts for password, **paste the token**

### Option C: SSH Key
1. Generate key:
   ```powershell
   ssh-keygen -t ed25519 -C "your.email@example.com"
   ```
2. Press Enter for all prompts (use defaults)
3. Display key:
   ```powershell
   cat ~/.ssh/id_ed25519.pub
   ```
4. Copy the entire output
5. Visit: https://github.com/settings/keys
6. Click "New SSH key"
7. Paste and save
8. Update remote URL:
   ```powershell
   git remote set-url origin git@github.com:internship-league/team9.git
   ```
9. Retry `git push`

---

## ✅ Verify Success

After the push completes successfully:

1. Visit: https://github.com/internship-league/team9
2. You should see:
   - ✅ All source files in `src/`
   - ✅ Public folder
   - ✅ README.md
   - ✅ package.json
   - ✅ .gitignore
   - ✅ Documentation files

---

## 🐛 Troubleshooting

### "fatal: not a git repository"
```powershell
git init
git add .
git commit -m "Initial commit"
```

### "fatal: remote origin already exists"
```powershell
git remote remove origin
git remote add origin https://github.com/internship-league/team9.git
```

### "fatal: 'origin' does not appear to be a 'git' repository"
```powershell
git remote add origin https://github.com/internship-league/team9.git
```

### Authentication failed
- Make sure your token has `repo` scope
- Or switch to GitHub CLI authentication
- Or set up SSH key

### Files not showing up
```powershell
git add .
git status                    # Verify files are staged
git commit -m "Add files"
git push origin main
```

---

## 📝 Complete One-Liner (Copy & Paste)

If you want to do everything at once:

```powershell
cd "c:\Users\mugga\Desktop\first\bulls-bears-game"; git init; git add .; git commit -m "Initial commit: Bulls & Bears Wordle game"; git remote add origin https://github.com/internship-league/team9.git; git branch -M main; git push -u origin main
```

**But make sure Git is installed and configured first!**

---

## 📦 What Gets Pushed

**Included:**
- ✅ `src/components/` - All React components
- ✅ `src/hooks/` - Game logic
- ✅ `src/constants/` - Configuration and word list
- ✅ `src/styles/` - CSS files
- ✅ `public/` - HTML
- ✅ `package.json` - Dependencies
- ✅ `.gitignore` - Excluded files
- ✅ `README.md` - Documentation

**Excluded (in .gitignore):**
- ❌ `node_modules/` - Dependencies (too large)
- ❌ `build/` - Production build
- ❌ `.env` files - Environment variables
- ❌ IDE config files

---

## 🎮 Game Features Pushed

✨ **Components:**
- LoginScreen - Username input
- GameBoard - 6x5 grid with color feedback
- Tile - Individual letter tiles
- Keyboard - On-screen QWERTY keyboard
- Timer - 120-second countdown
- EndScreen - Game results and sharing

📊 **Game Logic:**
- Wordle-style letter feedback
- Duplicate letter handling
- Word validation (1000+ words)
- Scoring system (base + time + efficiency bonuses)
- State management with React hooks

🎨 **Design:**
- Responsive layout (mobile, tablet, desktop)
- Color-coded feedback (green/yellow/gray)
- Smooth animations
- Touch-friendly interface

---

## 🔗 Related Resources

- React Docs: https://react.dev
- Git Guide: https://git-scm.com/doc
- GitHub Docs: https://docs.github.com
- Markdown Syntax: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

---

## 💡 Tips

- Always run `git status` before committing to see what will be pushed
- Use descriptive commit messages
- Push frequently (don't wait until the end)
- Check `.gitignore` to avoid pushing unwanted files
- Use `git log` to see commit history

---

**Ready to push? Make sure Git is installed, then run the 8 steps above!** 🚀
