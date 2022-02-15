<div align="center">
<img src="https://i.imgur.com/ZS38i7c.png" border="0">

Paradox is based on Scythe AntiCheat and can be found [here.](https://github.com/MrDiamond64/Scythe-AntiCheat "here.")</div>
  
<div align="center">
  <img src="https://img.shields.io/github/downloads/Visual1mpact/Paradox_AntiCheat/total?style=plastic&logo=appveyor" alt="Downloads"/>
  <img src="https://img.shields.io/github/issues/Visual1mpact/Paradox_AntiCheat?label=ISSUES%20OPEN&style=plastic&logo=appveyor" alt="Issues Open"/>
  <img src="https://img.shields.io/github/commit-activity/m/Visual1mpact/Paradox_AntiCheat?style=plastic&logo=appveyor" alt="Commits Per Month"/>
  <img src="https://img.shields.io/github/last-commit/Visual1mpact/Paradox_AntiCheat?style=plastic&logo=appveyor" alt="Last Commit"/>
  <img src="https://img.shields.io/github/issues-pr/Visual1mpact/Paradox_AntiCheat?style=plastic&logo=appveyor" alt="Pull Requests"/>
  <img src="https://img.shields.io/github/license/Visual1mpact/Paradox_AntiCheat?style=plastic&logo=appveyor" alt="License"/>
</div>

# <img src="https://i.imgur.com/oLD9DYy.png" border="0" width = 150>

Want to modify the addon? The best way to do this is too navigate to your file location of your Minecraft files, usually located at: `%LocalAppData%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\minecraftWorlds`

Once you navigate there, go into behaviour packs, and then paradox anticheat. This is where all modifications will start!

# <img src="https://i.imgur.com/gDtWuZH.png" border="0" width = 200>

To disable/enable modules, or change settings, navigate through `scripts/data/config.js` and open the file - you can edit the file with whatever program you want (including just notes). The top of the file is a list of all the commands that you can set to `true` or `false` depending if you want to see them in game. Below those is a list of paradox’s modules. Below is an example module:   

```js
        "antikbA": {
            "enabled": true,
            "magnitude": -0.078
        }
```
Enabled is currently set to `true`, which means it’s running in game. In some modules, there may be special settings - this one has `magnitude` definitions below:
* `magnitude` - takes a float value, and controls the amount of motion detected as none in the velocity (antikb) module.
* `minLength` - takes an int value, and controls how long a sting can be minimum - used for bad packets.
* `maxlength` - takes an int value, and controls how long a sting can be maximum - used for bad packets.
* `minNameLength` - takes an int value, and is the same as minLength, but for player names in namespoof.
* `maxNameLength` - takes an int value, and is the same as maxLength, but for player names in namespoof.
* `overworld` - takes a bool, and controls where the check can be run (only used for bedrock validate).
* `nether` - takes a bool, and controls where the check can be run (only used for bedrock validate).
* `reach` - takes an int value, and controls how far is considered illegal reach in the reach check.
* `speed` - takes a float value, and controls how fast is considered illegal in the speed check
* `maxStack` - takes an int, and controls what is considered a max stack check in hack clients.

# <img src="https://i.imgur.com/d2bN8jW.png" border="0" width=200 >

To add names to the global ban list, navigate through `scripts/data/globalban.js` and open the file - you can edit the file with whatever program you want (including just notes). Add new names at the top using the same format as those below it. For reference:

Before:
```js
export const banplayer = [
    {name: 'DividingHare956'},
    {name: 'Wildanimal49'},
```

After:
```js
export const banplayer = [
    {name: 'DividingHare956'},
    {name: 'YourAddedName'},
    {name: 'Wildanimal49'},
```

The same works for the illegal items list, which can also be found in the same directory! It’s a very simple list that you can add items too, I recommend adding them at the top - only thing that you should keep in mind is that they need a namespace, so `minecraft:itemname` for vanilla items, and `customnamespacehere:itemname` for special addon items.

Before:
```js
export const illegalitems = [
  'minecraft:acacia_standing_sign',
  'minecraft:acacia_wall_sign',
```

After:
```js
export const illegalitems = [
  'minecraft:acacia_standing_sign',
  'minecraft:mynewblock',
  'minecraft:acacia_wall_sign',
```

# <img src="https://i.imgur.com/wuBZWH1.png" border="0" width =250>

Ideally, all commands should have a clone version that works as a function if gametest is off, but most of the anticheat is very reliant on gametest, so the commands listed will be in their gametest version only. If you can’t use gametest (like if you are on Xbox or an older version, I recommend you use a different anticheat, or none at all). 

Let’s talk proper formatting, `<username>` refers to your target, and is written as `@Playername`, for instance `!invsee @GlitchyTurtle32` - this command check the target’s (GlitchyTurtle32) inventory. Things like `<reason> ` or `<tag>` are just plaintext. With that said, here is a list of commands: <br>

| **Command**                 | **Usage**                                                                                                                                     |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| !ban <username> <reason>`    | Ban the specified user.                                                                                                                       |
| !kick <username> <reason>`   | Kick the specified user.                                                                                                                      |
| !mute <username> <reason>   | Mute the specified user.                                                                                                                      |
| !unmute <username> <reason> | Unmute the specified user.                                                                                                                    |
| !notify                     | Enables/Disables cheat notifications.                                                                                                         |
| !credits                    | Shows credits - thats it.                                                                                                                     |
| !op <username>              | Adds Op to a player for Paradox AntiCheat features.                                                                                                    |
| !deop <username>            | Revokes Op from a player in Paradox AntiCheat features.                                                                                       |
| !modules                    | View all enabled or disabled modules that can be toggled from in game.                                                                        |
| !allowgma                   | Enables/disables Gamemode 2(Adventure) to be used.                                                                                   |
| !allowgmc                   | Enables/disables Gamemode 1(Creative) to be used.                                                                                 |
| !allowgms                   | Enables/disables Gamemode 0(Survival) to be used.                                                                                |
| !removecb                   | Enables/disables Anti Command Blocks (Clears non-op’s when enabled).                                                                  |
| !bedrockvalidate            | Enables/disables bedrock validation, which checks and automatically replaces missing bedrock (Such as in the nether roof or at y=0).   |
| !overridecbe                | Forces the commandblocksenabled gamerule to be enabled or disabled at all times. <br>                                                         |
| !nofrostwalker              | Enables/disables Anti Frost Walker. High levels of Frost Walker can crash realms. <br>                                                        |
| !npc                        | Enables/disables Anti NPC's (Kills all NPC's when enabled). It’s disabled by default, so you can log into a world that already has npcs. |
| !worldborder                | Enables/disables the World Border and its size.                                                                                    |
| !autoclicker                | Enables/disables Anti Autoclicker.                                                                                                     |
| !jesus                      | Enables/disables Anti Jesus (Walking on Water and Lava, etc). Sometimes false flags, so watch out.                                    |
| !phase                      | Enables/disables Anti Phase (Moving through blocks).                                                                   |
| !enchantedarmor             | Enables/disables Anti Enchanted Armor for all players.                                                                              |
| !autoaura                   | Enables/disables Auto KillAura checks for all players.                                                                               |
| !antikb                     | Enables/disables Anti Knockback for all players, which checks for players who aren’t taking knockback.                              |
| !auracheck <username>       | Manual test for KillAura.                                                                                                                     |
| !ecwipe <username>          | Clears a players ender chest.                                                                                                                 |
| !fly <username>             | Enables/disables fly mode in survival.                                                                                                        |
| !freeze <username>          | Freeze a player and make it so they cant move.                                                                                                |
| !stats <username>           | View a specific players anticheat logs.                                                                                                       |
| !fullreport                 | View everyones anticheat logs.                                                                                                                |
| !vanish                     | Enables/disables vanish (Used for spying on suspects).                                                                                        |
| !tag <tag>                  | Adds tag to username in chat window.                                                                                                          |
| !clearchat                  | Clears chat.                                                                                                                                  |
| !invsee <username>          | Lists all the items in the usernames inventory.                                                                                               |