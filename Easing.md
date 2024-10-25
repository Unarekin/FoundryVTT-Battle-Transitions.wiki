The effects used in this module use the [GreenSock Animation Platform (gsap)[https://gsap.com/] included with Foundry to animate their progress over time.  These animations can be passed a string for an easing function to use to interpolate the actual value.  By default, no easing function will be used and the effect's progress will be interpolated linearly.

Not all of gsap's easing functions are supported by Battle Transitions, due either to requiring premium access or the function requiring arguments that Battle Transitions is not set up to pass to it easily.

The following easings are supported:
- none (linear)
- power1
- power2
- power3
- power4
- back
- bounce
- circ
- elastic
- expo
- sine

All of these functions aside from `none` have an `in`, `out`, and `inOut` version representing if it should be applied to the beginning, ending, or both.

For a demonstration of each easing function, refer to [gsap's Ease Visualizer](https://gsap.com/docs/v3/Eases/)

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/types.Easing.html)
