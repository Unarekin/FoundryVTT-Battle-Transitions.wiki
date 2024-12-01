[BossSplash.webm](https://github.com/user-attachments/assets/bc79c22f-d818-4c5a-8e17-3f9e6addc516)
```javascript
new BattleTransition("Scene 2")
  .parallel(
    sequence => sequence.linearWipe("right", 1000, "black").wait(3000).linearWipe("right"),
    sequence => sequence.bossSplash({actor: "Actor.4KwtHCfhJCGoWzBz"})
  )
  .execute();
```
If you have the [Boss Splash Screen](https://foundryvtt.com/packages/boss-splash) module installed and activated, you can use this transition type to trigger it during a transition sequence.  It has a number of options to be configured to set the font, colors, the message displayed, animation duration, etc.

# Macro API
Creating a Boss Splash Screen transition can be done by calling the [bossSplash](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#bossSplash) function on a BattleTransition object.

The function takes only a single argument, a [BossSplashConfiguration](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/steps_types.BossSplashConfiguration.html) object, with the following properties:


- **actor** The id or UUID of an Actor to show for the splash screen
- **animationDelay** Number of milliseconds to wait before starting the splash animation
- **animationDuration** Length of time, in milliseconds, the image slide-in animation should take to complete
- **botColor** Color of the bottom-most bar of the splash screen.  
- **font** Name of the font to use for main and sub text.
- **fontColor** Color of the font to use for the main splash text.
- **fontShadow** Color of the main text's drop shadow.
- **fontSize** Size of the main text
- **message** Optional; The main text to show on the splash.  If unspecified, will use the actor's name.
- **midColor** Color of the middle bar on the splash screen
- **sound** Optional; A sound to play during the animation
- **subColor** Color of the sub text
- **subShadow** Drop shadow color for the sub text
- **subSize** Font size for the sub text
- **subText** Optional; Actual sub text
- **topColor** Color of the topmost bar for the splash screen

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#bossSplash)