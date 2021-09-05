# Audio

## WARNING! Only .wav file can be suported!

JLWin can load audio (.wav files) with Audio and AudioList!

AudioList can be used if you want multiple Audio Files in 1 Instance.

### How to load and play audio:

1. Create the main void:
```java
public static void main(String[] args){

}
```

2. Create an Audio Instance:
```java
public static Audio audio = new Audio("res\\music\\Test.wav"); //Only .wav files!
```

3. Play!:
```java
import net.killarexe.jlwin.audio.Audio;

public static Audio audio = new Audio("res\\music\\Test.wav");

public static void main(String[] args){
   audio.play();
}
```

### Manipluate audio.

Audio and AudioList hava multiple uses:

audio.play() : Play the audio
audio.stop() : Stop the audio
audio.loop() : Play the audio with a loop


