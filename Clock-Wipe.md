[Scaled-ClockWipe.webm](https://github.com/user-attachments/assets/2a168773-42f5-4c4f-830e-89d20e059966)

The **Clock Wipe** erases a portion of the screen, rotating around a central point much like the hands of a clock.

Creating a clock wipe can be accomplished by calling the [clockWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#clockWipe) function, which takes the following arguments:
- **[ClockDirection](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.ClockDirection.html)** either "clockwise" or "counterclockwise"
- **[WipeDirection](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.WipeDirection.html)** the part of the screen from which the wipe should originate.  Currently only "top", "left", "right", and "bottom" are supported.
- **duration** Optional; Number of milliseconds it should take for this effect to complete
- **background** Optional; [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .clockWipe("clockwise", "top", 500, "black")
    .execute()
```
[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#clockWipe)