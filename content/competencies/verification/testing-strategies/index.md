---
title: "Testing Strategies"
weight: 10
draft: false
---

My responsibility was to test the scripts for the ships themselves. I created three test files with 21 total unit tests. There are 3 tests for the Cannonball script, 11 tests covering the cubegun, 5 tests covering shiphealth. At points throughout the project I have also created a TargetDamageLogger, which I can implement to determine if an object has been hit, and for how much damage. This is used to ensure that certain play features are working correctly.

**Code:** [`CannonballTests.cs`, lines 6–33](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Tests/EditMode/CannonballTests.cs#L6-L33) (added in PR #137)

```csharp {linenos=table,linenostart=6}
public class CannonballTests
{
    private const ulong ShipA = 1;
    private const ulong ShipB = 2;

    [Test]
    public void ABallFromShipADoesNothingToShipA()
    {
        Assert.IsTrue(Cannonball.IsOwnShip(hasFiringShip: true, firingShipNetworkObjectId: ShipA, hitShipNetworkObjectId: ShipA));
    }

    [Test]
    public void ABallFromShipADamagesShipB()
    {
        Assert.IsFalse(Cannonball.IsOwnShip(hasFiringShip: true, firingShipNetworkObjectId: ShipA, hitShipNetworkObjectId: ShipB));
    }

    [Test]
    public void ABallWithNoRecordedFiringShipNeverCountsAsASelfHit()
    {
        // Defensive case: if Launch was never called with a firing ship
        // (shouldn't happen in practice, but hasFiringShip exists
        // specifically to make that state explicit rather than treating
        // a zero id as a real ship), every hit should register as a
        // real hit, not silently as a self-hit.
        Assert.IsFalse(Cannonball.IsOwnShip(hasFiringShip: false, firingShipNetworkObjectId: 0, hitShipNetworkObjectId: ShipA));
    }
}
```

**Code:** [`TargetDamageLogger.cs`, lines 20–33](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/TargetDamageLogger.cs#L20-L33) (added in PR #134)

```csharp {linenos=table,linenostart=20}
private void OnEnable()
{
    _target.Damaged += LogDamage;
}

private void OnDisable()
{
    _target.Damaged -= LogDamage;
}

private void LogDamage(float amount)
{
    Debug.Log($"{name} took {amount} damage", this);
}
```

![Table of line coverage per file for code I wrote](coverage-table.png)

Claude whipped up this nifty table with the percentage of lines covered for the codebase (the server entry, and respawner I did not have a part in). However, these percentages don't paint a great picture, the important information is that every static function within my codebase is fully covered.
