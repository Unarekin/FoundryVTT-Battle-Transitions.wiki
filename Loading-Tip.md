[LoadingTip.webm](https://github.com/user-attachments/assets/7fff0cf7-080a-422a-9f58-1543e5a52813)
```javascript
new BattleTransition("Scene 2")
  .loadingTip("Loading...", "bottomcenter", 1500)
  .linearWipe("left", 1000, "black")
  .wait(500)
  .linearWipe("left")
  .execute()
```

Will add temporary text to the screen, layered over other effects.  This text can be styled in a number of ways, and aligned to 7 different parts of the screen.
Subsequent Loading Tip steps will override earlier ones, so only one tip is visible at a time.

When configuring a Loading Tip step via the UI, you have the option to set its message source to either a specific string of text, or to be randomly selected from a [RollTable](https://foundryvtt.com/article/roll-tables/).  When selecting a RollTable, the message is randomly selected and does **not** respect the weight configured for a particular item in the RollTable.  It is also randomized for each connected player, so people will not necessarily see the same message.

![image](https://github.com/user-attachments/assets/82637b17-a30e-4041-921c-1a4884fd8895)

The interface will also allow for some very basic text configuration.


# Tip Alignment
There are 7 different options for which section of the screen to which to align the text:
`topleft`, `topcenter`, `topright`, `center`, `bottomleft`, `bottomcenter`, `bottomright`

Except for the `center` option, when aligning text the module will use a calculated "viewable area" of the screen, to try and avoid having the text interfere with Foundry's UI.

| | |
|---|---|
| ![image](https://github.com/user-attachments/assets/77204dd6-e2ae-420b-aea7-750882c0607c) | ![image](https://github.com/user-attachments/assets/82c9236d-dd64-4e75-a20c-de597f1a7b2a) |


# Macro API
Adding a loading tip to the transition is done by calling the [loadingTip](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#loadingTip) function on a BattleTransition object.  The function takes the following arguments:
- **message** The text to display
- **location** [LoadingTipLocation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/types/steps_types.LoadingTipLocation.html) the relative section of the screen to which to align the message.  
- **duration** Optional; Length of time to show the tool tip.  If 0, will not automatically remove the tooltip until it is overridden or the transition ends.  Default: 0
- **style** Optional; [PIXI.HTMLTextStyle](https://pixijs.download/v7.x/docs/PIXI.HTMLTextStyle.html) object representing the styling for the loading tip.

[API Documentation](https://unarekin.github.io/FoundryVTT-Battle-Transitions/classes/BattleTransition.BattleTransition.html#loadingTip)