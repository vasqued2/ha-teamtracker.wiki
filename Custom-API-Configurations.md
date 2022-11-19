Custom API Configurations allow you to set up APIs for teams that play in leagues that are not natively supported by the Team Tracker integration.  This is particularly useful for soccer, where ESPN has APIs that support over 100 international leagues.

To set up a Custom API configuration, you must
1. Set `league_id`to `XXX` to indicate you are setting up a Custom API Configuration.  
2. Set the `sport_path` to the desired value.
3. Set the `league_path` to the desired value.

You can set up a Custom API Configuration with the GUI or YAML.

The instructions below give more information on how to determine the values to use for `sport_path` and `league_path`.

**Determining the correct values for `sport_path` and `league_path` when setting up custom API configurations:**

Although it may be outdated, the simplest way to determine valid values for `sport_path` and `league_path` to is to:
1. Visit the [ESPN API Explorer](http://www.espn.com/apis/devcenter/io-docs.html) page.
2. Click on the _Score and Schedules API_ section to expand it.
3. Select the desired `sportName `from the first drop down.  Use this value in all lower case as your `sport_path`.
4. Select the desired `leagueName `from the second drop down. Use this value in all lower case as your `league_path`.


**The following custom API configurations are confirmed to have worked:**

Fifa Friendlies
```
# Custom Integration - 
  - platform: teamtracker
    league_id: XXX
    team_id: USA
    sport_path: soccer
    league_path:  fifa.friendly
    name: tt_fifa
```
Australian Rules Football
```
# Custom Integration - 
  - platform: teamtracker
    league_id: XXX
    team_id: SYD
    sport_path: australian-football
    league_path:  afl
    name: tt_afl
```