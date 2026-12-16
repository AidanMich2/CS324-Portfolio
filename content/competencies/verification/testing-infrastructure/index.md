---
title: "Testing Infrastructure"
weight: 20
draft: false
---

There are many different types of tests that our project runs, but the most important for me were our unit tests that were built into Unity's infrastructure. When I make changes to the codebase or to a prefab within unity, I can click a single button in unity and it will run 52 tests to check the basic functionality and physics of our ship. This proved to be a great time saver as whenever it caught an issue (usually related to the cannonballs physics), I could quickly catch it and work on a change.

**Code:** [`CubeGunTests.cs`, lines 12–28](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Tests/EditMode/CubeGunTests.cs#L12-L28) (added in PR #137)

```csharp {linenos=table,linenostart=12}
[TestCase(0f, ArcHalfAngle)]
[TestCase(45f, ArcHalfAngle)]
[TestCase(-45f, ArcHalfAngle)]
[TestCase(ArcHalfAngle, ArcHalfAngle)]
[TestCase(-ArcHalfAngle, ArcHalfAngle)]
public void YawInsideTheArcPassesThrough(float yaw, float arcHalfAngle)
{
    Assert.AreEqual(yaw, CubeGun.ClampYaw(yaw, arcHalfAngle));
}

[TestCase(90f, ArcHalfAngle, ArcHalfAngle)]
[TestCase(-90f, ArcHalfAngle, -ArcHalfAngle)]
[TestCase(1000f, ArcHalfAngle, ArcHalfAngle)]
public void YawOutsideTheArcClampsToTheEdge(float yaw, float arcHalfAngle, float expected)
{
    Assert.AreEqual(expected, CubeGun.ClampYaw(yaw, arcHalfAngle));
}
```

In order to properly make the change, I often had Claude write up output lines whenever something would occur. For instance if I were to shoot an object while playtesting the game, it would output a line to the terminal as soon as I hit that object, with the name of the object and the name of the object it was hit by. These proved invaluable for bug fixing, especially with the finicky cannons.
