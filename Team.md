## Get teams by competition

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
TeamListModel actual = jfdataManager.GetTeamsByCompetition(2015);
```

## Get team by id

```java
JfdataManager jfdataManager = new JfdataManager(TOKEN);
TeamModel actual = jfdataManager.GetTeam(18);
```

## Team Class Diagram

![Team](https://pictr.com/images/2018/09/01/0EM7Wn.gif)