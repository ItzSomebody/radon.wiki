Exclusions are always in the the following format: `<ExclusionType>: <Pattern>`. The exclusion patterns are treated as **regular expressions**.

To exclude methods, you must use the format: `<ExclusionType>: <ContainingClass>.<MethodName><MethodDescription>`. Fields are excluded in the format `<ExclusionType>: <ContainingClass>.<FieldName>.<FieldDescription>`.

All classes, methods, and fields are checked against exclusion __***at their internal bytecode representations***__. This means that

```java
package me.itzsomebody;

public class Test {
    public static void main(String[] args) {
        System.out.println("Test");
    }
}
```

will be seen checked as `me/itzsomebody/Test.main([Ljava/lang/String;)V` to Radon.

For example, `string_encryption: me/itzsomebody/test/.*` will exclude all classes in the package `me.itzsomebody.test` from having strings encrypted.
