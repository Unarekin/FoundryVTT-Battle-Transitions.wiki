[Scaled-Video.webm](https://github.com/user-attachments/assets/e7392723-15f4-4898-bec1-9f4a136cc049)

(Video has sound)

The **Video** effect, as you might have guessed, plays a video over the current overlay.

To trigger this effect, call the [video](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#video) function, which takes the following arguments:

- **file**: A string representing the path to the video to be played
- **volume**: A number from 0-100 representing the volume to play the video's sound, if any
- **background** Optional; [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource) representing the background to expose during the wipe.  Defaults to "transparent"
- **clear** Optional; Boolean (true/false) indicating whether or not the video should be cleared from the screen after it has finished playing.

> [!NOTE]  
> The Video effect is somewhat unique in that it creates a new PIXI object that is placed over the existing overlay.  This is to, theoretically, allow for easier chroma keying of a video once that feature is ready to be released.

## Calling via Code
```javascript
new BattleTransition("Scene")
    .video("/path/to/video.webm")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#video)