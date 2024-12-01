Many of the effects included in this module allow for specifying a background.

![image](https://github.com/user-attachments/assets/7648e9ca-0ff7-493d-bd5b-d47c0af0ea41)

The UI allows for selecting a color or an image, but if you're triggering a transition via macro, you have more options available to you.

A background can be specified as a [PIXI.ColorSource](https://pixijs.download/dev/docs/color.html#ColorSource), which allows you to specify a color by name, hex code, numeric arrays, in RGB(A) or HSV(A).  There are a great many variations and options available, and if you want to make use of these, check the PIXI documentation link above.

A background could also be provided via a [PIXI.TextureSource](https://pixijs.download/dev/docs/rendering.TextureSource.html).  Liek the ColorSource, this is a very versatile method to provide a background image (or video, though you'll need to handle playing, looping, etc. on your own) in any sort of way that PIXI knows how to load.  Most commonly, you'll be providing a URL to an image that is uploaded on your Foundry server, but you could also use things like an HTML canvas object, a PIXI sprite, etc.

A third option is to simply use the string "overlay", which will use a copy of the pre-rendered transition overlay.