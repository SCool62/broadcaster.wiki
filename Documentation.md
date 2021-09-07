# Documentation
## Make a class receive broadcasts:
```java
import com.scool.broadcasting.BroadcastReceiver;

public class Receiver implements BroadcastReceiver {
  @Override
  public void onBroadcast(String msg) { // msg is the broadcast message
    // HANDLE BROADCAST
  }
}
```
Note: Make sure your language Maven language level is 6 or above. If it is not, just remove the `@Override`.

This, on its own, will not do anything. When your program starts you need to execute this method:
```java
Broadcaster.addReceiver(new Receiver());
```
## Send broadcast messages
```java
Broadcaster.sendMessage(message);
```