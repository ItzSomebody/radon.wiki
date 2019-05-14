Java bytecode is incredibly vulnerable to attack due to its easy-to-manipulate structure. Many tools exist to instrument, modify and bend the behavior of Java to an attacker’s will. Even with commercial and enterprise level obfuscators, Java still remains a vulnerable and easy language to attack.

Radon provides a simple solution by laying out the foundation for virtual-machine-based obfuscation and being the first public Java bytecode obfuscator to do so. To achieve this, Radon converts Java bytecode into a custom instruction set which can theoretically be only understood by a custom interpreter. Then, Radon embeds the virtual-machine into the program itself.

Before:
```java
   private static void process(File var0) throws Throwable {
      ZipFile var1 = new ZipFile(var0);
      Enumeration var2 = var1.entries();

      try {
         while(var2.hasMoreElements()) {
            ZipEntry var3 = (ZipEntry)var2.nextElement();
            if (!var3.isDirectory() && var3.getName().endsWith(".class")) {
               InputStream var4 = var1.getInputStream(var3);
               Throwable var5 = null;

               try {
                  ClassReader var6 = new ClassReader(var4);
                  ClassNode var7 = new ClassNode();
                  var6.accept(var7, 0);
                  findMethods(var7);
                  findFields(var7);
               } catch (Throwable var22) {
                  var5 = var22;
                  throw var22;
               } finally {
                  if (var4 != null) {
                     if (var5 != null) {
                        try {
                           var4.close();
                        } catch (Throwable var21) {
                           var5.addSuppressed(var21);
                        }
                     } else {
                        var4.close();
                     }
                  }

               }

               ++classCounter;
            }
         }
      } finally {
         var1.close();
      }
   }
```

After:
```java
   private static void process(File var0) throws Throwable {
      VMContext var10002 = new VMContext(8, 24, 1, new VMTryCatch[]{new VMTryCatch(68, 71, 74, "java/lang/Throwable"), new VMTryCatch(39, 61, 86, "java/lang/Throwable"), new VMTryCatch(39, 61, 92, (String)null), new VMTryCatch(101, 104, 107, "java/lang/Throwable"), new VMTryCatch(86, 94, 92, (String)null), new VMTryCatch(10, 128, 134, (String)null), new VMTryCatch(134, 136, 134, (String)null)});
      var10002.initRegister(new JObject(var0), 0);
      (new VM(var10002)).execute();
   }
```
