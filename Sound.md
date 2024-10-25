This transition step, as the name might indicate, plays a sound.

> [!NOTE]  
> Unlike other transition steps, this one does **not** wait until the sound has completed before continuing to the next.

To play a sound, call the [sound](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#sound) function, which takes the following arguments:
- **sound**: A string representing the path to the sound to play, or a [Sound](https://foundryvtt.com/api/classes/foundry.audio.Sound.html) object
- **volume**: Optional; Number representing the volume at which to play the sound, from 0-100%.  Defaults to 100.

## Calling via Code
```javascript
new BattleTransition("Scene")
    .sound("/path/to/sound.mp3")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#sound)