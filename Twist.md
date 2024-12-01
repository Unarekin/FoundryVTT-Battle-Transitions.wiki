[Twist.webm](https://github.com/user-attachments/assets/5da9b5d3-3561-43d1-ac92-badd9edc5b97)
```javascript
new BattleTransition("Scene 2")
  .twist(2000)
  .execute()
```


Twist the screen, about like you might expect.

# Macro API
The [twist](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#twist) function takes the following arguments:
- **duration** Optional; Length of time in milliseconds the effect should take to complete.  Default: 1000
- **direction** "clockwise" or "counterclockwise" representing the direction the effect should twist.  Default: "clockwise"
- **maxAngle** The maximum angle, in radians, for the twist effect

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#twist)