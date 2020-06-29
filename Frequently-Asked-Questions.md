## Table of contents
- [Limitation of liability disclaimer](#limitation-of-liability-disclaimer)
- [What versions do support King of the Ladder?](#supported-versions-of-king-of-the-ladder)
- [When will King of the Ladder support 1.16 and above?](#supported-versions-of-king-of-the-ladder)
- [What are scoreboard variables?](#scoreboard-variables)

### Limitation of liability disclaimer

**King of the Ladder** plugin **SHOULD BE RUN** on a separate world when using it on<br> multi-mode servers like Factions, Survival, SkyBlock etc.

#### What King of the Ladder modifies in the world:
- Might not be compatible with other minigames (game behavior may broke)

![Imgur](https://i.imgur.com/SSv1gQG.png)

#### Supported versions of King of the Ladder
Supported versions are currently 1.8.3-1.16.1. If your plugin doesn't startup and<br>you don't have this version you're receiving this message:
```php
_   _           _                                                    _                _
 | \ | |   ___   | |_     ___   _   _   _ __    _ __     ___    _ __  | |_    ___    __| |
 |  \| |  / _ \  | __|   / __| | | | | | '_ \  | '_ \   / _ \  | '__| | __|  / _ \  / _` |
 | |\  | | (_) | | |_    \__ \ | |_| | | |_) | | |_) | | (_) | | |    | |_  |  __/ | (_| |
 |_| \_|  \___/   \__|   |___/  \__,_| | .__/  | .__/   \___/  |_|     \__|  \___|  \__,_|
                                       |_|     |_|
Your server version is not supported by King of the Ladder!
Sadly, we must shut off. Maybe you consider changing your server version?
```

#### When will King of the Ladder support 1.16 and above
Now we are supporting wide range of Spigot versions from 1.8.3 to 1.16.1<br>
Check out the new update [here](https://www.spigotmc.org/resources/king-of-the-ladder-1-8-3-1-16-2.80686/).

#### Scoreboard variables
| Variable | Description | Requirements |
| :------: | :---------: | :----------: |
| %arena% | Name of the arena | None |
| %players% | Size of players in arena | None |
| %king% | King's name in arena | None |
| %score% | Total score of player | None |
| %tours_played% | Player's total played tours amount |None |
| [All PlaceholderAPI<br>placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) | Every placeholder supported by PAPI | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) |
