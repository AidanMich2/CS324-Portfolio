---
title: "Domain-Specific Architecture (Advanced)"
weight: 30
draft: false
---

For my advanced development competency I will go through the process/architecture that I used to create our ships.

![CubeBoat prefab thumbnail](cubeboat-prefab.png)

This is the very first step to creating a ship, combining different objects within unity to form a singular prefab.

![Cube Boat Controller in the Unity inspector, with RammerShipConfig assigned](boat-controller-inspector.png)

From here we attach scripts to different objects within the prefab, so a hull would have its own script, and a cannon would have its own, even the cannonball the cannon fires has its own script.

![CubeBoatController.cs open in VS Code](boat-controller-code.png)

These scripts represent cs files within our code base, and here is where the functionality of the different objects is built out. The ship has over ten separate files each controlling different objects or different functionality.

After creating all of the scripts for the basic ship object that I created in unity, I delved into blender to create a better model for our ship of my own design.

![Top-down view of the pirate ship model in Blender](blender-ship-top.png)

After creating the model in blender I exported the fx file into Unity to create the prefabs, however here I ran into many issues. The first issue being that Unity renders fx files differently than blender, so the textures and colors that I created in blender looked radically different in Unity. To get around these issues I altered the colors around and uv-unwrapped the ship in Blender, so that Unity had access to the 2D template creating the 3d ship. This fixed the issues of mismatched textures/colors. However, another issue arose in that many of the walls of the ship in Unity appeared to be transparent, apparently you need to specify that certain walls are two-way walls and not just one way. So after fixing these problems I finally got a good looking model for my ship.

I created a new field within my Unity prefab (shippy) to utilize the model of the ship over the outdated Unity model. This worked relatively smoothly, yet one more issue arose in that the scale of the ship was different to that of the older model, so the cameras for the cannons were all wrong. After fixing this issue, another issue arose in that the cannons stopped firing. After checking the Unity logs, and creating some debugging tests, I determined that the issue was the cannonballs were hitting the water immediately, and instantly being destroyed. To solve this problem I raised the cannons up higher in the new prefabs, which did the trick!

**Code:** [`Cannonball.cs`, lines 129–162](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/Cannonball.cs#L129-L162) (added in PR #137)

```csharp {linenos=table,linenostart=129}
private void OnCollisionEnter(Collision collision)
{
    if (!IsServer)
    {
        return;
    }

    // Direct reference: the cannonball knows exactly what it hit and
    // calls it. Contrast with Target.Damaged/ShipHealth's
    // NetworkVariable, neither of which the cannonball needs to
    // know who is listening for the report.
    if (collision.collider.TryGetComponent(out Target target))
    {
        target.ApplyDamage(_damage);
    }
    else
    {
        // GetComponentInParent, not TryGetComponent: a ship's
        // physics colliders (hull, BoatApprox, gun mounts) live on
        // child objects under the ship's single root NetworkObject,
        // where ShipHealth lives - not necessarily on whichever
        // specific collider this ball happened to touch.
        ShipHealth shipHealth = collision.collider.GetComponentInParent<ShipHealth>();
        if (shipHealth != null && shipHealth.NetworkObject != null)
        {
            bool hitOwnShip = IsOwnShip(_hasFiringShip, _firingShipNetworkObjectId, shipHealth.NetworkObject.NetworkObjectId);
            if (!hitOwnShip)
            {
                shipHealth.ApplyDamage(_damage, _hasFiringShip ? _firingClientId : (ulong?)null);
            }
        }
    }

    DespawnSelf();
```

**Code:** [`ShipHealthBar.cs`, lines 71–102](https://github.com/grinnell-csc324-fall-2026/PirateGame/blob/8dec33a8b5f4feb2b5c5933ba8bc4cbba23eee30/Assets/Scripts/Sandbox/ShipHealthBar.cs#L71-L102) (scale fix from PR #149)

```csharp {linenos=table,linenostart=71}
private void PositionAboveHull()
{
    if (_shipHealth == null)
    {
        return;
    }

    Renderer[] renderers = _shipHealth.GetComponentsInChildren<Renderer>();
    if (renderers.Length == 0)
    {
        return;
    }

    Bounds bounds = renderers[0].bounds;
    for (int i = 1; i < renderers.Length; i++)
    {
        bounds.Encapsulate(renderers[i].bounds);
    }

    // Renderer.bounds is world space, but yaw (the only rotation
    // this ship's motion ever applies, per CubeBoatController) turns
    // around the world Y axis, so it never changes how high the hull
    // sits above its own root - a plain Y delta is safe here without
    // needing to account for the ship's current heading.
    float heightAboveRoot = bounds.max.y - _shipHealth.transform.position.y;

    // Both distances are world metres, but localPosition is in the
    // parent's space, so a scaled ship would multiply them again.
    Vector3 localPosition = transform.localPosition;
    localPosition.y = (heightAboveRoot + _clearanceAboveHull) / transform.parent.lossyScale.y;
    transform.localPosition = localPosition;
}
```
