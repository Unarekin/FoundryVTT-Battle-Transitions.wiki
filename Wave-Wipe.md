[WaveWipe.webm](https://github.com/user-attachments/assets/b252e992-3198-4ad8-bb98-0e1f4acc3430)
```javascript
new BattleTransition("Scene 2")
  .waveWipe("inside")
  .execute()
```

# Macro API
The [waveWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#waveWipe) function takes the following arguments:
- **direction** "inside" or "outside" representing the portion of the screen from which the wipe begins
- **duration** Optional; Length of time, in milliseconds, for the effect to last.  Default: 1000
- **background** Optional; [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the background to reveal behind the wipe.  Default: transparent  See also: [Effect Backgrounds](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Effect-Backgrounds)
- **easing** Optional; [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating the effect.  Default: none

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#waveWipe)