There are important differences with ESPN's cricket API compared to other sports.

* The ESPN API for cricket does not allow multiple days to be requested at once, therefore games will show up as `NOT_FOUND` until less than 24 hours before they start. If ESPN ever supports multiple dates in a single call, the sensor will automatically pull them in.  _DO NOT REPORT A DEFECT OR ASSUME YOU SET THE SENSOR UP INCORRECTLY UNLESS [https://www.espncricinfo.com/](https://www.espncricinfo.com/) SHOWS THE GAME IN PROGRESS AND YOU ARE STILL GETTING_ `NOT_FOUND`.
* Like soccer, teams can play in multiple "leagues" and a sensor will need to be set up for each one of them to track all of the games.
* League IDs are unique numerical values that come from [https://www.espncricinfo.com/](https://www.espncricinfo.com/)
* There is no native support for any cricket leagues. You have to set up a Custom API Configuration.

Here is sample YAML that creates a sensor using a Custom API Configuration for the Hobart Hurricanes (HH) in the Big Bash League:
```
  - platform: teamtracker
    league_id: XXX
    sport_path: cricket
    league_path: 1324623
    team_id: HH
    name: hobart_hurricanes
```
You can get the values for the league_path and team_id from [https://www.espncricinfo.com/](https://www.espncricinfo.com/) with the following steps:
1.  Once at [https://www.espncricinfo.com/](https://www.espncricinfo.com/), Navigate to the the summary page of a game involving the team you want to track in the league you want to track.
2.  For the example above, I used:  [https://www.espncricinfo.com/series/big-bash-league-2022-23-1324623/hobart-hurricanes-vs-adelaide-strikers-26th-match-1324649/live-cricket-score](https://www.espncricinfo.com/series/big-bash-league-2022-23-1324623/hobart-hurricanes-vs-adelaide-strikers-26th-match-1324649/live-cricket-score)
3.  The number for the league_path comes from the URL (1324623)
4.  The team_id is the short name used by ESPN to identify the team on the page (HH).

