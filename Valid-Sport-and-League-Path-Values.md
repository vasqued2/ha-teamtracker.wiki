As  of Feb 20, 2023, this is a list of valid `sport_path` values returned by [this API](http://sports.core.api.espn.com/v2/sports):
* australian-football
* baseball
* basketball
* cricket
* field-hockey
* football
* golf
* hockey
* lacrosse
* mma
* racing
* rugby
* rugby-league
* soccer
* tennis
* volleyball
* water-polo

Valid `league_paths` for a given `sport_path` can the obtained by calling this API with the desired sport:
http://sports.core.api.espn.com/v2/sports/{SPORT_PATH}/leagues?lang=en&region=us