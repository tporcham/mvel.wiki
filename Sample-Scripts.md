This page contains an assortment of sample scripts, written in MVEL, to demonstrate the language:
### Sample 1 - Inline Array's and Foreach Loop
```java
colors = {'red', 'green', 'blue'};

foreach (c : colors) {
   System.out.println(c + "!");
}
```
Output:  
red!  
green!  
blue!  
### Sample 2 - Swing
```java
import javax.swing.JFrame;
import javax.swing.JLabel;

with (frame = new JFrame()) {
    title = "My Swing Frame",
    resizable = true
}

frame.contentPane.add(new JLabel("My Label"));
frame.pack();
frame.visible = true;
```