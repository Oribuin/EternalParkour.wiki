### Permission Usage

To use these commands, You need to have the permission nodes associated with them. OP Players will automatically be assigned these permissions. For any player who isn't an operator, You will need to use a permissions plugin such as [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) to set this up.

### Command Usage

Aliases for EternalParkour commands include `/eternalparkour`, All commands and aliases can be modified in `/plugins/EternalParkour/commands/parkour.yml`. Anytime you see `<`brackets`>` in a command, you are required to include that argument in your command. If the command arguments contain a `[`brackets`]`, This argument is optional and can be ignored.

## Commands & Permissions

| Command | Description | Permission Node |
| - | - | - |
| `/pk`   | Displays the basic command info. | eternalparkour.use |
| `/pk help` | Displays a list of plugin commands | - |
| `/pk reload` | Reloads the plugin's files and applies any changes | eternalparkour.reload |
| `/pk restart` | Teleport back to the start of a level | eternalparkour.command.restart |
| `/pk teleport` | Teleport to the last checkpoint or the start | eternalparkour.command.teleport |
| `/pk admin` | Displays the admin command usage | eternalparkour.command.admin |
| `/pk resetlevel <level>` | Resets every player's progress on a level | eternalparkour.command.admin |
| `/pk resetuser <player> [level]` | Will reset the player's data for the level if provided, otherwise, all data is removed | eternalparkour.command.admin |
| `/pk create <level>` | Creates a new level, Requires a level name, will set the level's spawn to the player's location | eternalparkour.command.create |
| `/pk delete <level>` | Deletes a level | eternalparkour.command.delete |
| `/pk edit` | Will clear any active editing sessions, Required for all edit commands | eternalparkour.command.edit |
| `/pk edit addcheckpoint <level>` | Adds a new checkpoint region | - |
| `/pk edit addfinish <level>` | Sets the finish location for a level [Required to finish a level] | - |
| `/pk edit addregion <level>` | Adds a region to a level [Required to participate in a level] | - |
| `/pk edit addspawn <level>` | Sets the spawn location for a level [Required to start a level] | - |
| `/pk edit delcheckpoint <level>` | Removes the checkpoint region you're standing in. | - |
| `/pk edit delfinish <level>` | Removes the finish location for a level | - |
| `/pk edit delregion <level>` | Removes a region from a level [Requires to stand in the region] | - |
| `/pk edit delspawn <level>` | Removes the spawn location for a level | - |
| `/pk edit teleport <level>` | Teleports the player to the level's spawn | - |
| `/pk edit view <level>` | Toggles the level visualiser | - |
| `/pk leaderboard <level> <page>` | Displays the leaderboard for a level | eternalparkour.command.leaderboard |
| `/pk stats <level>` | Displays the player's stats for a level | eternalparkour.command.stats |
