A Portal by itself does not allow an Audio Source you placed to be heard through, but making it so is simple!

Firstly, ensure that `CanHearAudio` is enabled on your Portal.

On your Audio Source, add the `VirtualAudioFilter` & `PlayOnAwakeTracker` component to it. The `Pitch` slider of the former can be left alone, as it'll always match the pitch of your Audio source (even when it changes!). The `SpatialBlend` is identical to the slider with the same name on your Audio Source; 0.0 being 2D and 1.0 being 3D.

Enemies, by default, have their audio played through portals.