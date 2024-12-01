The Repeat transition type can be used to either repeat the step before it in sequence some number of times, or a specified sub-sequence of steps, with an optional delay between iterations.

The two different "modes" function slightly differently:

# Repeating the Previous Step
With this style, the Repeat step itself will perform the previous step in the sequence a number of times equal to the specified number of iterations **minus one**.  Additionally, if a delay is provided, this delay will also happen before the first repeat.

For example, this snippet would cause the Flash effect to occur a total of 3 times, with a 500ms delay between each occurrence:
```javascript
new BattleTransition("Scene 2")
  .flash("white", 250)
  .repeat(3, 500)
  .execute()
```

## Macro API
To repeat the previous step in a sequence, call the [repeat](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#repeat) function, providing the following arguments:
- **iterations** Number of times the previous step should be executed.  See above for notes.
- **delay** Optional; Time, in milliseconds, to delay between executions of the previous step.

# Repeating a Sequence
Repeating a sequence will execute a series of transition steps the specified number of times, with an optional wait between each iteration.  Unlike repeating the previous step, this one will execute exactly the specified number of times.

## Macro API
When repeating a sequence, the [repeat](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#repeat) function takes two different forms, one with and one without a delay.

### Without a Delay
The function takes two arguments:
- **iterations** Number of times to repeat the sequence
- **callback** A function that is executed to build the sequence itself, similar to how a [parallel sequence](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Parallel-Transition-Sequences) is created.

### With a Delay
The function takes three arguments:
- **iterations** Number of times to repeat the sequence
- **delay** Time, in milliseconds, to wait between iterations
- **callback** A function that is executed to build the sequence itself, similar to how a [parallel sequence](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Parallel-Transition-Sequences) is created.

> [!IMPORTANT]  
> When building a repeated sequence, do **not** call `.execute` at the end, they will be executed automatically when appropriate.


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#repeat)