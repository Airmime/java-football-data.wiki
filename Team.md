## Get teams by competition

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
TeamListModel actual = jfdataManager.getTeamsByCompetition(2015);
```

## Get team by id

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
TeamModel actual = jfdataManager.getTeam(18);
```

## Team Class Diagram

![Team](https://pictr.com/images/2018/09/01/0EM7Wn.gif)