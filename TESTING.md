# ECHO tester's guide

[Versão em português](TESTAR.md)

Thank you for testing! You don't need to know anything about programming: play it like any other game and tell us what happened.

## 1. Download and open

1. [Download the latest version for Windows](https://github.com/samirgsp/echo-game-downloads/releases/latest/download/ECHO-windows.zip) (zip, 44 MB).
2. Right-click the file and choose **Extract All**.
3. Open `ECHO.exe`. Nothing is installed.
4. If you see "Windows protected your PC", choose **More info**, then **Run anyway**. The warning appears because the file is not digitally signed.

You need 64-bit Windows 10 or 11 and a graphics card with Vulkan.

**Played an earlier version?** Download it again and choose **Continue** in the menu. Your progress is kept.

## 2. Play

Play alone, with a companion who follows your orders, or with someone else on the same computer. Use the keyboard or a controller: the game shows the buttons of the device you are using.

### On the keyboard

| | Alone | Two players: Mara | Two players: Jonah |
|---|---|---|---|
| Walk, climb up and down | WASD or arrows | WASD | arrows |
| Jump | Space | Space | Shift |
| Take cover from shots | W, standing still | W, standing still | up arrow, standing still |
| Use or hold | E or Enter | E | Enter |
| Tool | F | F | Ctrl |

Alone: **T** switches character; **1** follow, **2** wait, **3** help. **Esc** pauses. **F4**, in the menu, changes the language.

### On a controller (new in version 0.1.2)

It works with Xbox and PlayStation controllers (DualSense and DualShock 4), by cable or Bluetooth.

| | Xbox | PlayStation |
|---|---|---|
| Walk, climb up and down | left stick or D-pad | left stick or D-pad |
| Jump | A | ✕ |
| Use or hold | X | □ |
| Tool | RB | R1 |
| Pause | Start | Options |
| Alone: switch character | LB | L1 |
| Alone: follow or wait | B | ○ |
| Alone: help | Y | △ |
| In the menus: confirm, go back, change the language | A, B, Y | ✕, ○, △ |

**With two players**, before the game begins it asks who is who: each person presses a button on their controller, or **E** (Mara) and **Enter** (Jonah) on the keyboard. Once both are in, one of you presses again to begin. Two controllers, one controller and the keyboard, or the keyboard alone all work.

**Controllers have not been tested with real hardware yet**, only by simulation. If you have one, your report is especially valuable. Tell us the model, whether it was on a cable or Bluetooth, and watch for:

- whether the buttons shown on screen are the ones on your controller (with Steam open, a PlayStation controller may show up as an Xbox one);
- whether the game pauses and tells you when the controller disconnects, and goes on when you reconnect it;
- with two players, whether each controller moves only its own character.

What helps us most:

- where you got stuck, and for how long;
- what you did not understand;
- what broke, looked wrong or felt slow;
- what you enjoyed, so that we keep it.

## 3. Tell us what you found

Each problem or idea becomes an "issue": a public, numbered entry that you can follow until it is solved.

1. Sign in to GitHub, or [create a free account](https://github.com/signup).
2. Check the [list](https://github.com/samirgsp/echo-game-downloads/issues) to see whether someone has already reported it. If so, add a comment: "it happened to me too" already helps.
3. If not, [open a new issue](https://github.com/samirgsp/echo-game-downloads/issues/new/choose), choose **I found a problem** or **I have an idea**, and fill it in.
4. Open one issue per subject.

A good report says which chapter it was, what you did just before, and what you expected to happen. To add a screenshot, press **Windows + Shift + S** and paste it into the issue with **Ctrl + V**.

**Did the game close by itself?** Press **Windows + R**, paste `%APPDATA%\Godot\app_userdata\ECHO\logs`, and drag the `godot.log` file into the issue.

## Two requests

- **Please don't give away the ending.** Issues are public, and other people have yet to play.
- **Don't include personal details**, such as a phone number, address or email.
