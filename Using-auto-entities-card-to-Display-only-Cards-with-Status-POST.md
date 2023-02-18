```
type: custom:auto-entities
unique: true
show_empty: false
card:
  type: custom:layout-card
  layout_type: masonry
card_param: cards
filter:
  template: |
    {%- for team in integration_entities("teamtracker") -%}
       {%- if "sensor.tt_" in team -%}
            {%- if not is_state(team, "NOT_FOUND") -%}
                {{{"type": "custom:teamtracker-card",
                   "show_league": true,
                   "entity": team }}},
            {%- endif -%}
        {%- endif -%}
    {%- endfor -%}
sort:
  method: attribute
  attribute: date
```