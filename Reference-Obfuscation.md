Method invocations and field accesses will quickly give away what the code does to an attacker. For example, a reverse-engineer might search for all classes which invoke `java.net` classes to locate anti-piracy code.

To combat this, Radon converts said references to scrambled dynamic calls which are resolved on runtime using Java's [invokedynamic](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/multiple-language-support.html#invokedynamic) instruction.

Before:
```java
   private static void lambda$createGUI$4() {
      try {
         UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
      } catch (Exception var7) {
      }

      Counter var0 = new Counter();
      var0.setTitle("Class, Method, and Field Counter");
      var0.setResizable(false);
      var0.setSize(440, 100);
      var0.setLocationRelativeTo((Component)null);
      var0.setDefaultCloseOperation(3);
      var0.getContentPane().setLayout(new FlowLayout());
      JLabel var1 = new JLabel("Select File:");
      var0.field = new JTextField();
      var0.field.setEditable(false);
      var0.field.setColumns(18);
      JButton var2 = new JButton("Select");
      var2.setToolTipText("Select jar file");
      var2.addActionListener(Counter::lambda$null$1);
      JButton var3 = new JButton("Start");
      var3.addActionListener(Counter::lambda$null$3);
      JPanel var4 = new JPanel(new FlowLayout());
      var4.add(var1);
      var4.add(var0.field);
      var4.add(var2);
      JPanel var5 = new JPanel(new FlowLayout());
      var5.add(var3);
      JPanel var6 = new JPanel(new BorderLayout());
      var6.add(var4, "North");
      var6.add(var5, "South");
      var0.getContentPane().add(var6);
      var0.setVisible(true);
   }
```

