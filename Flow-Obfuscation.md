Java bytecode is very close to its source code compared to something like machine code; therefore, it is significantly easier to decompile a function and get a very-close if not perfect resemblance of the original code.

Radon actively fights this using multiple transformations which destroys the original flow when decompiled.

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
    private static void findFields(final ClassNode classNode) {
    Label_0341:
        while (true) {
            final boolean ulo = Counter.uLO;
            boolean b;
            try {
                b = ulo;
            }
            catch (Rra rra) {
                rra.pTi();
                throw rra;
            }
        Block_53:
            while (true) {
                final boolean b2 = b;
                try {
                    if (b2) {
                        return;
                    }
                }
                catch (Rra rra2) {
                    rra2.pTi();
                    throw rra2;
                }
                Label_0379: {
                    break Label_0379;
                    try {
                        return;
                    }
                    catch (Rra rra3) {
                        rra3.pTi();
                        throw rra3;
                    }
                    continue;
                }
                final int aUc = Counter.AUc;
                int n;
                try {
                    n = aUc;
                }
                catch (Rra rra4) {
                    rra4.pTi();
                    throw rra4;
                }
                final boolean b3 = b;
                try {
                    if (b3) {
                        return;
                    }
                }
                catch (Rra rra5) {
                    rra5.pTi();
                    throw rra5;
                }
                final boolean imN = Counter.imN;
                boolean b4;
                try {
                    b4 = imN;
                }
                catch (Rra rra6) {
                    rra6.pTi();
                    throw rra6;
                }
                final boolean b5 = b;
                try {
                    if (b5) {
                        return;
                    }
                }
                catch (Rra rra7) {
                    rra7.pTi();
                    throw rra7;
                }
                final boolean b6 = b;
                try {
                    if (b6) {
                        return;
                    }
                }
                catch (Rra rra8) {
                    rra8.pTi();
                    throw rra8;
                }
                final int n2 = 0;
                int n3;
                try {
                    n3 = n2;
                }
                catch (Rra rra9) {
                    rra9.pTi();
                    throw rra9;
                }
                boolean b7;
                try {
                    b7 = b;
                }
                catch (Rra rra10) {
                    rra10.pTi();
                    throw rra10;
                }
                try {
                    if (b7) {
                        return;
                    }
                }
                catch (Rra rra11) {
                    rra11.pTi();
                    throw rra11;
                }
            Label_0258_Outer:
                while (!b) {
                    int n4;
                    try {
                        n4 = n3;
                    }
                    catch (Rra rra12) {
                        rra12.pTi();
                        throw rra12;
                    }
                    List fields;
                    try {
                        fields = classNode.fields;
                    }
                    catch (Rra rra13) {
                        rra13.pTi();
                        throw rra13;
                    }
                    int size;
                    try {
                        size = fields.size();
                    }
                    catch (Rra rra14) {
                        rra14.pTi();
                        throw rra14;
                    }
                    Label_0715: {
                        try {
                            if (n4 >= size) {
                                break Label_0715;
                            }
                        }
                        catch (Rra rra15) {
                            rra15.pTi();
                            throw rra15;
                        }
                        if (b || b) {
                            break;
                        }
                        ++Counter.fieldCounter;
                        if (b) {
                            break;
                        }
                        Block_47: {
                            if (n != 0) {
                                boolean b8;
                                try {
                                    b8 = b;
                                }
                                catch (Rra rra16) {
                                    rra16.pTi();
                                    throw rra16;
                                }
                                if (b8) {
                                    break;
                                }
                                final boolean b9 = b;
                                try {
                                    if (b9) {
                                        break;
                                    }
                                }
                                catch (Rra rra17) {
                                    rra17.pTi();
                                    throw rra17;
                                }
                                final int n5 = n;
                            Label_0258:
                                while (true) {
                                    Label_0302: {
                                        Label_0214: {
                                            boolean b14 = false;
                                            Label_0162: {
                                                while (true) {
                                                    Label_0118: {
                                                        boolean b12 = false;
                                                        Label_0082: {
                                                            try {
                                                                switch (n5) {
                                                                    case 0: {
                                                                        break Label_0030;
                                                                    }
                                                                    case 1: {
                                                                        break Label_0082;
                                                                    }
                                                                    case 2: {
                                                                        break Label_0118;
                                                                    }
                                                                    case 3: {
                                                                        break Label_0162;
                                                                    }
                                                                    case 4: {
                                                                        break Label_0214;
                                                                    }
                                                                    case 5: {
                                                                        break Label_0258;
                                                                    }
                                                                    case 6: {
                                                                        break Label_0302;
                                                                    }
                                                                }
                                                            }
                                                            catch (Rra rra18) {
                                                                rra18.pTi();
                                                                throw rra18;
                                                            }
                                                            break Block_47;
                                                            boolean b10;
                                                            try {
                                                                b10 = b;
                                                            }
                                                            catch (Rra rra19) {
                                                                rra19.pTi();
                                                                throw rra19;
                                                            }
                                                            try {
                                                                if (b10) {
                                                                    break;
                                                                }
                                                            }
                                                            catch (Rra rra20) {
                                                                rra20.pTi();
                                                                throw rra20;
                                                            }
                                                            final boolean b11 = b;
                                                            try {
                                                                if (b11) {
                                                                    break;
                                                                }
                                                            }
                                                            catch (Rra rra21) {
                                                                rra21.pTi();
                                                                throw rra21;
                                                            }
                                                            break Label_0118;
                                                            try {
                                                                b12 = b;
                                                            }
                                                            catch (Rra rra22) {
                                                                rra22.pTi();
                                                                throw rra22;
                                                            }
                                                        }
                                                        if (b12 || b) {
                                                            break;
                                                        }
                                                        try {
                                                            break Label_0214;
                                                        }
                                                        catch (Rra rra23) {
                                                            rra23.pTi();
                                                            throw rra23;
                                                        }
                                                    }
                                                    final boolean b13 = b;
                                                    try {
                                                        if (b13) {
                                                            break;
                                                        }
                                                    }
                                                    catch (Rra rra24) {
                                                        rra24.pTi();
                                                        throw rra24;
                                                    }
                                                    if (!b) {
                                                        continue Label_0258_Outer;
                                                    }
                                                    break;
                                                }
                                                break;
                                                try {
                                                    b14 = b;
                                                }
                                                catch (Rra rra25) {
                                                    rra25.pTi();
                                                    throw rra25;
                                                }
                                            }
                                            try {
                                                if (b14) {
                                                    break;
                                                }
                                            }
                                            catch (Rra rra26) {
                                                rra26.pTi();
                                                throw rra26;
                                            }
                                            boolean b15;
                                            try {
                                                b15 = b;
                                            }
                                            catch (Rra rra27) {
                                                rra27.pTi();
                                                throw rra27;
                                            }
                                            if (!b15) {
                                                break Label_0302;
                                            }
                                            break;
                                        }
                                        final boolean b16 = b;
                                        try {
                                            if (b16) {
                                                break;
                                            }
                                        }
                                        catch (Rra rra28) {
                                            rra28.pTi();
                                            throw rra28;
                                        }
                                        if (b) {
                                            break;
                                        }
                                        try {
                                            break Label_0302;
                                        }
                                        catch (Rra rra29) {
                                            rra29.pTi();
                                            throw rra29;
                                        }
                                        if (b) {
                                            break;
                                        }
                                        if (b) {
                                            break;
                                        }
                                    }
                                    if (!b) {
                                        boolean b17;
                                        try {
                                            b17 = b;
                                        }
                                        catch (Rra rra30) {
                                            rra30.pTi();
                                            throw rra30;
                                        }
                                        try {
                                            if (b17) {
                                                break;
                                            }
                                        }
                                        catch (Rra rra31) {
                                            rra31.pTi();
                                            throw rra31;
                                        }
                                        try {
                                            continue Label_0258;
                                        }
                                        catch (Rra rra32) {
                                            rra32.pTi();
                                            throw rra32;
                                        }
                                        continue Label_0341;
                                    }
                                    break;
                                }
                                break;
                            }
                        }
                        boolean b18;
                        try {
                            b18 = b;
                        }
                        catch (Rra rra33) {
                            rra33.pTi();
                            throw rra33;
                        }
                        try {
                            if (b18) {
                                break;
                            }
                        }
                        catch (Rra rra34) {
                            rra34.pTi();
                            throw rra34;
                        }
                        final boolean b19 = b;
                        try {
                            if (b19) {
                                break;
                            }
                        }
                        catch (Rra rra35) {
                            rra35.pTi();
                            throw rra35;
                        }
                        ++n3;
                        boolean b20;
                        try {
                            b20 = b;
                        }
                        catch (Rra rra36) {
                            rra36.pTi();
                            throw rra36;
                        }
                        if (b20) {
                            break;
                        }
                        boolean b21;
                        try {
                            b21 = b4;
                        }
                        catch (Rra rra37) {
                            rra37.pTi();
                            throw rra37;
                        }
                        if (!b21) {
                            continue;
                        }
                        if (!b) {
                            break Block_53;
                        }
                        break;
                    }
                    if (!b) {
                        return;
                    }
                    break;
                }
                return;
            }
            throw null;
        }
    }
```
