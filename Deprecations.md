# 3.0.0

As transitions have grown in complexity and gained more options over time, maintaining proper backwards compatibility with method signatures that still is reasonably intuitive has become increasingly difficult.

As such, step function signatures with multiple arguments for each configurable option are deprecated in favor of variants that pass a partial configuration object directly.

## Angular Wipe
**Example:**
```js
// Deprecated
new BattleTransition("Scene").angularWipe(1000);
// Becomes:
new BattleTransition("Scene").angularWipe({duration: 1000});
```