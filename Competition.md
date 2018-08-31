## Get all competitions

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
CompetitionListModel actual = jfdataManager.getAllCompetitions();
```

## Get competition by id

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
CompetitionModel actual = jfdataManager.getCompetition(2015);
```

## Competition Class Diagram

![Competition](https://pictr.com/images/2018/09/01/0E8X0Q.gif)