## JLWin have a simple way to add Discord Rich Presence!

### Create the rich presence:

1.Create or get the main void:
```java
public class Main{

    public static void main(String[] args) {
        
    }
}
```

2. Create the Discord Controller:

```java
private static DiscordController controller;
```

3.Then init it
```java
public class Main{

    private static DiscordController controller;

    public static void main(String[] args) {
        controller = new DiscordController("Details", "State", "largeImage", "smallImage", "appId", "steamId");
        //The "steamId" you can leave it to "null" and if the "appId" is "null" it will redirect to an exemple bot
    }
}
```

If you don't know how to make a application on discord go here.

### Change and Get the Rich Presence:

You can change or get the rich presence using this function:

![](https://i.imgur.com/ZjwHnsn.png)

Go see the documentation for more details!