# 🎮 Fun Games

A collection of fun, browser-based mini-games built with plain HTML, CSS, and JavaScript. No frameworks, no build tools, no installation — just open and play.

---

## 🕹️ Games

| Game | Description |
|------|-------------|
| 🏆 **Point Count** | Multiplayer score tracker. Add players, choose Single / Double / Triple / Quadruple points, and crown a winner. |
| 🎲 **Dice Roller** | Roll up to 5 dice at once across 7 types — D4, D6, D8, D10, D10%, D12, D20. Tracks roll history. |
| 🔢 **Number Picker** | Two modes — Random Picker (lotto machine picks numbers for you) and Guessing Game (guess before the reveal). |
| 🪙 **Coin Flip** | A 3D coin with a real arc-throw physics animation. Customize the two sides with any names. Tracks flip history. |
| ✂️ **Rock Paper Scissors** | Three modes — Watch (computer throws solo), vs CPU (play against the computer), and 2 Players (secret picks, then reveal). Full countdown with animated SVG hands. |
| 👆 **Just A Click** | Two modes — Zen (click a big button endlessly, tracks CPS and milestones) and Chase It (tap a button that pops up randomly on screen before it disappears). |

---

## 🚀 Getting Started

No setup needed. Just download the files and open `index.html` in any browser.

```bash
git clone https://github.com/hetal-web/fun-games.git
cd fun-games
open index.html
```

---

## 📁 File Structure

```
fun-games/
├── index.html              # Home — game selection screen
├── style.css               # Shared styles for the home screen
├── point_logs.html         # Point Count game
├── dice_roller.html        # Dice Roller game
├── number_guesser.html     # Number Picker game
├── coin_flip.html          # Coin Flip game
├── rock_paper_scissors.html # Rock Paper Scissors game
└── just_a_click.html       # Just A Click game
```

---

## 🛠️ Built With

- **HTML5** — structure and game logic
- **CSS3** — animations, transitions, dark theme
- **Vanilla JavaScript** — all game logic, no libraries
- **Google Fonts** — Space Grotesk + Nunito
- **Tabler Icons** — icon set (CDN)

---

## 🌐 Deploying

This project is static — no server or build step required.

**Netlify** (easiest) — drag and drop the folder at [netlify.com](https://netlify.com)

**GitHub Pages:**
1. Push to GitHub
2. Go to repo → Settings → Pages
3. Source: Deploy from branch → `main` → `/ (root)`
4. Your site goes live at `https://hetal-web.github.io/fun-games`

---

## 📋 Roadmap

Games still to be built:
- 🃏 Pick a Card
- 🔤 Random Alphabet
- 🎨 Color Chase

---

## 📄 License

MIT — free to use, modify, and share.