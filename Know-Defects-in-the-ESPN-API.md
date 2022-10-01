Defects in the ESPN API cannot be corrected by the sensor.  It will simply report the incorrect information provided by ESPN.

The following defects in the ESPN API are known:

| Defect | Description | Manifestation |
| --- | --- | --- |
| `timeouts` not updated for NCAAF games | ESPN always reports that each team has 3 timeouts for NCAAF games.  This information is not updated throughout the game.  | The sensor will always report `team_timeouts` and `opponent_timeouts` as being 3.  If desired, timeout information can be hidden in the ha-teamtracker-card by including `show_timeouts: False` in the card definition. |

While generally working, instances of the following information not being returned by the ESPN API have been detected, generally during preseason games:

| Defect | Description | Manifestation |
| --- | --- | --- |
| `shots_on_target` not always updated for NHL games | The API generally returns Saves statistics (which is used to calculate `shots_on_target`) for NHL games, however an instance was caught where the information was not returned by the API until midway through a pre-season game. | `shot_on_target` has a value of `null` |
| `win_probability` not always returned for NBA games | The API generally returns `win_probability` information for NBA games, however an instance was caught where the information was not returned by the API for a pre-season game. | `win_probability` has a value of `null` |
| `timeouts` not always returned for NBA games | The API generally returns `timeouts` information for NBA games, however an instance was caught where the information was not returned by the API for a pre-season game. | `timeout` has a value of `null` |
| `opponent_logo` not always returned for NBA games | The API generally returns `opponent_logo` information for NBA games, however for a preseason game against a non-NBA opponent, no logo was supplied. | `opponent_logo` will be set to a logo indicating an error |