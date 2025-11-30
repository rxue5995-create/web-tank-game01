# Tank Battle Game

A classic tank battle web game developed with HTML5 Canvas, ready for GitHub Pages deployment.

## 🎮 Game Introduction

This is a classic tank battle game where players control a tank to eliminate all enemies while protecting their base. The game features pixel art style, paying tribute to the classic game "Battle City".

### Game Features

- 🎯 **Classic Gameplay**: Eliminate all enemies to advance to the next level
- 🛡️ **Base Protection**: Protect your base from destruction, infinite respawns when base is intact
- 🗺️ **Diverse Terrain**: Brick walls, steel walls, grass, water and more
- 🎨 **Pixel Style**: Classic 8-bit pixel art design
- ⚡ **Smooth Experience**: 60FPS smooth gameplay
- 📱 **Mobile Support**: Perfect adaptation for phones and tablets with touch controls

## 🎮 Controls

### Desktop
- **Arrow Keys** - Move tank
- **WASD** - Control turret direction
- **Spacebar** - Fire bullets
- **P Key** - Pause/Resume game

### Mobile
- Use virtual buttons at the bottom of the screen
- **Direction Pad** - Move tank
- **WASD Area** - Control turret direction
- **Fire Button** - Fire bullets
- Game automatically adapts to mobile screen size

## 🚀 Quick Start

### Local Play

1. Clone or download this repository
2. Open `index.html` directly in your browser to start playing

### GitHub Pages Deployment

#### Method 1: Via GitHub Web Interface

1. Push your code to a GitHub repository
2. Go to repository **Settings**
3. Find **Pages** in the left menu
4. Under **Source**, select **main** branch (or your main branch)
5. Select **/ (root)** as the folder
6. Click **Save**
7. Wait a few minutes, GitHub will generate your site URL: `https://yourusername.github.io/repository-name/`

#### Method 2: Using gh-pages Branch

1. Create and switch to `gh-pages` branch:
   ```bash
   git checkout -b gh-pages
   ```

2. Place `index.html` in the root directory

3. Commit and push:
   ```bash
   git add index.html
   git commit -m "Deploy to GitHub Pages"
   git push origin gh-pages
   ```

4. Select `gh-pages` branch as source in repository settings

## 📁 Project Structure

```
.
├── index.html          # Main game file (GitHub Pages entry)
├── tank-battle.html    # Game source file
├── README.md          # Project description (Chinese)
└── README.en.md       # Project description (English)
```

## 🎯 Game Rules

1. **Objective**: Eliminate all enemy tanks on the map
2. **Base**: Protect the base at the bottom center, which has 10 health points
3. **Respawn**: Infinite respawns as long as the base is intact
4. **Failure**: Game ends when the base is destroyed
5. **Levels**: Advance to next level after eliminating all enemies, difficulty increases

## 🛠️ Tech Stack

- **HTML5** - Page structure
- **CSS3** - Styling
- **JavaScript** - Game logic
- **Canvas API** - Game rendering

## 📝 Development Notes

### Game Features

- Canvas 2D API for game rendering
- Real-time collision detection system
- AI enemies with auto pathfinding and attack
- Multiple terrain types and obstacles
- Explosion effects and animations

### Browser Compatibility

**Desktop:**
- Chrome/Edge (Recommended)
- Firefox
- Safari
- Other modern browsers

**Mobile:**
- iOS Safari (Recommended)
- Android Chrome (Recommended)
- Other mobile browsers
- Supports both landscape and portrait modes

## 🤝 Contributing

Issues and Pull Requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## 🙏 Acknowledgments

- Tribute to the classic game "Battle City"
- Thanks to all contributors and players

---

**Enjoy the game and protect your base!** 🎮🛡️
