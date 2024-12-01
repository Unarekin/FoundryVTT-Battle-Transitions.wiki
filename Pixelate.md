[Pixelate.webm](https://github.com/user-attachments/assets/0b0cf069-1365-475a-b67b-8ef9a30ae007)
```javascript
new BattleTransition("Scene 2")
  .pixelate(100)
  .execute()
```
Progressively increase the relative size of displayed pixels in the overlay, underlying scene, or both.

# Macro API
Adding a Pixelate effect is done by calling the [pixelate](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#pixelate) function on a BattleTransition object.  The function only has two arguments:
- **maxSize** Optional; Maximum size of the pixels.  Default: 100
- **duration** Optional; Duration in milliseconds for the animation to take.  Default: 1000


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#pixelate)