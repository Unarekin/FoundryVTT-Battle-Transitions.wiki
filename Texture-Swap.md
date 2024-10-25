Simply replaces the current texture of the overlay with another.

To trigger this effect, call the [textureSwap](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#textureSwap) function, which takes only a single argument:

-**texture**: [PIXI.ColorSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ColorSource) or [PIXI.TextureSource](https://pixijs.download/v7.4.2/docs/PIXI.html#ImageSource)

## Calling via Code
```javascript
new BattleTransition("Scene")
    .textureSwap("/path/to/texture.webp")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#textureSwap)