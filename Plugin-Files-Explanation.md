# Table of contents

#### Basic files

- [arenas.yml](#arenasyml)
- [config.yml](#configyml)
- [mysql.yml](#mysqlyml)

#### Additional content

- [Stats storage types](#stats-storage-types)

## Basic files 

### arenas.yml

This file is only for in-game usage. It's not recommended to edit it while the
server is on! The file contains all information about created arenas.

### config.yml

config.yml is very well commented. No need to explain more any part of it.

##### Part of config.yml

![Imgur](https://i.imgur.com/ECFi3o8.png)

#### mysql.yml
Here you can set up MySQL plugin configuration. You need to enable MySQL<br> first in **config.yml**. Set **DatabaseActivated** option to **true**.

**This is mysql.yml file with explanations of individual options.**<br>
![Imgur](https://i.imgur.com/LDdAe67.png)

## Additional content

### Stats storage types

### Current stats storage types for player statistics:
- Flat file (.yml) - enabled by default
- MySQL (database) - can be enabled in config.yml (see [mysql.yml](#mysqlyml))



