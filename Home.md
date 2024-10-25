Battle Transitions seeks to provide a framework to create cool animated sequences when transitioning from one scene to another.  It accomplishes this by rendering a copy of the scene before activating the new one, placing it into an overlay layer, then activating the next scene and executing a series of shader effects on the overlay image.

# Basic Use
All methods to create effects start with creating a `BattleTransition` object, and end with a call to `execute()`.

The following snippet will transition to a scene named "Scene" by fading the current scene into the next over the course of 1 second.
```javascript
new BattleTransition("Scene")
    .fade(1000)
    .execute();
```
Each of these effects can be chained one after the other to make more complex transitions.  Or, if you're feeling particularly spicy, you can also set up [parallel sequences](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Parallel-Transition-Sequences) to execute different effects at the same time.

# Transition Configuration
For information about setting up a transition to be triggered automatically when a scene is activated, or just for setting up preset sequences to be triggered manually, see the [Transition Configuration](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Transition-Configuration) page.

# Effects
- [Bilinear Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Bilinear-Wipe)
- [Burn](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Burn)
- [Clock Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Clock-Wipe)
- [Diamond Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Diamond-Wipe)
- [Fade](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Fade)
- [Linear Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Linear-Wipe)
- [Macro](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Macro)
- [Radial Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Radial-Wipe)
- [Sound](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Sound)
- [Spotlight Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Spotlight-Wipe)
- [Texture Swap](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Texture-Swap)
- [Video](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Video)
- [Wait](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Wait)

# On Foundry V11 Support:
The module theoretically supports V11, but admittedly this isn't as thoroughly tested as V12.  Since we've started getting preview releases for V13, if you're still holding off on updating to V12, chances are any modules you use that *haven't* updated to be compatible with V12 aren't going to.