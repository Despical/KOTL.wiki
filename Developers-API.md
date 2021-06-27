## Table of contents
- [Maven Dependency](#maven-dependency)
- [Gradle Dependency](#gradle-dependency)
- [KOTL Events](#events)

### Using King of the Ladder API
The project isn't in the Central Repository yet, so specifying a repository is needed.<br>
To add this project as a dependency to your project, add the following to your pom.xml:

#### Maven Dependency

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
    <groupId>com.github.Despical</groupId>
    <artifactId>KOTL</artifactId>
    <version>1.2.1</version>
    <scope>compile</scope>
</dependency>
```

### Gradle Dependency
```
repositories {
    maven { url 'https://jitpack.io' }
}
```
```
dependencies {
    compileOnly group: "com.github.Despical", name: "KOTL", version: "1.2.1";
}
```

### King of the Ladder Events
- [KOTLPlayerStatisticChangeEvent](#kotlplayerstatisticchangeevent)

### KOTLPlayerStatisticChangeEvent
This event calls when user's any statistic change.

#### Example
```java
@EventHandler
public void onStatChange(KOTLPlayerStatisticChangeEvent event){
    StatsStorage.StatisticType stat = event.getStatisticType();
    int value = event.getNumber();

    event.getPlayer().sendMessage("Updated statistic name: " + stat.name() + " , Updated value: " + value);
    }
```

### Statistic Types

| Statistic name (enum) | Statistic identifier<br>(string) (for<br>advanced things) | Persistent | Description |
| :-------------------: | :-------------------------------------------------------: | :--------: | :---------: |
| TOURS_PLAYED | toursplayed | true | Played tours<br>amounts |
| SCORE | score | true | Total score<br>amount |