After:
```java
   private static void lambda$createGUI$4() {
      try {
         㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗤䦉팼㗐䦮판㗖䦥팃㖱䧀팖㗔䦴팢㗈䦳팅㗔䦭팽㗞䦯팚㗰䦮팕㗷䦥팔㗝䦃팝㗐䦳팂㗿䦡팜㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯팝㗐䦮팖㖞䦓팅㗃䦩팟㗖䧻퍱㖱䦡<invokedynamic>().㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗤䦉팼㗐䦮판㗖䦥팃㖱䧀팂㗔䦴팽㗞䦯팚㗰䦮팕㗷䦥팔㗝䧀퍱㖙䦌팛㗐䦶판㖞䦬판㗟䦧퍞㗢䦴팃㗘䦮팖㖊䧩팧㖱䧀판<invokedynamic>(㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗤䦉팼㗐䦮판㗖䦥팃㖱䧀팖㗔䦴팢㗈䦳팅㗔䦭팽㗞䦯팚㗰䦮팕㗷䦥팔㗝䦃팝㗐䦳팂㗿䦡팜㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯팝㗐䦮팖㖞䦓팅㗃䦩팟㗖䧻퍱㖱䦡<invokedynamic>());
      } catch (Exception var7) {
      }

      Counter var0 = new Counter();
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팥㗘䦴팝㗔䧀퍱㖙䦌팛㗐䦶판㖞䦬판㗟䦧퍞㗢䦴팃㗘䦮팖㖊䧩팧㖱䧀팓<invokedynamic>(var0, CurrentFrame.zbj("꾴磈꾖蝴꾄碈꿗蝊꾒磐꾟蝨꾓碈꿗蝦꾙磀꿗蝁꾞磁꾛蝣꿗磧꾘蝲꾙磐꾒蝵", -1532443749));
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팣㗔䦳팘㗋䦡팓㗝䦥퍱㖱䧨팫㖘䦖퍱㖱䦢<invokedynamic>(var0, false);
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팢㗘䦺팔㖱䧀퍙㗸䦉퍘㗧䧀퍱㗓<invokedynamic>(var0, 440, 100);
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팽㗞䦣판㗅䦩팞㗟䦒팔㗝䦡팅㗘䦶팔㗥䦯퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팧㖱䧀팓<invokedynamic>(var0, (Object)null);
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팵㗔䦦판㗄䦬팅㗲䦬팞㗂䦥팾㗁䦥팃㗐䦴팘㗞䦮퍱㖱䧨팸㖘䦖퍱㖱䦢<invokedynamic>(var0, 3);
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팖㗔䦴팲㗞䦮팅㗔䦮팅㗡䦡팟㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팟㗅䦡팘㗟䦥팃㖊䧀퍱㗓<invokedynamic>(var0).㗛䦡팇㗐䧮판㗆䦴퍟㗲䦯팟㗅䦡팘㗟䦥팃㖱䧀팂㗔䦴팽㗐䦹팞㗄䦴퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗽䦡팈㗞䦵팅㗼䦡팟㗐䦧팔㗃䧻퍘㗧䧀퍱㗓<invokedynamic>(var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팖㗔䦴팲㗞䦮팅㗔䦮팅㗡䦡팟㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팟㗅䦡팘㗟䦥팃㖊䧀퍱㗓<invokedynamic>(var0), new FlowLayout());
      JLabel var1 = new JLabel(CurrentFrame.zbj("\uab8d糨\uabb2荋\uabbd糹\uabfe荨\uabb7糡\uabbb茔", 1489029042));
      var0.field = new JTextField();
      var0.field.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦔팔㗉䦴팷㗘䦥팝㗕䧀퍱㗂䦥팅㗴䦤팘㗅䦡팓㗝䦥퍱㖱䧨팫㖘䦖퍱㖱䦢<invokedynamic>(var0.field, false);
      var0.field.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦔팔㗉䦴팷㗘䦥팝㗕䧀퍱㗂䦥팅㗲䦯팝㗄䦭팟㗂䧀퍱㖙䦉퍘㗧䧀퍱㗓<invokedynamic>(var0.field, 18);
      JButton var2 = new JButton(CurrentFrame.zbj("洡멄洞䗧洑멕", -410255074));
      var2.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦂팄㗅䦴팞㗟䧀퍱㗂䦥팅㗥䦯팞㗝䦔팘㗁䦔팔㗉䦴퍱㖱䧨팽㗛䦡팇㗐䧯팝㗐䦮팖㖞䦓팅㗃䦩팟㗖䧻퍘㗧䧀퍱㗓<invokedynamic>(var2, CurrentFrame.zbj("ꃀ瞥ꃿ蠆ꃰ瞴ꂳ蠉ꃲ瞲ꂳ蠅ꃺ瞬ꃶ", 2131152127));
      var2.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦂팄㗅䦴팞㗟䧀퍱㗐䦤팕㗰䦣팅㗘䦯팟㗽䦩팂㗅䦥팟㗔䦲퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗔䦶팔㗟䦴퍞㗰䦣팅㗘䦯팟㗽䦩팂㗅䦥팟㗔䦲퍊㖘䦖퍱㖱䦢<invokedynamic>(var2, Counter::lambda$null$1);
      JButton var3 = new JButton(CurrentFrame.zbj("얋ዿ얹\ued5a얬", -1004230220));
      var3.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦂팄㗅䦴팞㗟䧀퍱㗐䦤팕㗰䦣팅㗘䦯팟㗽䦩팂㗅䦥팟㗔䦲퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗔䦶팔㗟䦴퍞㗰䦣팅㗘䦯팟㗽䦩팂㗅䦥팟㗔䦲퍊㖘䦖퍱㖱䦢<invokedynamic>(var3, Counter::lambda$null$3);
      JPanel var4 = new JPanel(new FlowLayout());
      var4.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧀퍱㗓<invokedynamic>(var4, var1);
      var4.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧀퍱㗓<invokedynamic>(var4, var0.field);
      var4.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧀퍱㗓<invokedynamic>(var4, var2);
      JPanel var5 = new JPanel(new FlowLayout());
      var5.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧀퍱㗓<invokedynamic>(var5, var3);
      JPanel var6 = new JPanel(new BorderLayout());
      var6.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䦌팛㗐䦶판㖞䦬판㗟䦧퍞㗾䦢팛㗔䦣팅㖊䧩팧㖱䧀팓<invokedynamic>(var6, var4, CurrentFrame.zbj("⎋\uf4f9⎷ୁ⎭", 1976258473));
      var6.㗛䦡팇㗐䦸퍟㗂䦷팘㗟䦧퍟㗻䦐판㗟䦥팝㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䦌팛㗐䦶판㖞䦬판㗟䦧퍞㗾䦢팛㗔䦣팅㖊䧩팧㖱䧀팓<invokedynamic>(var6, var5, CurrentFrame.zbj("\uf6d1↾\uf6f7\ude06\uf6ea", 1144167150));
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팖㗔䦴팲㗞䦮팅㗔䦮팅㗡䦡팟㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팟㗅䦡팘㗟䦥팃㖊䧀퍱㗓<invokedynamic>(var0).㗛䦡팇㗐䧮판㗆䦴퍟㗲䦯팟㗅䦡팘㗟䦥팃㖱䧀판㗕䦤퍱㖱䧨팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팜㗁䦯팟㗔䦮팅㖊䧀퍱㗓<invokedynamic>(var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팖㗔䦴팲㗞䦮팅㗔䦮팅㗡䦡팟㗔䧀퍱㖙䧩팽㗛䦡팇㗐䧯판㗆䦴퍞㗲䦯팟㗅䦡팘㗟䦥팃㖊䧀퍱㗓<invokedynamic>(var0), var6);
      var0.㗜䦥퍟㗘䦴팋㗂䦯팜㗔䦢팞㗕䦹퍟㗒䦯팄㗟䦴팔㗃䧮팲㗞䦵팟㗅䦥팃㖱䧀팂㗔䦴팧㗘䦳팘㗓䦬팔㖱䧀퍙㗫䧩팧㖱䧀팓<invokedynamic>(var0, true);
   }
```
