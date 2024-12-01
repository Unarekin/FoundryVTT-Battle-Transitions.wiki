[Flash.webm](https://github.com/user-attachments/assets/b2298047-8ba5-4fe7-9109-0375e2e933b9)

The Flash effect is simple, and very straightforward.  It simply changes the overlay to a specified color or texture for a specified amount of time.

# Macro API
Adding a Flash effect to a transition sequence is done by calling the [flash](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#flash) function on a BattleTransition object.  The function only takes two arguments:
- **texture** [TextureLike](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.TextureLike.html) representing the texture or color
- **duration** Duration, in milliseconds, before reverting back to the previous texture.

> [!WARNING]
> Exercise caution when using this effect, and avoid making flashes too short or too frequent, as it could potentially trigger photosensitivity issues.



[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#flash)