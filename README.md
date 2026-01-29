# Language Learning App - Refactored

A beautiful, modular language learning application with spaced repetition system (SRS) for effective vocabulary acquisition.

## 🎯 Features

- **Spaced Repetition System (SRS)** - Smart algorithm that schedules reviews based on your performance
- **Visual Progress Indicators** - Color-coded status badges (Mastered, Learning, New, Due)
- **Multiple Word Sets** - Organize vocabulary by topic, language, or difficulty
- **Custom Forms** - Add conjugations, plurals, or any word variations
- **Search & Filter** - Quickly find words across all sets
- **Statistics Dashboard** - Track your learning progress
- **Undo Functionality** - Recover from accidental deletions
- **Keyboard Shortcuts** - Efficient navigation and actions
- **Mobile Responsive** - Works seamlessly on all devices
- **Firebase Sync** - Your data persists across sessions and devices

## 📁 Project Structure

```
language-learning-app/
├── index.html              # Main HTML file
├── src/
│   ├── app.js             # Main application orchestrator
│   ├── state.js           # Centralized state management
│   ├── srs.js             # Spaced repetition algorithm
│   ├── storage.js         # Firebase persistence layer
│   ├── components.js      # UI rendering and DOM manipulation
│   ├── revision.js        # Quiz/revision session logic
│   └── utils.js           # Common utility functions
├── styles/
│   └── main.css           # All styles (beautiful design!)
└── README.md              # This file
```

## 🏗️ Architecture

### Modular Design

Each module has a single responsibility:

- **state.js** - Single source of truth for all app data
- **srs.js** - Pure functions for SRS calculations
- **storage.js** - Firebase CRUD operations
- **components.js** - DOM rendering and user interactions
- **revision.js** - Quiz session management
- **utils.js** - Reusable helper functions
- **app.js** - Ties everything together

### Data Flow

```
User Action → app.js → Update state.js → Trigger observers → components.js re-renders
                    ↓
                storage.js saves to Firebase
```

## 🚀 Getting Started

### Option 1: Run Locally (Simplest)

1. Download all files
2. Open `index.html` in your browser
3. That's it! The app works immediately with Firebase cloud sync

### Option 2: Host Online

#### Firebase Hosting (Recommended)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

#### GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Enable Pages in Settings → Pages
4. Visit your site at `https://username.github.io/repo-name`

#### Netlify/Vercel
1. Drag and drop the folder
2. Instant deployment!

## ⌨️ Keyboard Shortcuts

### General
- `s` - Create new word set
- `r` - Start revision session
- `e` - Export data
- `i` - Import data
- `?` - Show help

### Word Set Actions (when focused)
- `n` - Add new word
- `f` - Add new form/column
- `d` - Delete set
- `↑` / `↓` - Navigate between sets
- `Tab` / `Shift+Tab` - Navigate sets

### During Revision
- `Enter` - Submit answer

## 🎨 Status Indicators

- 🟢 **Mastered** - Fully learned (correct 3+ times)
- 🟡 **Learning** - In progress (some correct answers)
- ⚫ **New** - Not yet studied
- 🔴 **Due** - Needs review now

## 🔧 Configuration

Click "Settings" to adjust SRS parameters:

- **Consecutive Correct Required** - How many times you must answer correctly to master a word (default: 3)
- **Initial Delay** - First review interval in hours (default: 0.1 = 6 minutes)
- **Delay Decay Rate** - How much the interval grows each time (default: 2.0 = doubles)
- **Delay Size Cap** - Maximum interval in hours (default: 1000 = ~41 days)

## 💾 Data Management

### Export
Creates a JSON file with all your data. Use this for:
- Backups
- Sharing word sets
- Moving between devices

### Import
Load data from a JSON export file. Existing data will be merged.

### Firebase Sync
All data automatically syncs to Firebase Firestore:
- Persistent across browser sessions
- Access from multiple devices
- Offline support (Firebase handles this)

## 🔐 Security Note

The Firebase API key is visible in the code. This is **normal** for web apps - Firebase API keys are designed to be public. However, you should configure Firebase Security Rules:

```javascript
// In Firebase Console → Firestore → Rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Option 1: Require authentication
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
    
    // Option 2: Public access (current setup)
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

## 🛠️ Development

### Adding New Features

1. **Update state.js** if you need new state
2. **Add logic** to appropriate module (srs.js, storage.js, etc.)
3. **Update components.js** for UI changes
4. **Wire it up** in app.js

### Code Style

- **Pure functions** where possible (especially in srs.js)
- **Single responsibility** - each function does one thing
- **Modular imports** - only import what you need
- **Descriptive names** - code should be self-documenting

### Debugging

The app exposes some functions to the window for debugging:

```javascript
// In browser console:
window.app.getAllWordSets()  // See all data
window.app.renderApp()        // Force re-render
window.app.getFocusedSet()    // Check current focus
```

## 📊 Technical Details

### State Management
Uses observer pattern - components subscribe to state changes and auto-update

### SRS Algorithm
Based on proven spaced repetition principles:
- Correct answers → longer intervals
- Incorrect answers → reset to beginning
- Exponential growth with configurable cap

### Storage
- **Primary**: Firebase Firestore (cloud database)
- **Backup**: JSON export/import
- **Future**: Could add localStorage fallback

### Performance
- **Efficient rendering**: Only updates changed parts
- **Event delegation**: Single listeners for multiple elements
- **Debounced search**: Waits for user to stop typing

## 🤝 Collaboration Tips

### Uploading for Updates

When you want me to make changes:

1. Upload all files in `src/` folder
2. Include `index.html` and `styles/main.css`
3. Describe what you want changed

I can:
- Read all files simultaneously
- Understand dependencies
- Make coordinated changes across files
- Add new features spanning multiple modules

### Version Control

Use Git! Example workflow:
```bash
git init
git add .
git commit -m "Initial refactored version"

# After changes:
git add .
git commit -m "Added feature X"
git push
```

## 🐛 Known Limitations

- Single undo only (not full undo history)
- No collaboration features (single user)
- No offline mode indicator
- No audio/pronunciation support (yet!)

## 🔮 Future Enhancements

Prioritized improvements:

1. **Audio Support** - Text-to-speech or recordings
2. **Image Attachments** - Visual learning
3. **Multiple Answer Types** - Multiple choice, listening, etc.
4. **Statistics History** - Graphs and trends
5. **Shared Word Sets** - Import community sets
6. **Tags & Categories** - Better organization
7. **Daily Streak** - Gamification

## 📝 License

MIT License - Feel free to use, modify, and share!

## 💡 Tips for Best Results

1. **Start small** - Create 10-20 word sets first
2. **Review daily** - Consistency is key
3. **Honest answers** - Don't mark correct if you hesitated
4. **Add context** - Use the source field for mnemonics
5. **Export regularly** - Back up your progress

## 🆘 Troubleshooting

### App won't load
- Check browser console for errors
- Ensure internet connection (Firebase needs it)
- Try clearing browser cache

### Data not saving
- Check Firebase console for quota limits
- Verify API key is correct
- Check browser's local storage permissions

### Performance issues
- Export and import to clean up data
- Close other tabs
- Check number of words (1000+ may be slow)

---

**Happy Learning!** 🎓✨

For questions or issues, please open an issue on GitHub or contact the developer.
