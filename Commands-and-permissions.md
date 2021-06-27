## Table of contents

- [Player Commands](#-player-commands)
- [Admin Commands & Permissions](#-admin-commands)

### Commands and permissions

```c#
[<optional argument>] <required argument>
```

#### Player Commands

| Command                 | Permissions | Description |
| :------:                | :---------: | :--------:  |
| /kotl stats<br>(player) | None        | Shows your stats |
| /kotl top <statistic>   | None        | Shows TOP 10 players of<br>specified statistic<br>Statistics: score and tours_played |

#### Admin Commands

| Command | Permissions | Description | Executors |
| :-----: | :---------: | :---------: | :----------------: |
| /kotl create <id> | kotl.admin.create | Creates new<br> arena with<br> specified name | Player |
| /kotl edit <arena> | kotl.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /kotl list | kotl.admin| Prints list of<br> available arenas | Player/Console |
| /kotl reload | kotl.admin | Reloads all game<br> instances they<br> will be stopped.<br>Usage highly discouraged! | Player/Console |
| /kotl delete <arena> | kotl.admin.delete | Deletes specified<br> arena | Player/Console |
 
#### Other Permissions

| Command | Permissions | Description | Valid<br>executors |
| :-----: | :---------: | :---------: | :----------------: |
| None | kotl.updatenotify | Notifies about<br> plugin update<br> on the join | Player |
| General commands<br>(not only kotl commands) | kotl.command.override | Allows to use<br> every command <br>while being<br> in-game | Player |