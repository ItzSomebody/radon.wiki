Radon has the ability to pack the contents of a JAR archive into a stub which is decompressed on runtime.

Before:
```
META-INF/MANIFEST.MF
me/
me/itzsomebody/
me/itzsomebody/counter/
me/itzsomebody/counter/Counter.class
META-INF/
...
```

After:
```
EntryPoint.class
stub
META-INF/MANIFEST.MF
```
