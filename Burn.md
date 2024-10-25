
[Scaled-FireDissolve.webm](https://github.com/user-attachments/assets/95b313ee-9ad0-4932-b429-7c09a63f81e5)


The **Burn** transition step applies an effect similar to burning paper over the screen, exposing the background as it does.

Creating a burn effect is accomplished by calling the [burn](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#burn) function, and takes the following arguments:

- **Duration** Optional; number of milliseconds this effect should last.  Defaults to 1000
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **burnSize**: Optional; A number representing the relative "size" of the burn holes.  Defaults to 1.3
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"

## Calling via Code
```javascript
new BattleTransition("Scene")
    .burn(1000)
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#burn)