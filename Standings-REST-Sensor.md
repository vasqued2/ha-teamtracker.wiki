To create a sensor to pull back standings, use the following as a template to create a REST sensor

```
  - platform: rest
    name: {SENSOR_NAME}
    scan_interval: {SCAN_INTERVAL}
    resource: https://site.web.api.espn.com/apis/v2/sports/{SPORT_PATH}/{LEAGUE_PATH}/standings?type={STANDINGS_TYPE}&level={STANDINGS_LEVEL}
    value_template: "{{ now() }}"
    json_attributes_path: "{JSON_PATH}['standings']"
    json_attributes:
      - entries
```
How to replace the values in the template:

* `{SENSOR_NAME}` - The name of your sensor
* `{SCAN_INTERVAL}` - The interval between API calls in seconds.  Do not call the API more frequently than once per hour, which is 3600 seconds.
* `{SPORT_PATH}` - The sport_path used for the API call in the TeamTracker sensor.
* `{LEAGUE_PATH}` - The league_path used for the API call in the TeamTracker sensor.
* `{STANDINGS_TYPE}` - The type of standings returned by the API.
> * `0` - Overall Standings
> * `1` - Varies based on league
> * `2` - Varies based on league
> * `3` - Varies based on league
* `{STANDINGS_LEVEL}` - The number of the level of standings to return
> * `0` - Returns one set of standings, top to bottom standings for all teams in the league
> * `1` - Returns multiple sets of sub-standings going one level down (i.e. Conference level)
> * `2` - Returns multiple sets of sub-standings going two levels down (i.e. Division level)
* `{JSON_PATH}` - The JSON path to the standings.  Varies based on {STANDINGS_LEVEL}
> * If the `{STANDINGS_LEVEL}` is 1, use the value `$`
> * If the `{STANDINGS_LEVEL}` is 2, the the value `$['children'][x]`,where x is the index to the standings you want to use.
> * If the `{STANDINGS_LEVEL}` is 3, the the value `$['children'][x]['children'][y]`,where x and y are the indices to the standings you want to use.


Working example
```
  - platform: rest
    name: NHL Standings
    scan_interval: 3600
    resource: https://site.web.api.espn.com/apis/v2/sports/hockey/nhl/standings?type=0&level=2
    value_template: "{{ now() }}"
    json_attributes_path: "$['children'][0]['standings']"
    json_attributes:
      - entries
```