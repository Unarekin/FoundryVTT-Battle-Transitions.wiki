[Scaled-Fade.webm](https://github.com/user-attachments/assets/db4f8a5e-c32e-4748-9cee-e7bc71b544da)

A **fade** is pretty much exactly what the name implies.  It can be executed by calling the [fade](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#fade) function, which takes the following arguments:
- **duration**: Number of milliseconds this effect should take to complete
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .fade(1000)
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#fade)