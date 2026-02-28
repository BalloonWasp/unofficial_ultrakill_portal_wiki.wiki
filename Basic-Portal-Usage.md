In basic usage, 1 Portal requires 2 objects: an `entry` and an `exit` object. These 2 objects will be filled in to the Portal's `entry` and `exit` field. The Portal component itself could be on either of the 2 objects, or separate. The object's local -Z direction will be the side that is rendered, and the side you enter & exit from.

The `Shape` is the size of the portal, and can only be a `PlaneShape`. You can set the width & height of it here, noting that both sides of the Portal uses this size.

For positioning and rotating your `entry` & `exit` objects, their local -Z direction (opposite the blue arrow) is the direction the Portal's face will be rendered at. In a sense, the blue arrow is the direction the player will be entering from.

Due to the default variables of the Portal not being exported correctly, there's a little bit more setup.
* `RenderSettings` should be set to `Everything`, allowing both sides of the Portal to render.
* `EntryTravelFlags` & `ExitTravelFlags` should also be set to `Everything`, though you can set either of these to `None` to have a one-way Portal.

It is highly recommended to have no collision geometry behind the Portal, or at least have around 5 units of clearance. Not doing so may have issues of the player smacking into it and losing momentum while going through, alongside some projectiles hitting it.



