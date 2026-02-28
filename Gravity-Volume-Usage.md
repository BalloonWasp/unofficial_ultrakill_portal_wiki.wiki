Gravity Volumes are far simpler than Portals, thankfully. As all you need is the component and a trigger!

The orientation of the object matters, as the object's local -Y direction would be the direction of gravity. The gravity is applied when entering the trigger, as exiting does not reset it (ResetOnExit seems like it would do this but doesn't...?)

If you wish to have a smoothly rotating Gravity Volume and have it update, turn on `UpdateContinuously`