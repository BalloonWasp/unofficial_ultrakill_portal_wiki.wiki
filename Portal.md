Refer to [[Basic Portal Usage]] and [[Mirrors]] for how-tos

# Portal

## Shape
### `Shape`
Only able to be a `PlaneShape`

## Linked Portals
### `Entry`
The Portal's entry object
### `UsePercievedGravityOnEnter`
???
### `ForceOrthogonalGravityOnEnter`
???
### `Exit`
The Portal's exit object
### `UsePercievedGravityOnExit`
???
### `ForceOrthogonalGravityOnExit`
???
### `DisableRange`
The maximum range the Portal will render at (0 is infinite)

## Events
### `OnEntryTravel`
Event that is fired when going through the `entry` side of the Portal
### `OnExitTravel`
Event that is fired when going through the `exit` side of the Portal

## Settings
### `EntryTravelFlags`
A set of flags of what can go through the `entry` side of the Portal.
### `ExitTravelFlags`
A set of flags of what can go through the `exit` side of the Portal.
### `PassThroughNonTraversals`
???
### `OverrideLinkOffset`
Allows `EnterOffset` and `ExitOffset` to override the default link offset of 1.5
### `EnterOffset`
The distance a given enemy has to travel from the `entry` side of the portal to be able to move freely.
### `ExitOffset`
The distance a given enemy has to travel from the `exit` side of the portal to be able to move freely.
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
(requires clarification)
### `CanSeeItself`
(requires clarification)
### `CanSeePortalLayer`
Allows the Portal to see objects on the Portal layer (third-person V1 is always built-in)
### `AllowCameraTraversals`
???
### `CanHearAudio`
Allows audio to be heard through a Portal (see [[Audio Through Portals]])
### `ConsumeAudio`
(requires clarification)
### `SupportInfiniteRecursions`
(requires clarification)
### `UpdateLimboSkybox`
???
### `MinimumEntrySideSpeed`
Only applying to the player, if they go through `entry` below this minimum speed, it forces them up to this speed (0 ignores it)
### `MaximumExitSideSpeed`
Only applying to the player, if they go through `exit` below this minimum speed, it forces them up to this speed (0 ignores it)
### `MaxRecursions`
(requires clarification)


