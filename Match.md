## Get matchs by competition

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
MatchListModel actual = jfdataManager.getMatchByCompetition(2015);
```

## Get matchs by team
```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
MatchListModel actual = jfdataManager.getMatchByTeam(527);
```

## Get match by id

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
MatchModel actual = jfdataManager.getMatch(238997);
```

## Match Class Diagram

![Match](https://pictr.com/images/2018/09/01/0EMHwG.gif)