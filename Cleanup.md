Should something go wrong and your Foundry window be left in a less-than-usable state -- especially if the transition overlay isn't removed for some reason, the module provides a general [Cleanup](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#Cleanup) function that can be called that will attempt to clean up after itself.

To call this function, execute:
```javascript
BattleTransition.Cleanup();
```

Should this function not suffice to get things back to normal, refresh your browser window.

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#Cleanup)