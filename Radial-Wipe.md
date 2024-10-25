[Scaled-RadialWipe.webm](https://github.com/user-attachments/assets/318e755e-1655-4df7-be84-9bf9ec344117)

A radial wipe is a simple circle that exposes the background, beginning either from the center or the outside edges of the screen.

To initiate a radial wipe, call the [radialWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#radialWipe) function, which takes the following arguments:
- **[Direction](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.RadialDirection.html)**: Either "inside" or "outside", indicating which part of the screen from which this effect should originate
- **duration**: Optional; Number of milliseconds it should take this effect to finish.  Defaults to 1000.
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .radialWipe("inside")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.WipeDirection.html)