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

