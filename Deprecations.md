# 3.0.0
## Angular Wipe
The method signature with individual parameters is deprecated.  Use object-based parameters instead.
**Example:**
```js
// Deprecated
new BattleTransition("Scene").angularWipe(1000);
// Becomes:
new BattleTransition("Scene").angularWipe({duration: 1000});
```