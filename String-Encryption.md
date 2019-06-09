Strings are one of the largest giveaways possible about what code might do. For example, license checks might contain the hostname as a plaintext string needed to verify a client's license key. A reverse-engineer can quickly deduce where the license checks are located based on the hostname string.

Radon attempts to solve this by encrypting strings and decrypting them on runtime potentially confusing a reverse-engineer.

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
         UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
      } catch (Exception var7) {
      }

      Counter var0 = new Counter();
      var0.setTitle(ParameterNode.efp("慂╔慠ﬕ慲└愡שׂ慤╌慩\ufb09慥└愡\ufb07慯╜愡ﬠ慨╝慭ﬂ愡╻慮ﬓ慯╌慤ﬔ", -1849013804));
      var0.setResizable(false);
      var0.setSize(440, 100);
      var0.setLocationRelativeTo((Component)null);
      var0.setDefaultCloseOperation(3);
      var0.getContentPane().setLayout(new FlowLayout());
      JLabel var1 = new JLabel(ParameterNode.efp("줣贬줜卲줓贽쥐卑줙败줕匭", -1692671579));
      var0.field = new JTextField();
      var0.field.setEditable(false);
      var0.field.setColumns(18);
      JButton var2 = new JButton(ParameterNode.efp("ﵐ륟ﵯ朁ﵠ륎", -1483811370));
      var2.setToolTipText(ParameterNode.efp("⾾殱⾁뗯⾎殠⿍뗠⾌殦⿍뗬⾄殸⾈", -1441003720));
      var2.addActionListener(Counter::lambda$null$1);
      JButton var3 = new JButton(ParameterNode.efp("ﮫ뾵ﮙ懭ﮌ", 1998115629));
      var3.addActionListener(Counter::lambda$null$3);
      JPanel var4 = new JPanel(new FlowLayout());
      var4.add(var1);
      var4.add(var0.field);
      var4.add(var2);
      JPanel var5 = new JPanel(new FlowLayout());
      var5.add(var3);
      JPanel var6 = new JPanel(new BorderLayout());
      var6.add(var4, ParameterNode.efp("ﾰ뮨ﾌ旭ﾖ", -1145514197));
      var6.add(var5, ParameterNode.efp("⥠浥⥆댠⥛", 951255526));
      var0.getContentPane().add(var6);
      var0.setVisible(true);
   }
```
