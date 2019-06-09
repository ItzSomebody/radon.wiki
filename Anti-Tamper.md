**This is bound to break and will be rewritten sometime in the future.**

Application modification can sometimes be crucial to the process of reverse-engineering a program. This could involve patching license checks so they no longer run, printing strings, or even dumping data.

Radon prevents static modifications by applying a special string encryption technique which is sensitive to modification. Upon modification, the program will decrypt strings incorrectly resulting in incorrect program logic.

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
      var0.setTitle(JumpInsnNode.yvA("ጠ\uef0b\ue322\uedebጐ\uef4b\ue363\uedd5ጆ\uef13\ue32b\uedf7ጇ\uef4b\ue363\uedf9ግ\uef03\ue363\ueddeጊ\uef02\ue32f\uedfcፃ\uef24\ue32c\uededግ\uef13\ue326\uedea"));
      var0.setResizable(false);
      var0.setSize(440, 100);
      var0.setLocationRelativeTo((Component)null);
      var0.setDefaultCloseOperation(3);
      var0.getContentPane().setLayout(new FlowLayout());
      JLabel var1 = new JLabel(JumpInsnNode.yvA("ጰ\uef02\ue32f\uedfdጀ\uef13\ue363\ueddeጊ\uef0b\ue326\ueda2"));
      var0.field = new JTextField();
      var0.field.setEditable(false);
      var0.field.setColumns(18);
      JButton var2 = new JButton(JumpInsnNode.yvA("ጰ\uef02\ue32f\uedfdጀ\uef13"));
      var2.setToolTipText(JumpInsnNode.yvA("ጰ\uef02\ue32f\uedfdጀ\uef13\ue363\uedf2ጂ\uef15\ue363\uedfeጊ\uef0b\ue326"));
      var2.addActionListener(Counter::lambda$null$1);
      JButton var3 = new JButton(JumpInsnNode.yvA("ጰ\uef13\ue322\uedea\u1317"));
      var3.addActionListener(Counter::lambda$null$3);
      JPanel var4 = new JPanel(new FlowLayout());
      var4.add(var1);
      var4.add(var0.field);
      var4.add(var2);
      JPanel var5 = new JPanel(new FlowLayout());
      var5.add(var3);
      JPanel var6 = new JPanel(new BorderLayout());
      var6.add(var4, JumpInsnNode.yvA("ጭ\uef08\ue331\uedecጋ"));
      var6.add(var5, JumpInsnNode.yvA("ጰ\uef08\ue336\uedecጋ"));
      var0.getContentPane().add(var6);
      var0.setVisible(true);
   }
```
