## Table of contents
- [Maven Dependency](#maven-dependency)
- [Gradle Dependency](#gradle-dependency)
- KOTL Events
  - [Arena Events](#arena-events)
  - [Player Events](#player-events)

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
    <version>2.8.1</version>
    <scope>compile</scope>
</dependency>
```

#### Gradle Dependency

```
repositories {
    maven { url 'https://jitpack.io' }
}
```
```
dependencies {
    compileOnly group: "com.github.Despical", name: "KOTL", version: "2.8.1;
}
```

### Player Events
* KOTLPlayerEnterArenaEvent
* KOTLPlayerLeaveArenaEvent
* KOTLPlayerStatisticChangeEvent

### Arena Events
* KOTLNewKingEvent