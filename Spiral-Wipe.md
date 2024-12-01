[SpiralWipe.webm](https://github.com/user-attachments/assets/579c4ded-aabe-4ddf-95a5-fa4d6df44105)


# Macro API
Adding a Spiral Wipe can be done by calling the [spiralWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#spiralWipe) function, which takes the following arguments:
- **clockDirection**: "clockwise" or "counterclockwise" representing the direction of travel for the wipe
- **radialDirection** "inside" or "outside" representing if it starts from the center or the edge of the screen
- **direction** Side of the screen from which the wipe should start
- **duration** Optional; Duration in milliseconds for the animation to last.  Default: 1000
- **background** Optional; [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the background to show behind the wipe.  See also: [Effect Backgrounds](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Effect-Backgrounds)
- **easing** Optional; [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating the effect.  Default: "none"

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#spiralWipe)