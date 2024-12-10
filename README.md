# LHC - Physics-Themed 2048 Game

A physics-themed version of the popular 2048 puzzle game, where you collide elementary particles to generate the Higgs Boson! This game combines the addictive gameplay of 2048 with particle physics concepts, making it both fun and educational.

**Play it here:** [http://tropicalamoeba.com/LHC](http://tropicalamoeba.com/LHC)

## 🎮 Game Overview

LHC (Large Hadron Collider) is a physics-themed fork of the classic 2048 game. Instead of merging numbers, you're colliding elementary particles in a particle accelerator to create more complex particles, ultimately aiming to generate the elusive Higgs Boson!

### How to Play

- Use **arrow keys** (or swipe on mobile) to accelerate particles
- When two particles of the same type collide, they **annihilate and generate a new particle**
- Your goal is to create the **Higgs Boson** (the equivalent of reaching 2048)
- The game continues even after reaching the Higgs Boson - keep going for higher scores!

## 🔬 Particle Physics Theme

The game features a progression through fundamental particles in physics:

| Value | Particle Name |
|-------|---------------|
| 2 | Electron |
| 4 | Electron Neutrino |
| 8 | Muon |
| 16 | Muon Neutrino |
| 32 | Tau |
| 64 | Tau Neutrino |
| 128 | Gluon |
| 256 | Photon |
| 512 | Z Boson |
| 1024 | W Boson |
| 2048 | **Higgs Boson** 🎉 |

*Note: Quarks are on holiday with Muster Mark, so they won't appear in this version!*

## 🚀 Features

- **Physics-themed gameplay** with real particle names
- **Mobile-friendly** with touch/swipe controls
- **Local score tracking** with best score persistence
- **Responsive design** that works on all devices
- **Smooth animations** and particle collision effects
- **Educational content** about elementary particles

## 🛠️ Technical Details

### Project Structure
```
LHC/
├── index.html              # Main HTML file
├── js/                     # JavaScript game logic
│   ├── application.js      # Game initialization
│   ├── game_manager.js     # Core game mechanics
│   ├── grid.js            # Grid management
│   ├── tile.js            # Tile/particle objects
│   ├── html_actuator.js   # UI rendering
│   ├── keyboard_input_manager.js  # Input handling
│   └── local_score_manager.js     # Score persistence
├── style/                  # Styling and themes
│   ├── main.css           # Main stylesheet
│   ├── main.scss          # SCSS source
│   └── fonts/             # Custom fonts
└── meta/                   # App icons and metadata
```

### Technologies Used
- **Pure JavaScript** - No external dependencies
- **CSS3** with animations and responsive design
- **HTML5** with mobile-optimized viewport
- **SCSS** for maintainable styling
- **Local Storage** for score persistence

## 🎯 Installation & Setup

### Option 1: Play Online
Simply visit [http://tropicalamoeba.com/LHC](http://tropicalamoeba.com/LHC) to play directly in your browser.

### Option 2: Run Locally
1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. Start colliding particles!

```bash
# Clone the repository
git clone https://github.com/your-username/LHC.git

# Navigate to the project directory
cd LHC

# Open in browser (or simply double-click index.html)
open index.html
```

## 🎮 Controls

- **Desktop**: Use arrow keys (↑ ↓ ← →)
- **Mobile**: Swipe in the desired direction
- **Touch**: Tap and drag on touch devices

## 🏆 Game Mechanics

- **Starting particles**: 2 random particles (Electron or Electron Neutrino)
- **Collision**: Two identical particles merge into the next particle in the sequence
- **Scoring**: Points equal to the value of the merged particle
- **Game Over**: When the grid is full and no moves are possible
- **Victory**: Achieved when you create the Higgs Boson (2048)

## 🤝 Contributing

Contributions are welcome! This project is a fork of the original 2048 game by Gabriele Cirulli, with physics theming by TropicalAmoeba.

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Ideas for Contributions
- Add more particle types or physics concepts
- Improve mobile responsiveness
- Add sound effects for particle collisions
- Implement particle physics animations
- Add educational tooltips about each particle
- Create different difficulty modes

## 📜 License

This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.

## 🙏 Acknowledgments

- **Original 2048**: [Gabriele Cirulli](http://gabrielecirulli.com) - Creator of the original 2048 game
- **1024**: [Veewo Studio](https://itunes.apple.com/us/app/1024!/id823499224) - Inspiration for 2048
- **Threes**: [Asher Vollmer](http://asherv.com/threes/) - Conceptual inspiration
- **Physics Theme**: TropicalAmoeba - Physics theming and particle mechanics
- **Contributors**: Thanks to all contributors who helped improve the original 2048 game

## 🔗 Links

- **Play Online**: [http://tropicalamoeba.com/LHC](http://tropicalamoeba.com/LHC)
- **Original 2048**: [http://gabrielecirulli.github.io/2048/](http://gabrielecirulli.github.io/2048/)
- **Physics Education**: Learn more about particle physics at [CERN](https://home.cern/science/physics)

---

*"Collide these elementary particles and generate the Higgs Boson!"* 

*Just for those who like physics to have fun.* 🧬⚛️
