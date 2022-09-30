**The following custom API configurations are confirmed to have worked:**

Fifa Friendlies
```
# Custom Integration - 
  - platform: teamtracker
    league_id: XXX
    team_id: USA
    sport_path: soccer
    league_path:  fifa.friendly
    name: test_tt_all_test19
```
Champions League
```
# Custom Integration - 
  - platform: teamtracker
    league_id: XXX
    team_id: USA
    sport_path: soccer
    league_path:  uefa.champions
    name: test_tt_all_test20
```

**The following custom API configurations do not work:**

PGA
```
  - platform: teamtracker
    league_id: XXX
    team_id: McIlroy
    sport_path: golf
    league_path:  pga
    name: test_tt_all_teste04
```