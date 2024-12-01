Some effects (currently only the [Radial Wipe](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Radial-Wipe) and [Zoom](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Zoom) effects) allow for centering on a particular point of the screen.

![image](https://github.com/user-attachments/assets/a4798d59-271e-4436-b0fc-11b53e3b22d7)

![image](https://github.com/user-attachments/assets/ba821756-6e50-4c1a-8003-1f2259011b4d)


There are several available options for how the effect's target is selected:
- Screen point: A specified point on the screen, normalized from 0-1.  IE 0,0 is the top left, 0.5,0.5 is the center, 1,1 is the bottom right
- Token, Tile, or Drawing in the current scene:  Will center the effect on the middle point of a specified token, tile, or drawing in the scene being left
- Journal note in the current scene: Will center the effect on the location of a journal note in the scene being left
- Token, Tile, or Drawing in the next scene:  Will center the effect on the middle point of a specified token, tile, or drawing in the scene being transitioned to
- Journal note in the next scene: Will center the effect on the location of a journal note in the scene being transitioned to
- Ask Before Transition: Will prompt the user who triggers the transition for the actual target when the transition is triggered.

Not every option will be displayed while configuring the transition effect's target, only those that make sense for the given situation.

- In the Scene configuration interface, you will not be able to select tokens, tiles, drawings, or journal notes in the current scene as at that point we do not know the scene being transitioned from.
- In the [Transition Builder](https://github.com/Unarekin/FoundryVTT-Battle-Transitions/wiki/Transition-Builder), you will not be able to choose the Ask option, as the transition will be executed after it is configured anyway.

In either method, it will not give the option to select a token, tile, drawing, or journal note for a scene that does not have any present.