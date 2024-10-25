- [Bilinear Wipe](#bilinear-wipe)
- [Clock Wipe](#clock-wipe)
- [Diamond Wipe](#diamond-wipe)
- [Fade](#fade)
- [Fire Dissolve](#fire-dissolve)
- [Linear Wipe](#linear-wipe)
- [Radial Wipe](#radial-wipe)
- [Spotlight Wipe](#spotlight-wipe)
- [Video](#video)
- [Parallel](#parallel)

# Bilinear Wipe
```javascript
new BattleTransition("Scene 2")
    .bilinearWipe("horizontal", "outside")
    .execute();
```
[Scaled-BilinearWipe.webm](https://github.com/user-attachments/assets/66d9487e-6086-49b0-bf66-d33e58b097da)

# Clock Wipe
```javascript
new BattleTransition("Scene 2")
    .clockWipe("clockwise", "top")
    .execute()
```
[Scaled-ClockWipe.webm](https://github.com/user-attachments/assets/1ebb4537-d3f5-4502-8959-e98eacddfc42)

# Diamond Wipe
```javascript
new BattleTransition("Scene 2")
    .diamondWipe(40)
    .execute()
```
[Scaled-DiamondWipe.webm](https://github.com/user-attachments/assets/62f9da07-229a-42a6-b126-2a1436818478)

# Fade
```javascript
new BattleTransition("Scene 2")
    .fade()
    .execute()
```
[Scaled-Fade.webm](https://github.com/user-attachments/assets/c8517186-945f-4746-b036-b5b726a0efdb)

# Fire Dissolve
```javascript
new BattleTransition("Scene 2")
    .burn()
    .execute()
```
[Scaled-FireDissolve.webm](https://github.com/user-attachments/assets/aea03ee2-6525-41cf-8a48-d27160660c75)

# Linear Wipe
```javascript
new BattleTransition("Scene 2")
    .linearWipe("left")
    .execute()
```
[Scaled-LinearWipe.webm](https://github.com/user-attachments/assets/78b03015-f82f-4721-a1e0-e8a470f13f8f)

# Radial Wipe
```javascript
new BattleTransition("Scene 2")
    .radialWipe("inside")
    .execute()
```
[Scaled-RadialWipe.webm](https://github.com/user-attachments/assets/0d2efb98-ffec-4e7d-b1e7-48af9108b6cf)

# Spotlight Wipe
```javascript
new BattleTransition("Scene 2")
    .spotlightWipe("top", "outside")
    .execute()
```
[Scaled-SpotlightWipe.webm](https://github.com/user-attachments/assets/588f4b1a-670b-4dfa-b588-327f700db4d0)

# Video
The video used in this demo is taken from https://www.youtube.com/watch?v=Av6VYs19D-k

This example has audio
```javascript
new BattleTransition("Scene 2")
    .video("/uploads/videos/BatmanTransition.webm")
    .execute()
```
[Scaled-Video.webm](https://github.com/user-attachments/assets/b9b809a8-0c6b-4620-b22b-e59e57677b6d)


# Parallel
This example uses the `parallel` function to execute two transition sequences simultaneously.  One plays the overlay video, the other waits 2 seconds, then hides the overlay that's displayed behind the video, allowing the next scene to be visible.

The video used is taken from https://www.youtube.com/watch?v=Nf3LuPC548g

This example has audio (albeit very quiet)
```javascript
new BattleTransition("Scene 2").parallel(
    sequence => sequence.video("/uploads/videos/Stinger.webm"),
    sequence => sequence.wait(2000).removeOverlay()
).execute();
```
[Scaled-Parallel.webm](https://github.com/user-attachments/assets/b4ea00f7-ca57-41dc-84dc-6ad78638f142)


