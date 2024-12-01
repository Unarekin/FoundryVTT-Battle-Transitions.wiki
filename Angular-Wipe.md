[AngularWipe.webm](https://github.com/user-attachments/assets/1ccc6618-b830-47c6-a34b-b7ffe710bd9a)
```javascript
new BattleTransition("Scene 2")
  .angularWipe(2000)
  .execute()
```

The Angular Wipe is a fairly straightforward wipe effect, with few configurable options.


# Macro API
Creating an Angular Wipe is done by calling the [angularWipe](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#angularWipe) function on a transition object, which takes the following arguments:
- **duration** Optional; The duration in milliseconds that the wipe should take to complete. Default: 1000
- **background** Optional; [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the background color or image to use for this wipe.  Default: transparent
- **easing** Optional; [Easing](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing) to use when animating the wipe effect


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#angularWipe)