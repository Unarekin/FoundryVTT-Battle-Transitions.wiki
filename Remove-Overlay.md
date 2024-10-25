The [removeOverlay](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#removeOverlay) function simply hides the transition overlay that covers the new scene.

This can be useful for things like hiding the overlay during the middle of the execution of another effect, such as a video.

## Calling via Code
```javascript
new BattleTransition("Scene")
    .removeOverlay()
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#removeOverlay)