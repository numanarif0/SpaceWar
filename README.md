# SpaceWar

**A top-down space shooter built with C# and Windows Forms.** Fly your ship, dodge meteors and clear four waves of increasingly tough enemies, ending with a boss.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6?style=flat-square&logo=windows&logoColor=white)

---

## Gameplay

| Level | Enemy | Health | Speed | Level bonus |
|---|---|---|---|---|
| 1 | Basic enemy | 50 | 3 | 20 |
| 2 | Fast enemy | 50 | 5 | 30 |
| 3 | Strong enemy | 100 | 2 | 50 |
| 4 | Boss | 80 | 4 | 100 |

- Clear every enemy on the screen to advance to the next level.
- Meteors fall throughout the game and damage the ship on impact.
- Clearing a level adds its bonus plus the ship's remaining health to the score.
- When the ship's health reaches zero the game ends and the score is saved to the scoreboard.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move, diagonals included |
| `Space` | Shoot |

## Design

The game is organized around small classes with inheritance:

```
Enemy (base)
├── BasicEnemy
├── FastEnemy
├── StrongEnemy
└── BossEnemy

Spaceship · Bullet · Meteor · CollisionDetector · Game
GameScreen (game loop) · MainForm (menu) · ScoreboardForm (scores in scoreboard.txt)
```

## Getting started

**Requirements:** Windows and the .NET 8 SDK (or Visual Studio 2022).

```bash
git clone https://github.com/numanarif0/SpaceWar.git
cd SpaceWar/SpaceWar
dotnet run
```

Or open `SpaceWar/SpaceWar.sln` in Visual Studio and press F5.

---

<sub>Developed by [Numan Arif Deniz](https://github.com/numanarif0) as a course project.</sub>
