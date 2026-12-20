## Race stability and revised cars

Close the game and open **Meridian Run** from the Windows Start menu. Look for **BUILD 004** in the upper right. The game automatically checks for updates on startup. Drivers in the same room need the same build.

For a new installation use [MeridianRun-Setup.exe](https://github.com/DranakCorps-bot/meridian-run-releases/releases/download/v1.0.4/MeridianRun-Setup.exe) on Windows 10 or 11 x64. The game verifies signed update metadata. Windows may show an unsigned publisher warning for setup.

- Fixed a crash where drawing the tachometer near the red zone could produce a Windows “Out of memory” error. All 2,501 targeted gauge tests passed. A scripted Jesko race completed two full laps at Breakwater in daylight rain.
- Reduced temporary memory use when loading large tracks. If another error reaches the main loop, diagnostic details are saved locally in `%LOCALAPPDATA%\MeridianRun\Profile\last-error.log`.
- Revised all 18 modern cars using real vehicle photos as references. Updated the bodywork, glass, lamps, wheels, brakes, cooling openings and rear details. The models remain original in-game approximations.
- Press **F** or controller **X** in the garage for a full-screen view. Drag to rotate and tilt, and scroll to zoom. On a controller use the right stick and triggers. Press Esc or B to return.

[View the 18-car gallery](https://github.com/DranakCorps-bot/meridian-run-releases/tree/v1.0.4#inspect-the-cars) · [Compare the old and new garage](https://github.com/DranakCorps-bot/meridian-run-releases/tree/v1.0.4#compare-the-cars)

![Koenigsegg Jesko in Build 4 inspection mode](https://raw.githubusercontent.com/DranakCorps-bot/meridian-run-releases/v1.0.4/shots/studio-jesko.jpg)

![Rainy Breakwater race in Build 4](https://raw.githubusercontent.com/DranakCorps-bot/meridian-run-releases/v1.0.4/shots/jesko-wet.jpg)

**Installer SHA-256**

`6e239fc03242ed694b339e9f3059db115ec40cda563d898b957210fb3a5dfe73`
