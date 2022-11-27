**Is there a more detailed set up guide?**

[Danny](https://smarthomepursuits.com/author/nichewolf22/) at [Smart Home Pursuits](https://smarthomepursuits.com/) has written a [great guide providing step-by-step instructions](https://smarthomepursuits.com/teamtracker-integration-home-assistant-real-time-sports-scores/) for setting up a TeamTracker sensor including how to pull in information on upcoming games beyond what is available via the ESPN API from Google Calendar.

**Why is the state of the sensor NOT_FOUND?**

See the [NOT_FOUND Troubleshooting](https://github.com/vasqued2/ha-teamtracker/wiki/Troubleshooting:--State-=--NOT_FOUND) section of the Wiki

**Why is the state of the sensor unavailable?**

See the [unavailable Troubleshooting](https://github.com/vasqued2/ha-teamtracker/wiki/Troubleshooting:--State-=--unavailable) section of the Wiki

**Does the sensor support sports such as rugby and water polo?**

It might, but I haven't tested them to confirm.

The integration supports games between two competitors. As long as an ESPN API exists, it should be possible to set up a Custom API configuration to call it. If so, please update the [Custom API Configuration](https://github.com/vasqued2/ha-teamtracker/wiki/Custom-API-Configurations) portion of the Wiki with the information.

There may be sport-specific variances that cause it to fail.  If you run into problems, please report them in the Issues section.

**Does the sensor support sports such as tennis, golf, MMA, racing, etc?**

Support of these sports is in beta.

The integration supports games between two competitors.  Events with multiple competitors (i.e. golf, racing) or involving multiple competitions (i.e. tennis tournaments, MMA events) are only in beta at this time.

**Why is my homeassistant_v2.db file growing since I started using the teamtracker integration?**

By default, Home Assistant saves the prior states of sensors for 10 days.  Because the team_tracker sensor updates every 10 seconds while a game in going on, all of these updates are saved.  This can cause the database to grow significantly.  

See the section on [Turning Off the Recorder](https://github.com/vasqued2/ha-teamtracker/wiki/Turning-off-the-Recorder-for-Teamtracker-Sensors) to change the default functionality.
