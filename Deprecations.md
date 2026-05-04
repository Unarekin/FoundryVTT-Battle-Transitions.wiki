# 3.0.0

As transitions have grown in complexity and gained more options over time, maintaining proper backwards compatibility with method signatures that still is reasonably intuitive has become increasingly difficult.

As such, step function signatures with multiple arguments for each configurable option are deprecated in favor of variants that pass a partial configuration object directly.

The following methods are affected:
- [Angular-Wipe](angularWipe)
- barWipe
- bilinearWipe
- bossSplash
- burn
- clockWipe
- diamondWipe
- fade
- flash
- hueShift
- linearWipe
- loadingTip
- macro
- melt
- pixelate
- radialWipe
- sound
- spiralShutter
- spiralWipe
- spotlightWipe
- startPlaylist
- textureSwap
- video
- wait
- waveWipe
- zoom
- zoomBlur