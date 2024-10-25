The **Wait** transition step simply waits a specified amount of time before continuing.

To trigger this, call the [wait](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#wait) function, which only takes a single argument:

- **duration**: The number of milliseconds to wait.

## Calling via Code
```javascript
new BattleTransition("Scene")
    .wait(1000)
    .execute()
```

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/TransitionChain.TransitionChain.html#wait)