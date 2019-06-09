Thanks to [vovanre](https://github.com/vovanre), Radon has the ability to outline method invocations and field accesses in a special way which vovanre termed as ejection. This is achieved by retrieving the parameters to a method invocation and proxying the invocation.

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
    lambda$createGUI$4$1429183062(var0, (String)null, -1367437940);
    lambda$createGUI$4$339047390(var0, true, -1949312804);
    lambda$createGUI$4$2062885372(var0, -431508700, 200064582, 514636227);
    lambda$createGUI$4$880500846(var0, (Component)null, -146977238);
    lambda$createGUI$4$1799588402(var0, 321836737, -1466764866);
    var0.getContentPane().setLayout(new FlowLayout());
    JLabel var1 = new JLabel("Select File:");
    var0.field = new JTextField();
    lambda$createGUI$4$1982833366(var0.field, false, -807820287);
    lambda$createGUI$4$689234187(var0.field, -1413120011, 2043446351);
    JButton var2 = new JButton("Select");
    lambda$createGUI$4$2123048061(var2, (String)null, -155133578);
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
    lambda$createGUI$4$1021591562(var6, var4, (Object)null, 1546965340);
    lambda$createGUI$4$1021591562(var6, var5, (Object)null, 246269018);
    var0.getContentPane().add(var6);
    lambda$createGUI$4$1224622197(var0, true, 233019636);
}
```
