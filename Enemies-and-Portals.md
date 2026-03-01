Thankfully, the lovely people at ULTRAKILL & New Blood have made enemy navigation and priority through portals super easy!

All you need is your navigation mesh to go up to the Portal, and enemies will naturally pathfind and shoot through it if they see fit.

The only variables you rarely may want to edit on the Portal component are `OverrideLinkOffset`, `EnterOffset`, and `ExitOffset`. You can read about those on the [[Portal]] documentation. They're called 'links' since they use the NavMeshLink component to connect the `entry` and `exit`.