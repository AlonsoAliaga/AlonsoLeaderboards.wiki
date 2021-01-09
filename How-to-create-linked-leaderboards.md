# How to create linked leaderboards (ADDED IN 🔰 1.0-BETA)
To create leaderboards based on placeholders from PlaceholderAPI follow make sure the following:
1) PlaceholderAPI is installing and working correctly.
2) The placeholder you want to use returns a integer or double (decimals)
3) The display placeholder you want to use is working (doesn't return same placeholder)
4) Make sure the identifier you want doesn't exist already or was added by other plugin.\
\
You can now move to the next step!
# Creating leaderboards based on placeholders from PlaceholderAPI and displaying other!
For this example we will use the following information:\
* Our identifier will be "top-leagues".
* Placeholder used will be %alonsoleagues_points% which returns player points in [AlonsoLeagues](https://www.spigotmc.org/resources/84268/) plugin.
* Placeholder we want to display will be %alonsoleagues_league_display% which returns player league with colors (string) in [AlonsoLeagues](https://www.spigotmc.org/resources/84268/) plugin.
* Delay time for updates will be 1 minute. (Value: 1)
* Order will be decreasing (Highest to lowest) (Value: true)
* We don't want decimal support. (Value: false)\
\
⚠️ **Let's start!**

1) Type the command `/alonsoleaderboards createlinked` and DON'T RUN IT!
2) Type the identifier you want. In this case "top-leagues" and add space.
3) Type the placeholder to be tracked. In this case %alonsoleagues_points% and add space.
4) Type the placeholder to be displayed. In this case %alonsoleagues_league_display% and add space.
5) Type the delay for updates/save data. In this case `1` and add space.
6) Type order value, since we want it to be highest to lowest it will be true.
7) Since this is a points leaderboard, we disable decimal support.
8) Final command will look like this:\
`/alonsoleaderboards createlinked top-leagues %alonsoleagues_points% %alonsoleagues_league_display% 1 true false`
8) Run the command.\
\
🎉 **CONGRATULATIONS! LINKED LEADERBOARD IS NOW CREATED!**\
Tracked data will now be provided by %alonsoleagues_points% but displayed data will be %alonsoleagues_league_display%!
\
Follow [**this guide**](https://github.com/AlonsoAliaga/AlonsoLeaderboards/wiki/How-to-place-leaderboards) to use and test your leaderboards.