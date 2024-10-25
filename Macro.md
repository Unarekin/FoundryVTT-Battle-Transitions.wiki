The [macro](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#macro) function will execute a macro during a transition.

If the macro returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), or uses the `await` keyword, then this step will wait until the macro finishes executing before continuing to the next.  Otherwise, it will continue once the macro returns even if it calls asynchronous functions.

> [!IMPORTANT]  
> The macro will be called by each connected player while their client plays the transition.  Please be sure they have the ability to run the macro at all.

The `macro` function takes only a single argument, that can take several forms:
- The ID of the macro
- The name of the macro
- The UUID of the macro
- A reference to the [Macro](https://foundryvtt.com/api/classes/client.Macro.html) object

## Calling via Code
```javascript
new BattleTransition("Scene")
    .macro("Macro")
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#macro)