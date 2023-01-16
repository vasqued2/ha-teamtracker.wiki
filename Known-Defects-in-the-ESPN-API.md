Defects in the ESPN API cannot be corrected by the sensor.  It will simply report the incorrect information provided by ESPN.

The following defects in the ESPN API are known:

| Defect | Description | Manifestation |
| --- | --- | --- |
| `timeouts` not updated for NCAAF games | ESPN always reports that each team has 3 timeouts for NCAAF games.  This information is not updated throughout the game.  | The sensor will always report `team_timeouts` and `opponent_timeouts` as being 3.  If desired, timeout information can be hidden in the ha-teamtracker-card by including `show_timeouts: False` in the card definition. |
| `win_probability` and `timeouts` not returned for basketball games | The API does not return `win_probability` or `timeout` information for basketball games. | `win_probability` and `timeouts` has a value of `null` and are not displayed on the card |

The following functionality generally works, however there have been instances where it does not.

| Defect | Description | Manifestation |
| --- | --- | --- |
| `shots_on_target` not always updated for NHL games | The API generally returns Saves statistics (which is used to calculate `shots_on_target`) for NHL games, however an instance was caught where the information was not returned by the API until midway through a pre-season game. | `shot_on_target` has a value of `null` |
| `opponent_logo` not always returned for NBA games | The API generally returns `opponent_logo` information for NBA games, however for a preseason game against a non-NBA opponent, no logo was supplied. | `opponent_logo` set to a logo indicating an error |
| `team_logo` and `opponent_logo` may be outdated | The API generally returns team logos, however for a specific soccer team in a minor league, it was reported that the API returned an old logo that was recently replaced. | The old logo is returned instead of the new logo |