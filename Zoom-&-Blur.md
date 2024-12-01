[ZoomBlur.webm](https://github.com/user-attachments/assets/0feeb514-9044-4e63-9172-e5dd3b20c743)
```javascript
new BattleTransition("Scene 2")
  .zoomBlur(1000, 1)
  .execute()
```

# Macro API
The [zoomBlur](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#zoomBlur) function takes 3 arguments:
- **duration** Optional; Length of time in milliseconds for the effect to take to complete.  Default: 1000
- **maxStrength** Optional; Maximum strength of the effect, from 0-1.  Default: 0.5
- **innerRadius** Optional; Radius of a circle in the center of the screen that is not affected.  Default: 0


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#zoomBlur)