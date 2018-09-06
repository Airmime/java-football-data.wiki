## JFData Wiki

Welcome to the java-football-data wiki! This small java library allows you to get all the football data from the football-data.org API.

## How to use

The first thing to do for use the java library is to [create an account on football-data.org](https://www.football-data.org/client/register) to get a personal token. After that, integrate the library into your project.

You can [download the .jar here](https://github.com/Airmime/java-football-data/releases) and add it to your project, or download the repository and import it as a maven project.

Now you can instantiate the JfdataManager class with your token like this :

```java
JfdataManager jfdataManager = new JfdataManager("MY_TOKEN");
```

The JfdataManager class then allows you to access a set of methods:

* [Get competitions datas](Competition)
* [Get matches datas](Match)
* [Get players datas](Player)
* [Get standings datas](Standing)
* [Get teams datas](Team)

You can also consult the page for unit tests [the page for unit tests](Tests).

## Dependencies

This project is based on the Apache Maven package manager. 

The only external package used in this library is [Google's Gson](https://github.com/google/gson), it allows to transform the JSON object from the football-data.org API into a JAVA object.

Dependencies :

## Football-data.org

All data comes from football-data.org's API, for more informations, [visit the website.](https://www.football-data.org) 