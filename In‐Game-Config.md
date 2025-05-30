## In-Game Config
<details>
<summary>2.0+ (click to expand)</summary>

### Main Config
 ![Ingame Config Mod Version 2.0.0 and up](https://github.com/user-attachments/assets/4d1b5270-2ac6-4bf0-a236-3094997758fd)
- Enable Mod: enables / disables every part of the mod apart from the debug overlay
- Save on Pause: this can help if you experience lag spikes when quickly opening and closing inventories
- Pause Sounds: if enabled music will stop playing in paused screens

Enable / disable pausing of specific inventories by clicking on the corresponding button

### Mod Compat Options
![Mod Compat Options Mod Version 2.0.0 and up](https://github.com/user-attachments/assets/235455c5-5209-4bd1-bc7e-9eb81a5b015e)

- Custom mod class names: List of custom screens which get paused
- Compat mod class names: List of custom screens which don't get fully paused. When they're open Minecraft time passes slower instead.
- Slow motion speed: Specifies how much screens should be slowed down
- Enable Debug Mode: enables an overlay for easier mod compat configuration
</details>
<details>
<summary>1.2-1.5 (click to expand)</summary>

 ### Main Config
 ![Ingame Config Mod Version 1.2 to 1.5](https://user-images.githubusercontent.com/27809595/219973047-b3745ffa-a01b-4570-880b-886a27ecb72b.png)
- Enable Mod: enables / disables every part of the mod apart from the debug overlay
- Save on Pause: this can help if you experience lag spikes when quickly opening and closing inventories
- Pause Sounds: if enabled music will stop playing in paused screens
Enable / disable pausing of specific inventories by clicking on the corresponding button
    
### Mod Compat Options
![Mod Compat Options Mod Version 1.2 and up](https://user-images.githubusercontent.com/27809595/219819318-6ca3852b-4e13-4fe0-957c-e27e556cc0fe.png)

- Custom mod class names: List of custom screens which get paused
- Compat mod class names: List of custom screens which don't get fully paused. They get ticked in regular intervals as specified in Time between compat ticks.
- Time between compat ticks: Specifies how often (20 ticks = one second) screens listed in Compat mod class names are ticked
- Enable Debug Mode: enables an overlay for easier mod compat configuration
</details>
<details>
  <summary>0.1 - 1.1.2 (click to expand)</summary>

![Ingame Config Mod Version 1.1.2 and down](https://user-images.githubusercontent.com/27809595/122673510-0c51f580-d1d1-11eb-8fef-8fb3c3c5bf22.png)

__General__:
- Enable Mod: enables / disables every part of the mod apart from the debug overlay
- Enable Save on Pause: this can help if you experience lag spikes when quickly opening and closing
  inventories
- Enable Debug Mode: enables an overlay for easier mod compat configuration
- Debug Overlay Options:
  - X-Coordinate / Y-Coordinate: The position of the debug overlay
  - Maximum Crawl Depth: Limit the number of items to display (useful for deep gui hierarchies)

__Abilities__:
- Pause on Inventory / Pause on Creative Inventory / Pause on Death Screen / Pause on Furnace / Pause on Crafting Table / Pause on Shulker Box:
  Enables / Disables the respective feature

__Mod Compat__:
- Custom mod class names: A custom list of GUI class names can be input here to force the screen to pause the game
- Time between compat ticks: Frequency in ticks (20 ticks = every second) to unpause when in screens specified in "Compat mod class names"
- Compat mod class names: A custom list of GUI class names can be input here to tick less often
</details>
