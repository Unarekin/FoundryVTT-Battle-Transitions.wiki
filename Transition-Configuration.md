A scene can have a transition sequence configured to be triggered either automatically when the scene activates, via code/macro command, or with the navigation bar context menu.

The interface for configuring this can be found in the settings window for the scene itself
![image](https://github.com/user-attachments/assets/9807c08f-fd96-45df-a860-d8c7ec98a23d)

Each transition type allows for configuring the basic options when it's triggered, for maximum customizability.
![image](https://github.com/user-attachments/assets/6df0695e-3cd5-4708-96a1-8cbca447db80)

Don't want to automatically trigger the sequence when the scene is activated?  That's fine, you can trigger it with the context menu on the navigation bar.
![image](https://github.com/user-attachments/assets/67140e74-2526-4136-92ab-aea0bf38608b)

Or via a script macro
```javascript
BattleTransition.TriggerForScene("Scene");
```