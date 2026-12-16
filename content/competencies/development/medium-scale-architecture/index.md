---
title: "Medium-Scale Architecture"
weight: 20
draft: false
---

I largely designed the code behind our ships and the prefabs for the ships themselves. The main functionality of the ship is behind four separate classes: ShipConfig.cs, CubeGun.cs, GunnerRig.cs, and cannonball.cs. The ShipConfig acts as fields for the specific ship that is selected. GunnerRig switches between the different cannons. CubGun largely operates the cannons, including the crosshairs and the angles of the cannon to follow the users cursor. Finally cannonball is the code behind the object within unity that the cannon fires.

**Code:** [`CubeGun.cs`, lines 392–428](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/CubeGun.cs#L392-L428) (PR #134, reworked in #137 and #149)

```csharp {linenos=table,linenostart=392}
[Rpc(SendTo.Server, InvokePermission = RpcInvokePermission.Owner)]
private void RequestFireRpc(float yaw, float pitch)
{
    if (_config == null || _cannonballPrefab == null || _muzzle == null)
    {
        return;
    }

    if (!ServerAcceptsShot(_serverCooldownRemaining))
    {
        // The owner already spent its own reload on this shot. Without
        // this it would show a full ring 2.5 s from now for a shot that
        // never left the barrel; telling it how long is really left
        // keeps its ring honest after a lag spike.
        ShotRejectedRpc(_serverCooldownRemaining);
        return;
    }

    _serverCooldownRemaining = _config.FireCooldownSeconds;

    float clampedPitch = ClampPitch(pitch, _config.PitchMaxUpDegrees);
    Vector3 restForward = _restFrame.rotation * _restLocalRotation * Vector3.forward;

    // A normal single-shot cannon (ProjectileCount 1) runs this loop
    // exactly once with a zero offset, so it fires identically to
    // before pellets existed. A shotgun-type CannonConfig fans
    // several cannonballs out across SpreadAngleDegrees instead.
    int pelletCount = _config.ProjectileCount;
    for (int i = 0; i < pelletCount; i++)
    {
        float pelletYaw = ClampYaw(yaw + PelletYawOffset(i, pelletCount, _config.SpreadAngleDegrees), _config.ArcHalfAngleDegrees);
        Quaternion aimRotation = BuildAimRotation(pelletYaw, clampedPitch, restForward);

        Cannonball ball = Instantiate(_cannonballPrefab, _muzzle.position, aimRotation);
        ball.NetworkObject.Spawn(true);
        ball.Launch(NetworkObject, aimRotation * Vector3.forward * _config.MuzzleSpeed, _config.Damage);
    }
```

**Code:** [`Cannonball.cs`, lines 124–127](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/Cannonball.cs#L124-L127) (added in PR #137)

```csharp {linenos=table,linenostart=124}
public static bool IsOwnShip(bool hasFiringShip, ulong firingShipNetworkObjectId, ulong hitShipNetworkObjectId)
{
    return hasFiringShip && firingShipNetworkObjectId == hitShipNetworkObjectId;
}
```
