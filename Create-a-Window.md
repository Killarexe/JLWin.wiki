How to create a simple window:

1.First you need to make a main void:

```java
public class Main{
   public static void main(String[] args){

   }
}
```

2.Make The Window

  It's simple to create one you just need to create a JXWindow with some variables:

  String: Title of the Window

  int: Width of the Window

  int: Height of the Window

```java
public class Main{

   private static JXWindow window;

   public static void main(String[] args){
      window = new JXWindow("Exemple Window", 1280, 720);
   }
}
```

And That's it you create a window! Simple huh?