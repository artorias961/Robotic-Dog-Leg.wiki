This is the first test for every new team member: build the blink firmware with the project scripts, flash it to a Teensy 4.1, and check that it works. **Pass this page before you work on anything else.**
 
The steps are the same on Linux and Windows. Only the way you call a script changes: `scripts\NAME.bat` in Command Prompt, `bash scripts/NAME.sh` on Linux.
 
> [!IMPORTANT]
> Finish [00 ‐ Installation and Setup](00-‐-Installation-and-Setup) first, including its Blinky test. This page uses the same Zephyr workspace (`C:\zephyr` or `~/zephyr`).
 
## 1. What the test firmware does
 
- Turns the Teensy's orange LED on for half a second, then off for half a second, forever.
- Prints one line on the USB serial port each time the LED changes.
- Is built as **C++20**. A `static_assert` stops the build if C++20 is not turned on.
| File             | Purpose                                                                                     |
|------------------|---------------------------------------------------------------------------------------------|
| `src/main.cpp`   | The blink test, about 35 lines                                                              |
| `prj.conf`       | Zephyr settings: C++20, the full C++ standard library, the hardware floating-point unit, the LED, and the USB console |
| `app.overlay`    | Sends the console to the Teensy's USB port instead of the board's default console UART      |
| `CMakeLists.txt` | Connects the firmware to Zephyr's build system                                              |
| `scripts/`       | Setup, build, flash, and serial monitor scripts                                             |
 
## 2. Open the firmware folder
 
> [!CAUTION]
> **No spaces in the project path.** Zephyr v4.4.0 cannot build this firmware from a path that contains a space: the devicetree step stops at the space. A checkout under `...\OneDrive\Desktop\Robotic Dog\` fails; `C:\dev\Robotic-Dog\` or `~/dev/Robotic-Dog/` works. Keep the checkout out of OneDrive/Dropbox as well, because the build folder holds thousands of files. The scripts check the path and stop with an error before building.
 
Open a terminal in the firmware folder of your cloned project:
 
```
cd Robotic-Dog/submodule/legs
```
 
If the folder is empty, fetch the submodule from the project root with `git submodule update --init --recursive`.
 
Run every command on this page from `submodule/legs`.
 
## 3. Run the setup script (once)
 
The scripts are numbered in the order you use them:
 
| Script                 | When to run it                                    |
|------------------------|---------------------------------------------------|
| `00_env`               | Never directly. The other scripts use this helper |
| `01_setup`             | Once per computer                                 |
| `02_build`             | After every code change; rebuilds only what changed |
| `03_clean_build`       | After editing `prj.conf` or `app.overlay`; rebuilds everything |
| `04_flash`             | To program the board and open the serial monitor  |
| `05_serial_monitor.py` | To watch the output without flashing              |
 
Run the setup script:
 
| Windows (Command Prompt) | Linux                     |
|--------------------------|---------------------------|
| `scripts\01_setup.bat`   | `bash scripts/01_setup.sh` |
 
When it asks for the **Zephyr workspace folder**, press **Enter** to accept the default (`C:\zephyr` or `~/zephyr`), or type the path you used in 00.
 
The setup script:
 
1. Checks that the project path has no spaces.
2. Saves the workspace path for the other scripts in `scripts/.workspace` (not committed) and sets `ZEPHYR_BASE` for new terminals.
3. Checks `west`, Python 3.12+, the Zephyr SDK, and `pyserial` (and installs `pyserial` if it is missing).
4. Looks for `teensy_loader_cli`, the command-line tool that flashes the Teensy.
   - **Windows:** if it is missing, answer **Y** and the script compiles PJRC's source with the compiler in the main project's `tools/mingw64/`, saving it to `scripts/bin/`.
   - **Linux:** on Ubuntu/Debian the 00 installer already installed `teensy-loader-cli`; on Fedora, Arch, or Tumbleweed install it from your package manager. The script also offers to add you to the `dialout` group so the serial monitor can open `/dev/ttyACM*`. Log out and back in afterwards. It also checks PJRC's USB rules, which the 00 installer installs.
It is safe to run the setup script again at any time.
 
## 4. Build the firmware
 
| Windows (Command Prompt) | Linux                     |
|--------------------------|---------------------------|
| `scripts\02_build.bat`   | `bash scripts/02_build.sh` |
 
A successful build ends with:
 
```
Build OK: .../submodule/legs/build/zephyr/zephyr.hex
```
 
The first build compiles Zephyr itself and takes a few minutes. Later builds only recompile what changed. If the build fails, scroll up to the **first** line containing `error`; later errors are usually caused by that one.
 
> [!TIP]
> After editing `prj.conf` or `app.overlay`, run a clean full build: `scripts\03_clean_build.bat` or `bash scripts/03_clean_build.sh`. It deletes the old build output and rebuilds everything.
 
## 5. Flash the Teensy and watch the output
 
> [!CAUTION]
> **Flashing replaces the firmware currently on the board.** Close PJRC's Teensy Loader application first; it and the script cannot use the board at the same time.
 
| Windows (Command Prompt) | Linux                     |
|--------------------------|---------------------------|
| `scripts\04_flash.bat`   | `bash scripts/04_flash.sh` |
 
1. The script builds anything that changed.
2. When it prints **Press the button on the Teensy now**, press the Teensy's program button. The red LED blinks while the bootloader runs, then the script flashes and restarts the board.
3. The orange LED starts blinking: half a second on, half a second off.
4. The script lists the serial ports. The Teensy's port is marked `<-- Teensy (Zephyr firmware)`; press **Enter** to open it.
```
Serial ports:
  1) COM5           USB Serial Device (COM5)   <-- Teensy (Zephyr firmware)
  r) refresh the list
  0) skip - don't open a serial monitor
