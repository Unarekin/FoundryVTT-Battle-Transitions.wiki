[HueShift.webm](https://github.com/user-attachments/assets/5e6f7d26-f97b-41ad-9013-1641c829594a)
```javascript
new BattleTransition("Scene 2")
  .hueShift(1, 2000)
  .execute()
```

This effect will shift the hue of the transition overlay or underlying scene.

# Macro API
Adding a Hue Shift effect can be accomplished by calling the [hueShift](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#hueShift) function on a BattleTransition object.  The function takes only two arguments:
- **amount** Amount to shift the hue, from 0-1.  A value of 1 will wrap all the way back to the original view.
- **duration** Optional; Length of time, in milliseconds, over which the shift should take place.  Default: 0


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#hueShift)