## Execute unit tests

The project contains a set of unit tests based on the Junit 4.12 framework, allowing to test all the methods of the library.

To do this, it is necessary to insert your personal token in the ConfigTest class.

```java
abstract public class ConfigTest {
	public final static String TOKEN = "YOUR_TOKEN";
}
```

After that, you can execute the following command that will launch all the tests.

```java
mvn test
```



