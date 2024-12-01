[SpiralShutter.webm](https://github.com/user-attachments/assets/5d3847df-fc0c-489c-bfb8-192e7d080be1)


# Macro API
Adding a Spiral Shutter step is accomplished by calling the [spiralShutter](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#spiralShutter) function on a BattleTransition object.  The function takes the following arguments:
- **direction**: "clockwise" or "counterclockwise" representing the direction of the spiral.
- **radial**: "inside" or "outside", representing the direction of the shutter animation.
- **duration**: Optional; Length of time in milliseconds for the effect to take to complete.  Default: 1000
- **background**: [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the background to show behind the wipe.  See also: [Effect Backgrounds](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Effect-Backgrounds)
- **easing**: [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating the effect.

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#spiralShutter)