## Table of contents

- [Player Commands and Permissions](#player-commands)
- [Admin Commands and Permissions](#admin-commands)
- [Other Permissions](#other-permissions)

#### Commands and Permissions

```c#
[<optional argument>] <required argument>
```

#### Player Commands

| Command                 | Permission | Description |
| :------:                | :---------: | :--------:  |
| /kotl stats | None      | Shows your stats |
| /kotl top   | None      | Shows TOP 10 players of<br>specified statistic<br>Statistics: score and tours_played |

#### Admin Commands

| Command | Permission | Description | Executor |
| :-----: | :---------: | :---------: | :----------------: |
| /kotl create | kotl.admin.create | Creates new<br>arena with<br> specified name | Player |
| /kotl edit | kotl.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /kotl list | kotl.admin| Prints list of<br>available arenas | Both |
| /kotl reload | kotl.admin | Reloads all game<br>instances they<br>will be stopped. | Both |
| /kotl delete | kotl.admin.delete | Deletes specified<br> arena | Both |
| /kotl kick | kotl.admin.kick | Kicks specified player<br>if they're playing | Both |
| /kotl help | kotl.admin.help | Sends commands and descriptions | Both |
 
#### Other Permissions

| Command | Permission | Description |
| :-----: | :---------: | :---------: |
| None | kotl.updatenotify | Notifies about<br>plugin update<br>on the join |
| General commands<br>(not only KOTL commands) | kotl.command.override | Allows to use<br>every command<br>while being<br>in-game |