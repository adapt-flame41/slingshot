<div align="center">

# 🪐 Slingshot

**Fly through space, grab energy orbs, and bend gravity to your advantage.**

[![Play Now](https://img.shields.io/badge/▶_Play_Now-live_demo-7be0cf?style=for-the-badge)](https://adapt-flame41.github.io/slingshot/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Built with Claude](https://img.shields.io/badge/Built_with-Claude_AI-b58cff?style=flat)

</div>
<img width="947" height="408" alt="image" src="https://github.com/user-attachments/assets/98198b17-d763-4de5-994d-6bb9a11e97c1" />

## About

Slingshot is a browser game built with plain HTML, CSS and JavaScript. You pilot a small ship, collect glowing orbs to refuel, and avoid purple gravity wells that pull you toward a deadly core. No installs, no libraries, and it runs on desktop and phones.

## Features

- **Real gravity physics.** Each well pulls harder the closer you get.
- **Fuel management.** Thrusting burns fuel, and orbs refill it.
- **Slingshot bonus.** Skim close to a well and you slowly refuel, so risk is rewarded.
- **Rising difficulty.** More wells appear as you score, and later they drift.
- **Works everywhere.** Keyboard controls on desktop and on-screen buttons on touch devices.
- **Pause, sound toggle and saved best score.**

## How to play

| Action | Keyboard | Touch |
|---|---|---|
| Turn | Left and right arrows, or A and D | Left and Right buttons |
| Thrust | Up arrow or W | Thrust button |
| Pause | P or Esc | Pause button |

Collect orbs to refuel. Touching a well's dark core ends the run, and running out of fuel for too long does too.

## Run it locally

```bash
git clone https://github.com/adapt-flame41/slingshot.git
cd slingshot
# open index.html in your browser
```

No build step is needed.

## How it works

- **Game loop** with `requestAnimationFrame` and delta time, so speed stays steady on any device.
- **Physics:** gravity strength is proportional to 1 / distance², and collisions are simple distance checks.
- **Rendering:** everything is drawn on an HTML5 `<canvas>`.

## How I learned
-This is my first project. I worked with Claude AI as a coding assistant. I chose the idea, tested the game, fixed deployment problems (a 404 error, renaming the file to index.html, publishing the branch) and set up GitHub Pages myself. I also went through the code to understand how the game loop and gravity work.

## What I learned

-  how GitHub Pages works
-  what a game loop is
-  how Git commits and pushes work.

## Roadmap

- [ ] Shield power-up
- [ ] New hazards
- [ ] Online high-score table

## Credits

Built by [adapt-flame41](https://github.com/adapt-flame41) with help from Claude (Anthropic).
