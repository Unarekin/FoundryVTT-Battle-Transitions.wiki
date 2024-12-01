Battle Transition provides tools to create dynamic transitions between scenes, inspired by JPRG-style games, from simple screen wipes to some more complicated screen altering shenanigans.

# Basic Use
There are three main methods for triggering a transition:  Via macro, by configuring it directly on the scene's settings, or via the Transition Builder.

## Macros
Triggering a transition via macro is done by first creating a `BattleTransition` object, then chaining a series of methods for each step of the animation, then finally a call to `execute()`.  If you're familiar with [Sequencer](https://foundryvtt.com/packages/sequencer), you'll likely find the syntax familiar.

For example, this snippet:
```javascript
new BattleTransition("Scene 2")
  .linearWipe("left", 1000, "black")
  .wait(500)
  .linearWipe("left")
  .execute();
```
will produce the following effect:

[DoubleWipe.webm](https://github.com/user-attachments/assets/5ec9157e-0da9-485c-a278-1ab82945f505)

For additional information, see the documentation for individual effect types.

## Scene Configuration
Battle Transitions adds a tab to the scene configuration interface, to allow you to preset a transition for a specific scene, including the ability to have it automatically trigger any time the scene is activated.

![image](https://github.com/user-attachments/assets/67281649-12d0-43a3-8009-712411b49e91)

Even if it isn't automatically triggered, a transition configured on a scene can be manually triggered from the context menu for the scene's button in the navigation bar along the top of the screen.

![image](https://github.com/user-attachments/assets/f6d5fe96-e6ef-4ab3-b335-4d6c0a7ac059)


## Transition Builder
Using the [Transition Builder](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Transition-Builder) is similar to configuring a scene's settings, but is intended for one-off transitions that are immediately executed.  Otherwise, the workflow is the same.

![image](https://github.com/user-attachments/assets/a68a3c22-c9ef-402d-9422-48c7f631b611)
