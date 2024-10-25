The [macro](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#macro) function will execute a macro during a transition.

> [!IMPORTANT]  
> The macro will be called by each connected player while their client plays the transition.  Please be sure they have the ability to run the macro at all.

The `macro` function takes only a single argument, that can take several forms:
- The ID of the macro
- The name of the macro
- The UUID of the macro
- A reference to the [Macro](https://foundryvtt.com/api/classes/client.Macro.html) object

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#macro)