**Note: You will need a basic understanding of internal class/method/field names to understand how Radon processes 
exclusions.**

Exclusions in Radon are regex-based and are matched using the code in the following file: [https://github.com/ItzSomebody/radon/blob/c84286d9ab86c95edf2c976066c4a78ccd8bbb0a/src/main/java/me/itzsomebody/radon/exclusions/ExclusionManager.java](https://github.com/ItzSomebody/radon/blob/c84286d9ab86c95edf2c976066c4a78ccd8bbb0a/src/main/java/me/itzsomebody/radon/exclusions/ExclusionManager.java)

**The use of `java.util.regex.Matcher#matches()` is intentional and should be considered whilst creating an exclusion.**

* When **classes** are checked for exclusion, the internal name is passed into `pattern`. e.g.
```java
// Check for java.lang.Object and java.lang.String
Exclusion exclusion = new Exclusion("java/lang/(Object|String)");

System.out.println(exclusion.matches("java/lang/Object")); // true
System.out.println(exclusion.matches("java/lang/String")); // true
System.out.println(exclusion.matches("java/lang/String isEmpty()Z")); // false
System.out.println(exclusion.matches("java/lang/Number")); // false
```
```java
// Check for all classes that start with "java.lang" in their internal name
Exclusion exclusion = new Exclusion("java/lang.*");

System.out.println(exclusion.matches("java/lang/Object")); // true
System.out.println(exclusion.matches("java/lang/String")); // true
System.out.println(exclusion.matches("java/lang/String.isEmpty()Z")); // true - be careful when playing with ".*"
System.out.println(exclusion.matches("java/lang/Number")); // true
```

* When **methods** are checked for exclusion, `<internal owner name>.<method name><internal method description>` is
passed into `pattern`. e.g.
```java
// Check for java.lang.String.isEmpty()
Exclusion exclusion = new Exclusion("java/lang/String.isEmpty\\(\\)Z");

System.out.println(exclusion.matches("java/lang/String.isEmpty()Z")); // true
System.out.println(exclusion.matches("java/lang/String.toCharArray()[C")); // false
```
* When **fields** are checked for exclusion, `<internal owner name>.<field name>.<internal field description>` is
passed into `pattern`. e.g.
```java
// Check for java.lang.System.out
Exclusion exclusion = new Exclusion("java/lang/System.out.Ljava/io/PrintStream;");

System.out.println(exclusion.matches("java/lang/System.out.Ljava/lang/PrintStream;")); // true
System.out.println(exclusion.matches("java/lang/System.err.Ljava/lang/PrintStream;")); // false
```
