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

Play alone, with a companion who follows your orders, or with someone else on the same keyboard.

| | Alone | Two players: Mara | Two players: Jonah |
|---|---|---|---|
| Walk, climb up and down | WASD or arrows | WASD | arrows |
| Jump | Space | Space | Shift |
| Take cover from shots | W, standing still | W, standing still | up arrow, standing still |
| Use or hold | E or Enter | E | Enter |
| Tool | F | F | Ctrl |

Alone: **T** switches character; **1** follow, **2** wait, **3** help. **Esc** pauses. **F4**, in the menu, changes the language.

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
