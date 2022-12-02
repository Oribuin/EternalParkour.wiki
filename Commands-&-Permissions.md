## Introduction

This page has all the information regarding Commands, Permissions and Placeholders for EternalParkour.

## How do I use this?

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
| `/pk admin` | Displays the admin command usage | eternalparkour.command.admin |
| `/pk resetlevel <level>` | Resets every player's progress on a level | eternalparkour.command.admin |
| `/pk resetuser <player> [level]` | Will reset the player's data for the level if provided, otherwise, all data is removed | eternalparkour.command.admin |
| `/pk create <level>` | Creates a new level, Requires a level name, will set the level's spawn to the player's location | eternalparkour.command.create |
| `/pk delete <level>` | Deletes a level | eternalparkour.command.delete |
| `/pk edit` | Will clear any active editing sessions, Required for all edit commands | eternalparkour.command.edit |
| `/pk edit addfinish <level>` | Sets the finish location for a level [Required to finish a level] | - |
| `/pk edit addregion <level>` | Adds a region to a level [Required to participate in a level] | - |
| `/pk edit addspawn <level>` | Sets the spawn location for a level [Required to start a level] | - |
| `/pk edit checkpoints <level>` | Toggles adding or removing checkpoints | - |
| `/pk edit delfinish <level>` | Removes the finish location for a level | - |
| `/pk edit delregion <level>` | Removes a region from a level [Requires to stand in the region] | - |
| `/pk edit delspawn <level>` | Removes the spawn location for a level | - |
| `/pk edit open <level>` | Opens the level editor gui | - |
| `/pk edit teleport <level>` | Teleports the player to the level's spawn | - |
| `/pk edit view <level>` | Toggles the level visualiser | - |
| `/pk leaderboard <level> <page>` | Displays the leaderboard for a level | eternalparkour.command.leaderboard |
| `/pk stats <level>` | Displays the player's stats for a level | eternalparkour.command.stats |

## PlaceholderAPI Placeholders

All PlaceholderAPI placeholders will begin with `eternalparkour_` and require `%`percentage symbols`%` to work. A working example is `%eternalparkour_level%`
If a placeholder includes `<`level`>`, You will need to replace this with the level name.
If a placeholder includes `<`rank`>`, You will need to replace this with the rank number.
If the value doesn't exist, the placeholder will return `N/A`.

| Placeholder | Description | Default Value Type|
| - | - | - |
| `level`       | Shows players active run level id [Requires player to be in parkour course] | String |
| `checkpoint`  | Shows players active run checkpoint number [Requires player to be in parkour course] | Integer |
| `max_checkpoints`  | Shows players active run max checkpoints number [Requires player to be in parkour course] | Integer |
| - | - | - |
| General Stats | These placeholders require the level id first | - |
| `<level>_best_time` | Shows the player's best time for a level (`Formatted as timer string`) | String |
| `<level>_best_time-raw` | Shows the player's best time for a level as raw numbers | Long |
| `<level>_attempts` | Shows the player's attempts for a level | Integer |
| `<level>_completions` | Shows the player's completions for a level | Integer |
| `<level>_last_time` | Shows the previous time for level completion formatted | String |
| `<level>_last_time_raw` | Shows the previous time for level completion in raw numbers | Long |
| `<level>_cooldown` | Shows the player's cooldown for a level (`Formatted as timer string`) | String |
| `<level>_cooldown_raw` | Shows the player's cooldown for a level in raw numbers | Long |
| `<level>_best_achieved` | Shows when the player's best time was achieved (`Formatted as date`) | String |
| `<level>_bes_-achieved_raw` | Shows when the player's best time was achieved as raw numbers | Long |
| `<level>_average_time` | Shows the player's average time for a level (`Formatted as timer string`) | String |
| `<level>_average_time_raw` | Shows the player's average time for a level in raw numbers | Long |
| `<level>_max_checkpoints` | Shows the player's max checkpoints for a level | Integer |
| `<level>_position` | Shows the player's position on the leaderboard for a level | Integer |
| - | - | - |
| Leaderboard Stats | These placeholders require the level id and rank number | - |
| `get_<level>_<rank>_name` | Shows the player's name for a level and rank | String |
| `get_<level>_<rank>_time` | Shows the player's time for a level and rank (`Formatted as timer string`) | String |
| `get_<level>_<rank>_time_raw` | Shows the player's time for a level and rank in raw numbers | Long |
| `get_<level>_<rank>_attempts` | Shows the player's attempts for a level and rank | Integer |



