[BarWipe.webm](https://github.com/user-attachments/assets/a292eb83-c379-4f9d-ada5-6c5071d0fc20)
```javascript
new BattleTransition("Scene 2")
  .barWipe(4, "horizontal")
  .execute()
```
Wipes the screen either vertically or horizontally with a series of bars traveling in alternating directions.

# Macro API
Creating a Bar Wipe is accomplished by calling the [barWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#angularWipe) function on a BattleTransition object.  The function takes the following arguments:
- **bars** Number of bars into which to split the screen.
- **direction** Either "horizontal" or "vertical"
- **duration** Optional; Number of milliseconds it should take for the wipe to complete.  Default: 1000
- **background** Optional; [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) to use for the background.  Default: transparent
- **easing** Optional; [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating the effect.




[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#angularWipe)