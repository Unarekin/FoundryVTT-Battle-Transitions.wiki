[Zoom.webm](https://github.com/user-attachments/assets/a6871a78-1597-4b6d-a7b2-3e7e0c5251c0)
```javascript
new BattleTransition("Scene 2")
  .zoom(0)
  .execute()
```

This effect will multiply the UV coordinates of the overlay texture, rather than scale it as one might expect.  This means that a zoom value of 0 will zoom in on the image as close as possible, while values higher than 1 will zoom out.

# Macro API



[API Documentation](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Easing)