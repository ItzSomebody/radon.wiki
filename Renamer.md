Class, method, and field names can be the largest giveaway possible as to what something does and is intended for.

Radon fixes this issue by being able to remap classes, methods and fields to nonsensical names impacting the legibility of the code

Before:
```java
    private static void findFields(final ClassNode classNode) {
        for (int i = 0; i < classNode.fields.size(); ++i) {
            ++Counter.fieldCounter;
        }
    }
```

After:
```java
   private static void ꚳꚲꚱꚮꚮꚯ(ꚯꚰꚱꚱꚰꚬ var0) {
      for(int var1 = 0; var1 < var0.ꚬꚯꚬꚬꚯꚰ.size(); ++var1) {
         ++ꚰꚮꚯꚭꚬꚮ;
      }
   }
```
