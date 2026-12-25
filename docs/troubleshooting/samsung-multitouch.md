# Multi-touch issues on some Samsung devices

In rare cases, some Samsung devices may experience multi-touch issues when using My Boy!. For example, you may not be able to press the D-pad and the A button at the same time.

## Why does this happen?

This is a compatibility issue involving Samsung Game Booster and Jetpack Compose, Google's modern UI framework used by My Boy!. Older versions of My Boy! did not exhibit this problem because they used the legacy UI framework.

We, along with other developers, have reported this issue to Samsung. Unfortunately, Samsung does not recognize it as a bug. As a result, Samsung has removed My Boy! from its game optimization list, which did fix the issue. The majority of users should not have this problem any more. However, this change may not have been applied to your device yet (e.g., due to lack of network access or delayed settings synchronization).

## How to fix it

You can resolve this issue by adjusting the Graphics quality setting in Samsung's Game Booster Plus:

1. Install **Game Plugins** from the Samsung Galaxy Store.
2. Open Game Plugins and turn on the switch next to **Game Booster Plus**.
3. Tap **Game Booster Plus** to open its settings.
4. Find **My Boy!** in the app list and tap it.
5. At the bottom of the screen, find the **Custom** bottom sheet and swipe up to expand it.
6. Locate the **Graphics quality** setting. Normally, this setting should be grayed out because Samsung opted our app out of this feature due to the multi-touch issue.
7. If the setting is not grayed out, change it to **100%**. If it is already at 100%, change it to another value and tap **Apply**. Then change it back to **100%** and tap **Apply** again.
8. Force-stop My Boy! and restart the app.
9. If the problem is not fixed, try restarting your device.

The multi-touch issue should now be resolved.

*Note: The availability and appearance of these settings may vary depending on your Samsung device and software version.*

## Screenshots

| Game Plugins — Game Booster Plus enabled | Game Booster Plus — My Boy! in Custom mode | Graphics quality setting |
|:---:|:---:|:---:|
| ![Game Plugins with Game Booster Plus enabled](../images/troubleshooting/game-plugins-game-booster-plus-enabled.jpg) | ![My Boy! listed in Game Booster Plus](../images/troubleshooting/game-booster-plus-my-boy-custom-mode.jpg) | ![Graphics quality setting in Game Booster Plus](../images/troubleshooting/game-booster-plus-graphics-quality.jpg) |

*Note: In our screenshot, the Graphics quality setting is grayed out. If it isn't grayed out on your device, follow the steps above to change it to 100% and resolve the multi-touch issue.*
