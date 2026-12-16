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