Choose a port number [1]:
```
 
On Linux the port appears as `/dev/ttyACM0`. The monitor then shows one line each time the LED changes:
 
```
LED on  (6000 ms)
LED off (6500 ms)
LED on  (7000 ms)
LED off (7500 ms)
```
 
The number is the time since the Teensy started, in milliseconds, so it goes up by about 500 on every line. Your numbers will be different.
 
Quit the monitor with **Ctrl+]**.
 
> [!NOTE]
> The Teensy is flashed through its bootloader button, not through a COM port. The COM port only shows the printed lines. Lines printed before the monitor opens are not shown; that is expected.
 
## 6. Open the serial monitor without flashing
 
Activate the workspace environment as in 00, then start the monitor:
 
| Windows (Command Prompt)                                                                | Linux                                                                        |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| `call C:\zephyr\.venv\Scripts\activate.bat`<br>`python scripts\05_serial_monitor.py` | `source "$HOME/zephyr/.venv/bin/activate"`<br>`python scripts/05_serial_monitor.py` |
 
Type a number to choose a port, `r` to refresh the list, or `0` to skip.
 
## 7. Make a change
 
This shows that your own edit gets built and flashed. In `src/main.cpp`, change
 
```cpp
constexpr int kBlinkMs = 500;
```
 
to `100`, then run `04_flash` again. The LED blinks five times faster, and the time in each line goes up by about 100 instead of 500.
 
## 8. Troubleshooting
 
| Problem                                                        | What to do                                                                                                                                             |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Zephyr cannot build from a folder path that contains spaces`  | Clone or move the project to a path without spaces, such as `C:\dev\Robotic-Dog`, then run `01_setup` again.                                           |
| `No Zephyr workspace found`                                    | Run `01_setup` and enter the workspace path from 00.                                                                                                   |
| CMake reports that Python is too old                           | Zephyr v4.4.0 requires **Python 3.12+**. Recreate the workspace environment with a suitable Python (see 00, section 3).                                |
| `teensy_loader_cli not found` (Linux) or `teensy_loader_cli was not found` (Windows) | Run `01_setup` again (Windows: answer **Y**). On Linux, run `sudo apt install teensy-loader-cli`. Or open `build/zephyr/zephyr.hex` in PJRC's Teensy Loader and press the button. |
| Flashing waits and never finishes                              | Press the program button. Use a USB **data** cable, not a charge-only cable. Close PJRC's Teensy Loader application.                                    |
| No port is marked as the Teensy                                | Wait a few seconds and type `r`. Check the cable. On Linux, confirm you are in the `dialout` group, then log out and back in.                           |
| The monitor opens but shows nothing                            | A line should appear every half second. If the orange LED is not blinking either, flash again.                                                         |
| The LED did not speed up after the change in section 7         | Check that you saved `src/main.cpp`, then run `04_flash` again and watch for `Build OK`.                                                               |
| Build errors after editing `prj.conf` or `app.overlay`         | Run `03_clean_build`.                                                                                                                                  |
 
## 9. Pass or stop
 
Check all three:
 
| Check          | Pass when                                                              |
|----------------|------------------------------------------------------------------------|
| LED            | The orange LED blinks: half a second on, half a second off             |
| Serial monitor | `LED on` and `LED off` lines appear, with the time going up by about 500 |
| Your change    | After section 7, the LED blinks faster and the time goes up by about 100 |
 
> [!CAUTION]
> **Did any check fail? Stop here.** Do not start on the leg firmware or the other pages; none of them will work on your computer until this test passes. Work through section 8, and if that does not fix it, send the team your full script output and describe what the LED does.
 
> [!TIP]
> **All three passed?** Your computer can build, flash, and talk to a Teensy 4.1 with Zephyr and C++20. Set `kBlinkMs` back to `500` (do not commit the test change), then continue with the project code and the rest of the [Robotic-Dog wiki](https://github.com/artorias961/Robotic-Dog/wiki).
 
