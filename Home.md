# Tenth's Staff Mode
By Tenthdragon103
### Overview
This server moderation multi-tool is made for Minecraft Paper servers. It can assist server staff in efficient moderation and command composition with built in configurable GUIs for organizing quick access through one command to many important staff commands. TStaffmode also has optional GUI integration with my plugin [Risk Level Manager](https://github.com/tenthdragon103/playerRiskLevelManager). The Main feature of this tool is the staff mode. When used a staff member's inventory is safely stored in an external crash-proof plaintext file. Audible and visual indicators tell the user when staff mode is activated or deactivated and the user is granted permanent night vision. If the user dies in staff mode their inventory is kept (this confilicts with plugins such as AngelChest). The plugin will also use your machine's internet access to search this GitHub repository for new version releases. Admins can run the search by command or be prompted on login to allow installation of any newer versions automatically. Changes made by the automatic installation process only take effect after a server restart.
### Setup and Installation
Installation is simple, just move the TStaffmode-v#.#.jar to the plugins folder and start/restart the server. WARNING: Do not rename the file otherwise the GitHub auto update will not recognize your old plugin .jar and thus leave you with two files rather than one on restart. Setup is slightly more involved. The plugin will create default example configs on first startup, which you the admin will have to edit before restarting the server again. Configs can be found in plugins/TStaffmode/GUIConfig.yml.
### Configs
The two GUI configs are `staff-commands-menu` and `punishment-menu`. Both have a very similar syntax and requirement, with the only major difference being the use of the `{player}` placeholder in the punishment menu. Only in this menu can you use the placeholder in a targeted command triggered by the user. The GUI menu does not inherently grant the user permissions to listed commands, this must be done via a permission manager such as LuckPerms.
* sizex
    `sizex: <int>` indicates the horizontal size of the GUI to be opened.
* sizey
    `sizey: <int>` indicates the vertical size of the GUI to be opened.
* title
    `title: <string>` is the title displayed at the top of the GUI. Must be in "quotations" like such.
* buttons
    beginning on a `-` the buttons section configures an individual button at a time. An inventory can have anywhere between zero and (sizex*sizey) buttons.
    1. `posx: <int>` sets the x position in the GUI the button will be placed. Begins at 0 on the left, does NOT check for out of bounds.
    2. `posy: <int>` sets the y position in the GUI the button will be placed. Begins at 0 at the top, does NOT check for out of bounds.
    3. `material: <Material>` The material is the item for which the button icon is to be set. Must be in accordance to [Paper's Material](https://jd.papermc.io/paper/1.21.4/org/bukkit/Material.html)
    4. `name: <string>` this is the name the button shall display when hovered over. Must be in "quotations."
    5. `command: <string>` this is the command executed by the button when pressed. Can be non-vanilla. Punishment menu can use `{player}` placeholder. Must be in "quotations."
    6. `closeonclick: <boolean>` this decides whether the GUI should be exited when pressing the button. Values must be `true` or `false`. useful for creating exit buttons or switching gamemodes.
### Special cases on integrating with Risk Manager
Buttons must be configures as shown above, with appropriate name, pos, material. However, only in the punishment menu, four predefined functions exist for commands with the contents `"getrisk"`, awd`"risk++"`, `"risk--"`, `"riskflagtoggle"`.
  1. getrisk creates a button with custom lore data to display the targeted player's live risk data such as level and the flagged boolean.
  2. risk++ increments the targeted player's risk by 1.
  3. risk-- decrements the targeted player's risk by 1.
  4. riskflagtoggle switches the targeted player's flagged boolean from true to false or vice versa.
### Example Configuration
```
staff-commands-menu:
  sizex: 9
  sizey: 3
  title: "Staff Commands Menu"
  buttons:
    - posx: 0
      posy: 0
      material: DIAMOND_SWORD
      name: "Survival mode"
      command: "gamemode survival"
      closeonclick: true
    - posx: 1
      posy: 0
      material: GRASS_BLOCK
      name: "Creative mode"
      command: "gamemode creative"
      closeonclick: true
    - posx: 2
      posy: 0
      material: ENDER_EYE
      name: "Spectator mode"
      command: "gamemode spectator"
      closeonclick: true
    - posx: 8
      posy: 0
      material: FEATHER
      name: "Fly"
      command: "fly"
      closeonclick: false
    - posx: 7
      posy: 0
      material: FILLED_MAP
      name: "Staff mode on"
      command: "tstaffmode on"
      closeonclick: false
    - posx: 6
      posy: 0
      material: FIRE_CHARGE
      name: "Staffmode off"
      command: "tstaffmode off"
      closeonclick: false
    - posx: 5
      posy: 0
      material: DIAMOND
      name: "Enable CoreProtect inspector"
      command: "coreprotect inspect"
      closeonclick: false
    - posx: 4
      posy: 0
      material: GLASS
      name: "Vanish"
      command: "vanish"
      closeonclick: false
    - posx: 7
      posy: 2
      material: BELL
      name: "Search for plugin updates."
      command: "tstaffmode updateSearch"
      closeonclick: true
    - posx: 8
      posy: 2
      material: BEACON
      name: "Update plugin (run search first)"
      command: "tstaffmode updateAllow"
      closeonclick: true

punishment-menu:
  sizex: 9
  sizey: 3
  title: "Punishment Menu"
  buttons:
    - posx: 0
      posy: 0
      material: WOODEN_SWORD
      name: "Warn player for spam"
      command: "warn {player} spam"
      closeonclick: false
    - posx: 1
      posy: 0
      material: STONE_SWORD
      name: "Warn player for language"
      command: "warn {player} language"
      closeonclick: false
    - posx: 2
      posy: 0
      material: IRON_SWORD
      name: "Warn player for greifing"
      command: "warn {player} greifing"
      closeonclick: false
    - posx: 3
      posy: 0
      material: GOLDEN_SWORD
      name: "Warn player for breaking rules"
      command: "warn {player} breaking rules"
      closeonclick: false
    - posx: 4
      posy: 0
      material: DIAMOND_SWORD
      name: "Kick player for breaking rules"
      command: "warn {player} breaking rules"
      closeonclick: false
    - posx: 5
      posy: 0
      material: NETHERITE_SWORD
      name: "Tempban player for one hour for breaking rules"
      command: "warn {player} breaking rules"
      closeonclick: false
    - posx: 6
      posy: 0
      material: BARRIER
      name: "Permanently ban player for breaking rules"
      command: "ban {player} breaking rules"
      closeonclick: false
    - posx: 7
      posy: 0
      material: BARRIER
      name: "Permanently IP ban player for breaking rules"
      command: "ipban {player} breaking rules"
      closeonclick: false
    - posx: 0
      posy: 1
      material: BOOK
      name: "See previous warnings"
      command: "warnings {player}"
      closeonclick: false
    - posx: 1
      posy: 1
      material: ENDER_PEARL
      name: "TP to player"
      command: "tp {player}"
      closeonclick: false
```
### Usage
Permission nodes must be granted to staff for use of these commands.
* `node`, `command`
* `tstaffmode.use`, `tstaffmode <on|off>` 
  Used to toggle staff mode.
* `tstaffmode.use`, `tstaffmode help`
  Get command help and version
* `tstaffmode.updater`, `tstaffmode updatesearch`
  Run the in-game GitHub search for a higher version and request user's permission to run update if it is found
* `tstaffmode.punish`, `tstaffmode punish <playerName>`
  Open the configurable GUI command menu defined in config
* `tstaffmode.staffcmds`, `tstaffmode staffcmds`
  Open the configurable GUI command menu defined in config