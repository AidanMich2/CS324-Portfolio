---
title: "Quality (Advanced)"
weight: 50
draft: false
---

The highlights of our code base is our testing infrastructure, and commenting system. Early on in the project I had many issues with understanding the code that either Claude wrote, or was written on the end of my teammates. To fix this problem I created a commenting format that I gave to Claude, and had it refactor all of the comments on the project, to match that format. I also asked Claude on a broader scale to refactor the codebase numerous times to make it more legible.

As part of Sebastian and my attempts to make our code more understandable, Sebastian and I leaned heavily on Claude’s ability to synthesise changes made during a pull request, and turn that into understandable English language.

![A pull request description summarising the change in plain English](pr-description.png)

Outside of efforts to make our code more readable, I also sought to make our code more efficient, in the sense that useful scripts could be abstracted out. Much of this abstraction has to do with the ship, and its many classes. The different classes of ships are based on the same original shippy prefab, and its original scripts. The stats and attributes of the different types of ships are largely dictated by one central file shipconfig utilizing an enum for the different classes.

**Code:** [`ShipHealth.cs`, lines 61–66](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/ShipHealth.cs#L61-L66) (config lookup added in PR #149)

```csharp {linenos=table,linenostart=61}
// Fallback only reached if _config is left unassigned on a prefab -
// every real ship should have one, but a missing reference should
// still leave the ship with sane health rather than zero/dead.
public float MaxHealth => _config != null ? _config.MaxHealth : 100f;

public ShipType ShipType => _config != null ? _config.ShipType : ShipType.Shotgun;
```

![The ShipType enum in ShipConfig.cs](shiptype-enum-2.png)

For future quality of changes, QOL for the users. I would like to add some of the things I learned from my three player play test of the game. For one, a tutorial for the game would definitely help in the future. I would not want the tutorial to be overly long or complex, as to create friction between when you boot up the game and actually get to play. Rather I would create small pop ups during your first life in the game, informing you of different keybinds and hints.

While I like the artstyle when you actually play the game, our initial plans were for a low-poly, io, browser game, type style and I think we did that quite well. I would like to change the format and font of the respawn UI screen, and ship selector respawn page, to fit that low-poly look, and make the entire game more thematically cohesive.

There remains some jankiness in the game, but I am quite proud of the level that we were able to get it to. Having played the game myself against my friends I have found the game to be enjoyable even in its quite bare state. I do believe the foundations are solid, and we could take the idea a lot farther if we wished to. I know initially during our ideation phase, we had visions of making the game an extraction shooter with resources, and I have always loved that idea. Either way, I now have garnered enough prowess in Unity and Blender that I feel like the next time I create a game, I will be able to take what I did here to create even better foundations in the future!
