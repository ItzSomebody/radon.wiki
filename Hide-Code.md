Like many other Java bytecode obfuscators, Radon also supports the ability to apply synthetic/bridge modifiers to a class/method/field's access flags. This will hide code against unsuspecting ~~and trash~~ decompilers.

Before:
```java
package me.itzsomebody.counter;

import java.util.zip.*;
import org.objectweb.asm.tree.*;
import org.objectweb.asm.*;
import java.util.*;
import java.awt.event.*;
import java.io.*;
import java.awt.*;
import javax.swing.*;

public class Counter extends JFrame
{
    private JTextField field;
    private static int classCounter;
    private static int methodCounter;
    private static int fieldCounter;
    
    public Counter() {
        super();
    }
    
    public static void main(final String[] array) {
        createGUI();
    }
    
    ...
    ...
    ...
}
```

After:
```java
package me.itzsomebody.counter;

import java.util.zip.*;
import org.objectweb.asm.tree.*;
import org.objectweb.asm.*;
import java.util.*;
import java.awt.event.*;
import java.io.*;
import java.awt.*;
import javax.swing.*;

public class Counter extends JFrame
{
}
```
