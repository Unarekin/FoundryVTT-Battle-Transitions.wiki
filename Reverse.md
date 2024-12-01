This transition type will reverse the previous step in the transition sequence.

Most transition types are reversible.  Notable exceptions are "control" type steps such as [Parallel](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Parallel-Transition-Sequences) or [Repeat](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Repeat), as well as non-animated steps such a [Invert](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Invert).

Additionally, [Video](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Video) and [Sound](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Sound) aren't reversible because of issues with media compression.


# Macro API
The [reverse](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#reverse) function takes only a single argument:
- **delay** Optional; Time in milliseconds to wait before reversing the transition.


[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#reverse)