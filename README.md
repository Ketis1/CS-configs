# Counter-Strike 2 Configurations

This repository contains a modular configuration system for Counter-Strike 2, including sensitivity settings, binds, and custom chat macros.

![bleh](images/bleh.jpg)


## How to configure autoexec.cfg
The `autoexec.cfg` file is the main configuration file that sets your mouse sensitivity, video/audio preferences, and gameplay binds. 

1. Place all `.cfg` files and the `chat binds` folder into your CS2 configuration directory: 
`...\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg`
2. Open `autoexec.cfg` with a text editor to adjust settings like `sensitivity`, `fps_max`, and personal keybinds.
3. To ensure the config loads automatically every time you start the game, add `+exec autoexec.cfg` to your CS2 launch options in Steam.

## Chat Binds Structure
The system uses a modular approach for chat macros managed by `chat_binds.cfg`. This file acts as a central loader for all your custom chat scripts.

1. Open `chat_binds.cfg` to see the list of active modules.
2. To add or remove a chat config, edit this file and add or remove lines starting with `exec "chat binds/filename.cfg"`.
3. Ensure all individual chat configuration files are placed inside the `chat binds` folder.
4. You must add `exec chat_binds.cfg` to your `autoexec.cfg` or manually type `exec chat_binds.cfg` in the console for the modules to load.

![monke lock in](images/monke%20lock%20in.jpg)


## Creating custom chat binds
You can create your own cycling chat binds using the template in `chat binds/chat_binds_template.cfg`.

1. Copy the `chat_binds_template.cfg` file and rename it (e.g., `my_binds.cfg`).
2. Open the file and follow these steps:
    - Replace `KEY` with the key you want to use in-game (e.g., "j", "p", "l").
    - Replace `MODNAME` with a unique name for the module.
    - Fill in the `say Phrase X` lines with the messages you want to cycle through.
3. Save the file in the `chat binds` folder and add it to `chat_binds.cfg` as explained above.

The template uses aliases to cycle through several messages each time the assigned key is pressed.

![think](images/think.jpg)


## Rainbow HUD
The `rainbow.cfg` file is a decorative script that changes your HUD color every time you move.

- It works by rebinding the movement keys (W, A, S, D) to both trigger movement and a color-cycling alias.
- To enable it, type `exec rainbow.cfg` in the game console.
- To disable it and return to your standard movement binds, type `exec autoexec.cfg` in the console.

![type shi](images/type%20shi.jpg)


## Author
[Steam](https://steamcommunity.com/id/ketis1/)

[GitHub](https://github.com/ketis1/)