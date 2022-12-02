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


