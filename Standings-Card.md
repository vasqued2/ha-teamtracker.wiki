Working Example
```
type: custom:flex-table-card
title: MLS East Standings
sort_by: place
entities:
  include: sensor.bund_scoreboard2
columns:
  - name: '#'
    id: place
    data: entries
    modify: x.stats[10].value
    align: center
  - name: Logo
    data: entries
    modify: '''<img src="'' + x.team.logos[0].href + ''"style="width: 100%">'''
    align: center
  - name: Team
    data: entries
    modify: x.team.name
  - name: GP
    data: entries
    modify: x.stats[0].value
    align: center
  - name: W
    data: entries
    modify: x.stats[6].value
    align: center
  - name: L
    data: entries
    modify: x.stats[1].value
    align: center
  - name: T
    data: entries
    modify: x.stats[5].value
    align: Pts
  - name: Pts
    data: entries
    modify: x.stats[2].value
    align: center
css:
  tbody tr td:nth-child(2): 'width: 10%;'
```