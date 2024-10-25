[Scaled-BilinearWipe.webm](https://github.com/user-attachments/assets/d4f7010c-a9d9-4b08-9592-e47a5fe97ea1)

The **BilinearWipe** transition step is, as the name might suggest, very similar to running two `LinearWipe`s simultaneously from opposite ends of the screen.

Creating a bilinear wipe can be accomplished by calling the [bilinearWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#bilinearWipe) function, and takes the following arguments:

- **BilinearDirection**: "horizontal", "vertical", "topleft", or "topright" -- represents the orientation of the central axis for this wipe.  "vertical" will split the screen vertically, "horizontal" horizontally.  "topleft" and "topright" are diagonal.  "bottomleft" and "bottomright" are omitted as they would be identical to "topright" and "topleft", respectively.
- **RadialDirection**: "inside" or "outside", indicating whether the wipe originates from the inside, along its central axis, or the outside of the screen.
- duration: Optional; A number, in milliseconds, representing how long it should take this effect to finish.  Defaults to 1000.
- **bg**: Optional; A [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **easing**: Optional; A string representing the [easing function](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating this effect's progress.  Defaults to "none"


## Calling via Code
```javascript
new BattleTransition("Scene")
    .bilinearWipe("horizontal", "outside", 1000, "black")
    .execute();
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#bilinearWipe)