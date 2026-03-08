Refer to [[Basic Portal Usage]] and [[Mirrors]] for how-tos

# Portal

## Shape
### `Shape`
Only able to be a `PlaneShape`

## Linked Portals
### `Entry`
The Portal's entry object
### `UsePercievedGravityOnEnter`
Upon going through `entry`, the gravity is set to the orientation of which you go through at
### `ForceOrthogonalGravityOnEnter`
Upon going through `entry`, the gravity is corrected to the nearest 90 degree increment
### `EnterGravityVolume`
??? (doesn't seem to work intuitively)
### `Exit`
The Portal's exit object
### `UsePercievedGravityOnExit`
Upon going through `exit`, the gravity is set to the orientation of which you go through at
### `ForceOrthogonalGravityOnExit`
Upon going through `exit`, the gravity is corrected to the nearest 90 degree increment
### `ExitGravityVolume`
??? (doesn't seem to work intuitively)
### `DisableRange`
The maximum range the Portal will render at (0 is infinite)

## Events
### `OnEntryTravel`
Event that is fired when going through the `entry` side of the Portal
### `OnExitTravel`
Event that is fired when going through the `exit` side of the Portal

## Settings
### `EntryTravelFlags`
A set of flags of what can go through the `entry` side of the Portal
### `ExitTravelFlags`
A set of flags of what can go through the `exit` side of the Portal
### `PassThroughNonTraversals`
???
### `OverrideLinkOffset`
Allows `EnterOffset` and `ExitOffset` to override the default link offset of 1.5
### `EnterOffset`
The distance a given enemy has to travel from the `entry` side of the portal to be able to move freely. Requires `OverrideLinkOffset` to be true
### `ExitOffset`
The distance a given enemy has to travel from the `exit` side of the portal to be able to move freely. Requires `OverrideLinkOffset` to be true
### `AdditionalSampleThreshold`
???
### `IsMultiPanel`
???
### `ClippingMethod`
???
### `RenderSettings`
Flags for which side (or both) of the Portal to render
### `Mirror`
Omits `exit` and treats the `entry` side as a mirror (see [[Mirrors]])
### `AppearsInRecursions`
(requires clarification) If this Portal is seen through another, it renders
### `CanSeeItself`
When false, if `entry` or `exit` can see the other side, it does not render that side. When true, it then allows for recursion
### `CanSeePortalLayer`
Allows the Portal to see objects on the Portal layer (third-person V1 is always built-in). If you wish to have objects appear only in the Portal mirror, assign them to the Portal layer. For enemies, tick on the `Mirror Only` bool
### `AllowCameraTraversals`
???
### `CanHearAudio`
Allows audio to be heard through a Portal (see [[Audio Through Portals]])
### `ConsumeAudio`
???
### `SupportInfiniteRecursions`
(requires clarification) Past `MaxRecursions`, use a performant texture to fill in the rest to give the illusion of infinite recursions
### `UpdateLimboSkybox`
???
### `MinimumEntrySideSpeed`
Only applying to the player, if they go through `entry` below this minimum speed, it forces them up to this speed (0 ignores it)
### `MaximumExitSideSpeed`
Only applying to the player, if they go through `exit` below this minimum speed, it forces them up to this speed (0 ignores it)
### `MaxRecursions`
(requires clarification) The amount of other Portals this Portal can render, whether it be other unique ones or itself
### `OverrideSkyboxEnter`
When looking into the `entry` side of the Portal, this skybox will be used. Upon going through, the skybox will change to this. If `OverrideSkyboxExit` is in use, it will use that when going back through
### `OverrideSkyboxExit`
When looking into the `exit` side of the Portal, this skybox will be used. Upon going through, the skybox will change to this. If `OverrideSkyboxEnter` is in use, it will use that when going back through
### `EnableOverrideFog`
Allows fog through either side of the Portal to be overridden, dictated by `UseFogEnter` & `UseFogExit`
### `UseFogEnter`
The following `FogColor`, `FogStart`, and `FogEnd` will be used when looking into the `entry` side of the Portal. Upon going through, the fog will change to this. If `UseFogExit` is in use, going back through `exit` will use that
### `UseFogExit`
The following `FogColor`, `FogStart`, and `FogEnd` will be used when looking into the `exit` side of the Portal. Upon going through, the fog will change to this. If `UseFogEntry` is in use, going back through `entry` will use that


