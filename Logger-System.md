### JLWin have his own logger system and is very simple to use:
There are 5 level of log:

-**debug**: use to debug an application.

-**info**: use to show information about the application.

-**warn**: use to show an unwanted state of the application and the process stil running.

-**error**: use to show an unwanted state of the application and the process can't running but the appication yes.

-**fatal**: use to show a crash of the application.

### You can use it like this:

```java

private Logger logger = new Logger(getClass()) //Use "getClass()" if you don't use as static.
private static Logger logger = new Logger(YourClass.class) //Use "YourClass.class" if you want to use as static.

```

### Here are some exemples:

```java
public class Main{

   private static int a;
   private static Logger logger = new Logger(Main.class)

   public static void main(String[] args){
      if(a != null){
         logger.info(a);
      }else{
         logger.error("int a is null!");
      }
   }
}
```

### You can transfer the logger message to JXTextArea, JXTextField and JXTextPane

```java
public class Main{

    private static JXWindow window;
    private static JXTextPane pane;
    private static Logger logger = new Logger(Main.class);

    public static void main(String[] args){
        window = new JXWindow("Test Window", 1280, 720);
        pane = new JXTextPane(1280, 700, false);
        window.addComponent(pane.getTextPane());
        logger.sendTextPane(pane); //You can use "sendTextArea()" for JXTextArea or "sendTextField()" for JXTextField! 
        logger.info("Hello, World!");
    }
}
```
