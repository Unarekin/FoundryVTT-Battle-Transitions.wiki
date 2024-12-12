The basic functionality in Battle Transitions executes each step in **serial**, waiting for one to finish before starting the next.  Some more complex transitions may call for performing some action or actions while another step is running, such as hiding the transition overlay in the middle of playing a video, as demonstrated in [this example](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Examples#parallel)

To begin a parallel step, simply call `.parallel` on the sequence, and pass in a series of functions to be executed.  Each function will receive a single argument:  their own transition sequence.  Add steps to this sequence like you would any other, calling `.linearWipe`, `.fade`, etc.

Please be aware that setting up parallel sequences in the settings interface is not currently supported, but is planned once I can cook up a way to handle it that isn't extremely complex and confusing to use.

> [!IMPORTANT]  
> When building parallel sequences, do **not** call `.execute` at the end, they will be executed automatically when appropriate.

Any number of sequences can be run in parallel, and the main transition sequence will wait for them all to finish before moving on to the next step.

# Nested Parallel Sequences

It's perfectly possible to nest multiple transition sequences in parallel.  As you might expect, this can get quite complicated.


# Dual Style and Reversible Transition Effects
Several transition effects are are considered "dual style" (which, admittedly, is probably not the most intuitive name) and can be executed on the prerendered overlay as per usual, *and/or* the underlying scene itself, as well.  In addition, most transition effects, including all of the dual style ones, are also *reversible*, meaning they can be run backwards.

This is especially effective when used together with the Hide Overlay transition step and a parallel sequence!
```javascript
new BattleTransition("Scene 2")
  .parallel(
    sequence => sequence.pixelate(100, 1000, "none", 2).reverse(),
    sequence => sequence.wait(500).hideOverlay()
  ).execute()
```
Produces this:
[DualPixelate.webm](https://github.com/user-attachments/assets/ccb817a7-2d81-4e15-a727-128ae085ef69)

