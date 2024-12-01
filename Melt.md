[Melt.webm](https://github.com/user-attachments/assets/5310dd48-f89d-4e7d-b584-5b322524e574)
```javascript
new BattleTransition("Scene 2")
  .melt(2000)
  .execute()
```

A screen melt effect, straight out of Doom.

# Macro API
To add a Melt animation, call the [melt](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#melt) function on a BattleTransition object.  The function takes the following parameters:

- **duration** Optional; Length of time, in milliseconds, for the animation to take.  Default: 1000
- **background** Optional; [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the background to which to melt.  See also: [Effect Backgrounds](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Effect-Backgrounds)  Default: transparent
- **easing** [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing)

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#melt)