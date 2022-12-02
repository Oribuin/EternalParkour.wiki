## config.yml

| Option                   | Description                                                               | Default                                       |
|--------------------------|---------------------------------------------------------------------------|-----------------------------------------------|
| `locale`                 | Changes the language of the plugin to a language in the `/locale` folder. | `en_US`                                       |
| <br/>                    |                                                                           |                                               |
| **Leaderboard Settings** | Change all the options for the leaderboard here                           |                                               |
| `max-size`               | The maximum players to show on the leaderboard.                           | `10`                                          |
| `auto-update`            | Whether the leaderboard should update automatically.                      | `true`                                        |
| `update-interval`        | The amount of ticks between each leaderboard update. (20 Ticks = 1s       | `120000`                                      |
| `players-per-page`       | The amount of players to show per page.                                   | `10`                                          |
| `date-format`            | The date format to use for the leaderboard.                               | `dd/MMM/yyyy HH:mm:ss`                        |
| <br/>                    |                                                                           |                                               |
| **Running Actionbar**    | Change the options for the actionbar while doing a parkour run.           |                                               |
| `enabled`                | Whether the actionbar should be enabled.                                  | `true`                                        |
| `message`                | The message to show in the actionbar.                                     | `<gradient:#00B4DB:#0083B0>Time &7- &f%time%` |
| `update-interval`        | The amount of ticks between each actionbar update. (20 Ticks = 1s)        | `1`                                           |
| `use-minimessage`        | Whether to use minimessage for the actionbar.                             | `false`                                       |
| <br/>                    |                                                                           |                                               |
| **Editor Visualiser**    | Change the options for the editor visualiser.                             |                                               |
| `enabled`                | Whether the visualiser should be enabled.                                 | `true`                                        |
| `update-interval`        | The amount of ticks between each visualiser update. (20 Ticks = 1s)       | `5`                                           |
| `start-color`            | The color of the start region.                                            | `#32CD32`                                     |
| `finish-color`           | The color of the finish region.                                           | `#FF0000`                                     |
| `checkpoint-color`       | The color of the checkpoint region.                                       | `#FFFF00`                                     |
| `level-color`            | The color of the parkour region.                                          | `#6495ED`                                     |