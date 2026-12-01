# Shooting Dodge — Browser Game

A 3D browser game I built for university coursework. Move around the arena, dodge enemies, and shoot to survive as the levels become harder.

## Features
- Multiple levels with increasing difficulty, different enemies, and weapon mechanics
- Repair pickups, scoring, and rankings
- Instructions, registration, login, and profile pages
- Accessibility options such as high contrast, larger text, and reduced effects
- JSON configuration for levels, enemies, weapons, and difficulty

## Built with
HTML, CSS, vanilla JavaScript (ES modules), JSON, and Babylon.js for the 3D scene.

## Run locally
```bash
git clone https://github.com/emmanuelpam03/Coursework1.git
cd Coursework1
python3 -m http.server 8000
```
Open **http://localhost:8000**. A local server helps the browser load JavaScript modules and JSON files correctly.

## Project structure
- `index.html` and `game.html`: home and gameplay
- `instructions.html`, `rankings.html`, and account pages: supporting screens
- `js/`: gameplay, UI, audio, input, and browser storage
- `data/`: level, enemy, weapon, and difficulty settings

**Note:** Accounts and scores use browser storage, not production authentication. Don't enter real passwords; data is local to your browser.

## What I learned
This project helped me organise JavaScript into modules, combine game logic with a 3D scene, and test usability and accessibility alongside gameplay.

[Source code](https://github.com/emmanuelpam03/Coursework1) · [Portfolio](https://emmanuelpam.work)
