# JLWin can make an OpenGL Window easly

### How to create the Window

1. Create or get to the main void and create a long variable:

```java
public class Main{

    private static long window;

    public static void main(String[] args) {

    }
}
```

2. Create GLWindow with some variables:

-long: window

-String: title of the window

-int: width of the window

-int: height of the window

And do "glWindow.run()" to execute the window!

```java
public class Main{

    private static long window;
    private static GLWindow glWindow;

    public static void main(String[] args) {
        glWindow = new GLWindow(window, "Exemple OpenGL Window", 1280, 720);
        glWindow.run();
    }
}
```

### You can modify or get information!

![](https://i.imgur.com/1BDKeyt.png)

Go see the documentation for more details!