# Snake

The classic snake game for Android, made in Unity, with swipe controls, three speeds, and a flat, colourful look.

Published on Google Play as `com.ag.snake`.

<p align="center">
  <img src="Assets/Kampan/Snimka_obrazovky_2016-07-02-11-40-19-864.jpeg" width="24%" alt="Main menu with high score" />
  <img src="Assets/Kampan/Snimka_obrazovky_2016-07-02-11-40-43-256.jpeg" width="24%" alt="Snake on a purple background" />
  <img src="Assets/Kampan/Snimka_obrazovky_2016-07-02-11-41-34-464.jpeg" width="24%" alt="Snake on a green background" />
</p>

## Gameplay

- **Swipe** up, down, left, or right to turn. The snake cannot reverse into itself.
- **Eat the fruit** to grow and score a point. The fruit spins (iTween) so it is easy to spot.
- **Game over** when the snake hits the edge of the screen or its own body.
- **Three difficulty levels** that change the snake's speed (one step every 0.2, 0.12, or 0.07 seconds). The choice is remembered.
- **High score** saved on the device.
- A random background colour for every game, an eating sound, and particles on game over.
- An interstitial ad after every fourth game (Google Mobile Ads).

## Project

| | |
| --- | --- |
| Engine | Unity 5.3.5f1 |
| Platform | Android |
| Language | C# |
| Plugins | Google Mobile Ads, iTween |

| Script | What it does |
| --- | --- |
| `Snake.cs` | Swipe input, movement on a timer, growing, collisions |
| `Fruit.cs`, `FruitTween.cs` | Fruit placement and its spin animation |
| `MenuManager.cs` | Menu, difficulty, high score, rate button |
| `Score.cs` | Score display |
| `RandomColor.cs` | Background colour per game |
| `AdManager.cs` | Interstitial ads |

The game scene is `Assets/Scenes/GameScene.unity`.

## Opening the project

1. Install **Unity 5.3** (5.3.5f1) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive). Newer versions can open it after an automatic upgrade, but the bundled Google Mobile Ads plugin may need updating.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/GameScene.unity` and press Play. Drag with the mouse to swipe.

To build your own version, replace the ad unit ID in `Assets/Scripts/AdManager.cs` with your own and sign with your own keystore.
