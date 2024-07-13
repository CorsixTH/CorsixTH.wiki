Custom campaigns are user made sets of levels for the player to complete. ChrizmanTV's campaign and the example below are included in the game, and more may be found in the [Community Content repository.](https://github.com/CorsixTH/CommunityContent) These configuration files must be valid Lua, which is easy to learn from [long](https://www.lua.org/pil/contents.html) or [short tutorials](https://learnxinyminutes.com/docs/lua/) and confirm with [Luacheck.](https://github.com/lunarmodules/luacheck)

## Fields
| Field | Use | Required | Localisable | Limitations |
|--|--|--|--|--
| name | Custom Campaign dialog | Yes | No | 29 characters |
| description | Custom Campaign dialog | Yes | Yes | Unlimited text |
| movie | Is the movie played before each level | No | N/A | Note A |
| levels | Levels of the campaign | Yes | N/A | Note B |
| winning_text | Message given after winning the final level | Yes | Yes |

Note A: The movie has 12 steps, a four level campaign will start at 8 to end at 12. A 14 level campaign will show the level 1 movie step before the first three levels, in order to not go over 12.  
Note B: Levels is a table of filenames that exist in the relevant folders, or the original game.

### Localisation
The description and winning text fields can be localised by creating a table with the `_table` suffix. In this table, each field is named for the language's standard two-letter code, found at the top of the [language files](https://github.com/CorsixTH/CorsixTH/tree/master/CorsixTH/Lua/languages) after the English name.

### Example
```lua
name = "Example campaign"

description = "This is an example campaign where you get the chance to play " ..
  "through some of the levels shipped with CorsixTH. Happy gaming!"

description_table = {
  en = "This is an example campaign where you get the chance to play " ..
    "through some of the levels shipped with CorsixTH. Happy gaming!",
  fr = "Ceci est un exemple de campagne où vous avez la chance de jouer " ..
    "à certains des niveaux fournis avec CorsixTH. Bon jeu !",
}

movie = true

levels = {
  "finisham.level",
  "avatar.level",
  "confined_v5.level",
  "st.peter's.level",
}

winning_text_table = {}
winning_text_table.en = "Congratulations! You have successfully completed all the levels."
winning_text_table.fr = "Toutes nos félicitations! Vous avez terminé avec succès tous les niveaux."
```