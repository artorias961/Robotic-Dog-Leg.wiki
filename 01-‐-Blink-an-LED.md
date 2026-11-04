Build the project's own Zephyr firmware for the Teensy 4.1, flash it with the project scripts, and read its log output over USB. Where [00 ‐ Installation and Setup](00-‐-Installation-and-Setup) tested Zephyr's Blinky sample, this page tests the leg firmware in `submodule/legs`.
 
The steps are the same on Linux and Windows. Only the way you call a script changes: `scripts\NAME.bat` in Command Prompt, `bash scripts/NAME.sh` on Linux.
 
> [!IMPORTANT]
> Finish [00 ‐ Installation and Setup](00-‐-Installation-and-Setup) first, including its Blinky test. This page uses the same Zephyr workspace (`C:\zephyr` or `~/zephyr`).
 
## 1. What the test firmware does
 
- Blinks the Teensy's onboard orange LED (the board's `led0`): on for half a second, off for half a second.
- Every 2 seconds, logs the uptime and the angle of each of the four legs to a USB serial port.
- Is compiled as **C++20**. It uses C++20 designated initializers and `std::span`, and a `static_assert` stops the build if C++20 is not enabled.

| File             | Purpose                                                                                     |
|------------------|---------------------------------------------------------------------------------------------|
| `CMakeLists.txt` | Connects the application to Zephyr's build system                                           |
| `prj.conf`       | Zephyr settings: C++20, the full C++ standard library, the hardware floating-point unit, the LED, logging, and the USB console |
| `app.overlay`    | Devicetree change that sends the console to the Teensy's USB port instead of the board's default console UART |
| `src/main.cpp`   | The firmware: blink the LED and log the legs                                                |
| `scripts/`       | Setup, build, flash, and serial monitor scripts                                             |
 
The C++ settings in `prj.conf` are:
 
```
CONFIG_CPP=y
CONFIG_STD_CPP20=y
CONFIG_REQUIRES_FULL_LIBCPP=y
```
 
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
 
The first build compiles Zephyr itself and takes a few minutes. Later builds only recompile what changed. The build prints one expected warning, `USBD_CDC_ACM_LOG_LEVEL forced to LOG_LEVEL_NONE`: the USB serial port is the console, so Zephyr turns off that driver's own log messages to avoid an endless loop. If the build fails, scroll up to the **first** line containing `error`; later errors are usually caused by that one.
 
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
3. The orange LED starts blinking once a second. **This is the pass condition for the LED test.**
4. The script lists the serial ports. The Teensy's port is marked `<-- Teensy (Zephyr firmware)`; press **Enter** to open it.
```
Serial ports:
  1) COM5           USB Serial Device (COM5)   <-- Teensy (Zephyr firmware)
  r) refresh the list
  0) skip - don't open a serial monitor
Choose a port number [1]:
```
 
On Linux the port appears as `/dev/ttyACM0`. Every 2 seconds the firmware logs output similar to:
 
```
[00:00:06.000,000] <inf> legs: uptime 6000 ms, legs:
[00:00:06.000,000] <inf> legs:   front-left: 0 deg
[00:00:06.000,000] <inf> legs:   front-right: 0 deg
[00:00:06.000,000] <inf> legs:   back-left: 0 deg
[00:00:06.000,000] <inf> legs:   back-right: 0 deg
```
 
Quit the monitor with **Ctrl+]**.
 
> [!NOTE]
> The Teensy is flashed through its bootloader button, not through a COM port. The COM port is only where the log output appears. Messages printed before the monitor connects, such as the startup line, can be missed; that is expected.
 
## 6. Open the serial monitor without flashing
 
Activate the workspace environment as in 00, then start the monitor:
 
| Windows (Command Prompt)                                                                | Linux                                                                        |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| `call C:\zephyr\.venv\Scripts\activate.bat`<br>`python scripts\05_serial_monitor.py` | `source "$HOME/zephyr/.venv/bin/activate"`<br>`python scripts/05_serial_monitor.py` |
 
Type a number to choose a port, `r` to refresh the list, or `0` to skip.
 
## 7. Try a change
 
In `src/main.cpp`, change `k_msleep(500);` to `k_msleep(100);`, then run `04_flash` again. The LED blinks five times faster, and the log lines arrive faster too, because the firmware logs on every fourth LED toggle.
 
## 8. Troubleshooting
 
| Problem                                                        | What to do                                                                                                                                             |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Zephyr cannot build from a folder path that contains spaces`  | Clone or move the project to a path without spaces, such as `C:\dev\Robotic-Dog`, then run `01_setup` again.                                           |
| `No Zephyr workspace found`                                    | Run `01_setup` and enter the workspace path from 00.                                                                                                   |
| CMake reports that Python is too old                           | Zephyr v4.4.0 requires **Python 3.12+**. Recreate the workspace environment with a suitable Python (see 00, section 3).                                |
| `teensy_loader_cli not found` (Linux) or `teensy_loader_cli was not found` (Windows) | Run `01_setup` again (Windows: answer **Y**). On Linux, run `sudo apt install teensy-loader-cli`. Or open `build/zephyr/zephyr.hex` in PJRC's Teensy Loader and press the button. |
| Flashing waits and never finishes                              | Press the program button. Use a USB **data** cable, not a charge-only cable. Close PJRC's Teensy Loader application.                                    |
| No port is marked as the Teensy                                | Wait a few seconds and type `r`. Check the cable. On Linux, confirm you are in the `dialout` group, then log out and back in.                           |
| The monitor opens but shows nothing                            | Wait 2 seconds; the firmware logs every 2 seconds. If the orange LED is not blinking, flash again.                                                     |
| Build errors after editing `prj.conf` or `app.overlay`         | Run `03_clean_build`.                                                                                                                                  |
 
## 9. Next steps
 
When the orange LED blinks and the log output appears, the toolchain, board target, flashing, and USB console all work with the project's own firmware. The leg-control code can now be built on top of this application.
