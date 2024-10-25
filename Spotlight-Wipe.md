[Scaled-SpotlightWipe.webm](https://github.com/user-attachments/assets/1f35c2a1-b2d8-4fe5-8ca1-3c35275276e0)

A **Spotlight Wipe** exposes the background in a shape remniscent of a spotlight, hence the name.  It's not unlike a bilinear clock wipe if it were centered at the edge of the screen, rather than the center.

To trigger this effect, call the [spotlightWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#spotlightWipe) function, which takes the following arguments:
- **[WipeDirection](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.WipeDirection.html)**: The part of the screen on which the wipe's pivot point should be centered.  Currently only "top", "left", "right", and "bottom" are supported.
- **[RadialDirection](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.RadialDirection.html)**: Whether the wipe should start from the inside or outside of the screen.
- **duration**: Optional; Number of milliseconds that the effect should take to complete.  Defaults to 1000
- **background** Optional; [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .spotlightWipe("top", "inside")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#spotlightWipe)