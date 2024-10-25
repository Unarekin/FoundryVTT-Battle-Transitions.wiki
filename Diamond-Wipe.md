
[Scaled-DiamondWipe.webm](https://github.com/user-attachments/assets/e602da21-34e3-47f0-bf8d-ebe65baf852a)


The **Diamond Wipe** transition step causes the screen to break into diamond-shaped sections that shrink in size until disappearing, starting from the left-hand side of the screen.

This effect is created by calling the [diamondWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#diamondWipe) function, and takes the following arguments:
- **size**: Size of the diamond segments
- **duration**: Optional; Number of milliseconds this effect should take to complete.  Defaults to 1000
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .diamondWipe(40)
    .execute()
```


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#diamondWipe)