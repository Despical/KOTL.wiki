## Table of contents
- [Maven Repository](#maven-repository)
- [Stats Storage](#stats-storage)

# Maven Repository
Maven repository usually contains latest releases, if not, please check in few days if<br> release is there.

##### How to accsess repo:
1. Add repository
```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
2. Add the dependency
```xml
 <dependencies>
            <dependency>
            <groupId>com.github.Despical</groupId>
            <artifactId>KOTL</artifactId>
            <version>1.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```

# Events 
- [KOTLPlayerStatisticChangeEvent](#kotlplayerstatisticchangeevent)

## KOTLPlayerStatisticChangeEvent
The event is called when the player receives a new statistic.

#### Example:
```java
    @EventHandler
    public void onStatChange(KOTLPlayerStatisticChangeEvent event){
        StatisticType stat = e.getStatisticType();
        int statNumber = e.getNumber();
        e.getPlayer().sendMessage("Your statistic " + stat.getName() + " has changed to " + statNumber);
    }
```
**event#getPlayer()** - returns player involved in this event

**event#getArena()** - returns arena player is playing (player is always in arena when this event is called)

**event#getStatisticType()** - returns statistic of StatsStorage.StatisticType enum

**event#getNumber()** - returns current value of statistic

**event.getPreviousState()** - returns arena state before change

**event.getState()** - returns current arena state

**event#getArena()** - returns existing arena that is stopped

# Stats Storage

## Table of contents
- [Retrieving online players stats](#retrieving-online-players-stats)
- [Requesting sorted statistics of all players](#requesting-sorted-statistics-of-all-players)
- [Statistic types](#available-statistic-types)

#### Retrieving online players stats
You can easily get online players stats using KOTL API - Stats Storage class.

#### Example:
```java
    public int getScore(Player p){
        return StatsStorage.getUserStats(p, StatsStorage.StatisticType.SCORE);
    }
```
Very easy, right?

#### Requesting sorted statistics of all players
To access sorted statistics hMap with players you must call it from StatsStorage<br> class.

#### Example:
```java
    public void printBestStats(StatsStorage.StatisticType statistic){
        Map<UUID, Integer> statsMap = StatsStorage.getStats(statistic);
        UUID[] uuidsArray = (UUID[]) StatsStorage.getStats(statistic).keySet().toArray();
        for (int i = 0; i < 10; i++){
            Bukkit.broadcastMessage("#" + i + " UUID: " + uuidsArray[i] + ", stats: " + statsMap.get(uuidsArray[i]));
        }
    }
```
![Imgur](https://i.imgur.com/aR8BUxJ.png)

#### Available statistic types

| Statistic name (enum) | Statistic identifier<br>(string) (for<br>advanced things) | Persistent | Description |
| :-------------------: | :-------------------------------------------------------: | :--------: | :---------: |
| TOURS_PLAYED | toursplayed | true | Played tours<br>amounts |
| SCORE | score | true | Total score<br>amount |