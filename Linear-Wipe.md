[Scaled-LinearWipe.webm](https://github.com/user-attachments/assets/bbcb7f4b-8592-4986-835e-660bd5169d6c)

A **Linear Wipe** is one of the simplest transitions -- a background is revealed with a line traveling from one side of the screen to the other.  This can be initiated by calling the [linearWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#linearWipe) function, which takes the following arguments:

- **[WipeDirection](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.WipeDirection.html)**: The side of the screen from which the wipe should **start**
- **duration**: Optional; Number of milliseconds it should take for this effect to complete.  Defaults to 1000
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .linearWipe("left")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#linearWipe)