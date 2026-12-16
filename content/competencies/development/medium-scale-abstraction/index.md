---
title: "Medium-Scale Abstraction"
weight: 10
draft: false
---

The medium scale abstraction that I contributed to the code comes in the form of the ship classes. Our game has three different classes of ship: Rammer, Shotgun, and Sniper (shippy). The three classes have different rendering models and different stats. Mechanically the way the different ships work is through the same universal scripts: ShipConfig, CubeBoatController, etc.

![The ShipType enum in ShipConfig.cs: Shotgun, Rammer, Sniper](shiptype-enum.png)

![ShipConfig's serialized fields: ship type, max health and motion stats](shipconfig-fields.png)

Inside of these scripts there is an enum to select what ship type the user is playing with, and separate fields initialized for each ship. Inside of the unity menu each ship is its own prefab and has fields where the unique ship model can be placed into.

**Code:** [`ShipConfig.cs`, lines 5–32](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/ShipConfig.cs#L5-L32) (added in PR #149)

```csharp {linenos=table,linenostart=5}
/// <summary>
/// Which of the three ship archetypes a ShipConfig describes. Purely
/// informational right now (e.g. for a future ship-select UI) - nothing
/// branches on it yet, since CubeBoatController and ShipHealth are
/// already archetype-agnostic and read everything from the config's
/// stats instead.
/// </summary>
public enum ShipType
{
    Shotgun,
    Rammer,
    Sniper,
}

/// <summary>
/// Data-driven hull and movement stats for one ship archetype. Every
/// ship prefab variant (rammer, sniper, shotgun) runs the same
/// CubeBoatController/ShipHealth code and just points at a different
/// ShipConfig asset, the same way CannonConfig lets every cannon mount
/// share one CubeGun implementation.
/// </summary>
[CreateAssetMenu(fileName = "ShipConfig", menuName = "PirateGame/Ship Config")]
public class ShipConfig : ScriptableObject
{
    [SerializeField] private ShipType _shipType = ShipType.Shotgun;

    [Header("Hull")]
    [SerializeField] private float _maxHealth = 100f;
```

**Code:** [`CubeBoatController.cs`, lines 145–158](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/CubeBoatController.cs#L145-L158) (config wiring added in PR #149)

```csharp {linenos=table,linenostart=145}
private void Awake()
{
    _body = GetComponent<Rigidbody>();

    BoatTuning tuning = new BoatTuning
    {
        Acceleration = _config.Acceleration,
        MaxSpeed = _config.MaxSpeed,
        ReverseFraction = _config.ReverseFraction,
        TurnRateDegrees = _config.TurnRateDegrees,
        WaterDrag = _config.WaterDrag,
        SettleSpeed = _config.SettleSpeed,
    };
    _simulation = new BoatSimulation(tuning, _hullRadius, ObstacleField.Shapes);
```
