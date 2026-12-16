---
title: "User Interface Design (Advanced)"
weight: 50
draft: false
---

From the very start we knew that we wanted to make a game in the essence of arcade-arena shooters like shellshock. Our cross country has loved playing these types of games as they do not require an incredible amount of skill to get going.

To separate ourselves from the pack we decided to make our arena shooter a ship based game. I decided to start researching other ship based games to understand better how they have gone about the task of transforming the movement and views of a ship to the format of a game. I looked at an extensive list of titles including: world of warships, king of sails, war thunder, assassins creed black flag, and sea of thieves. After watching countless videos of each of these games and listening to the developers talk about their games, we settled on World of Warships as the game we wanted to emulate the most. The reason we went with world of warships is because unlike many of the other games we mentioned it is in the arena shooter category. World of Warships also does the third person very well. However, World of Warships and the other games mentioned do not have a prominent first person component to them, which is something we wanted for our game. Therefore, I looked to games outside of the ship genre for inspiration. Of the games I found, World of tanks suited our desire to have third and first person cameras the most.

![Third person tank game HUD with team health bars highlighted](tank-game-hud.jpg)

![World of Tanks first person gunner view](world-of-tanks-gunner.jpg)

Here I ran into a further problem, I failed to consider that tanks have a single camera, whereas ships have multiple cannons, and more crucially, multiple sides. Part of the reason I failed to recognize this is because the prototypes that I made for our ships all were from a single broadside view (mainly because I am not that talented).

![Pencil sketch of a ship with sails, labelled Max](ship-sketch-1.jpg)

![Pencil sketch of a galleon, labelled Aidan](ship-sketch-2.jpg)

![Pencil sketch of a turtle ship with oars, labelled Ryan](ship-sketch-3.jpg)

To circumvent this problem I came up with a new system where you could switch between the cannons you were firing including onto cannons on the other side of the ship. This new system had the bonus of incentivizing good communication between the third person player and the first person player, as the first person player has a much more limited field of view.

**Code:** [`GunnerRig.cs`, lines 237–257](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/GunnerRig.cs#L237-L257) (added in PR #134)

```csharp {linenos=table,linenostart=237}
if (GameControls.ToggleView.WasPressedThisFrame())
{
    SetDriverViewActive(!_driverViewActive);
}

if (_cannons.Length == 0)
{
    return;
}

bool next = GameControls.NextCannon.WasPressedThisFrame();
bool previous = GameControls.PreviousCannon.WasPressedThisFrame();

if (next)
{
    SetActiveCannon((_activeIndex + 1) % _cannons.Length);
}
else if (previous)
{
    SetActiveCannon((_activeIndex - 1 + _cannons.Length) % _cannons.Length);
}
```

When it came time for me to create our 3d ships in blender, I took inspiration from the galleon that I made in the second image, and the original game that inspired the project, Shellshock. Shellshock has a simple style that works well for a browser based game, with the added bonus of making the game run better.

![Shell Shockers gameplay showing its simple low poly style](shellshock-gameplay.jpg)

![Close up of the low poly galleon model in Blender](blender-galleon-closeup.png)
