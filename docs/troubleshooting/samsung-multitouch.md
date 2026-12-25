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

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 1rem; align-items: start;">
  <figure style="margin: 0;">
    <img src="../images/troubleshooting/game-plugins-game-booster-plus-enabled.jpg" alt="Game Plugins with Game Booster Plus enabled" style="width: 100%; height: auto;" />
    <figcaption>Game Plugins — Game Booster Plus enabled</figcaption>
  </figure>
  <figure style="margin: 0;">
    <img src="../images/troubleshooting/game-booster-plus-my-boy-custom-mode.jpg" alt="My Boy! listed in Game Booster Plus" style="width: 100%; height: auto;" />
    <figcaption>Game Booster Plus — My Boy! in Custom mode</figcaption>
  </figure>
  <figure style="margin: 0;">
    <img src="../images/troubleshooting/game-booster-plus-graphics-quality.jpg" alt="Graphics quality setting in Game Booster Plus" style="width: 100%; height: auto;" />
    <figcaption>Game Booster Plus — Graphics quality setting</figcaption>
  </figure>
</div>
