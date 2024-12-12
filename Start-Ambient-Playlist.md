This transition type will start the playlist / sound configured on the scene.

![image](https://github.com/user-attachments/assets/ea351ba5-918b-4ebb-a314-5104cc265575)

It has no configuration options, and relies entirely on the settings already configured on the scene.

# Macro API

Triggering this effect via macro is simple, as it has no configuration.
```javascript
new BattleTransition("Scene ")
  .startPlaylist()
  .execute()
```
This snippet will work, but as it has no other effects with it it's not very useful on its own, since activating the scene normally will have the same effect.