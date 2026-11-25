Welcome to the **Robotic-Dog-Leg** wiki. This is the firmware that controls the robotic dog's legs. It runs on a **Teensy 4.1** and is written in **C++** on **Zephyr RTOS**.
 
> [!TIP]
> New to the project? Follow the pages in order, starting with **00**.
 
## Start here
 
| Page                                                          | What you will do                                                                                          |
|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| [00 ‐ Installation and Setup](00-‐-Installation-and-Setup)    | Install VS Code and its extensions, set up Zephyr and the ARM toolchain, and flash Zephyr's Blinky sample |
| [01 ‐ Blink an LED](01-‐-Blink-an-LED)                        | Build the project's own firmware, flash it with the project scripts, and read its log output over USB     |
 
## At a glance
 
| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Board               | PJRC Teensy 4.1 (NXP i.MX RT1062, ARM Cortex-M7, 600 MHz)        |
| Zephyr board target | `teensy41`                                                       |
| RTOS                | Zephyr v4.4.0                                                    |
| Toolchain           | Zephyr SDK 1.0.1, `arm-zephyr-eabi`                              |
| Language            | C++20 (`CONFIG_STD_CPP20`)                                       |
| Flashing            | Teensy program button + `teensy_loader_cli`, or PJRC's Teensy Loader |
| Console             | USB serial (CDC ACM), opened with the project's serial monitor   |
 
## Firmware layout
 
```
submodule/legs/
├── CMakeLists.txt        Connects the app to Zephyr
├── prj.conf              Zephyr settings (C++20, LED, logging, USB console)
├── app.overlay           Sends the console to the Teensy's USB port
├── src/
│   └── main.cpp          The firmware
└── scripts/
    ├── 00_env            Helper used by the other scripts
    ├── 01_setup          Run once per computer
    ├── 02_build          Build what changed
    ├── 03_clean_build    Delete the old build and rebuild everything
    ├── 04_flash          Build, flash, and open the serial monitor
    └── 05_serial_monitor.py
```
 
## Everyday commands
 
Run these from `submodule/legs`:
 
| Task                                    | Windows (Command Prompt)            | Linux                                  |
|-----------------------------------------|-------------------------------------|----------------------------------------|
| Set up (once per computer)              | `scripts\01_setup.bat`              | `bash scripts/01_setup.sh`             |
| Build                                   | `scripts\02_build.bat`              | `bash scripts/02_build.sh`             |
| Clean full rebuild                      | `scripts\03_clean_build.bat`        | `bash scripts/03_clean_build.sh`       |
| Build, flash, and open the monitor      | `scripts\04_flash.bat`              | `bash scripts/04_flash.sh`             |
 

## Current sensor addresses

Each leg has three **Adafruit INA228 STEMMA QT** boards, one per servo, on the Teensy's I²C bus (pin 18 SDA, pin 19 SCL). Every board on the bus needs its own address, which you set with the A0 and A1 solder jumpers on the back.

| Servo   | A0 jumper | A1 jumper | Address | Status      |
|---------|-----------|-----------|---------|-------------|
| Tilt    | Open      | Open      | `0x40`  | In use      |
| Hip     | Closed    | Open      | `0x41`  | In use      |
| Knee    | Open      | Closed    | `0x44`  | In use      |
| (spare) | Closed    | Closed    | `0x45`  | Left over   |

> [!NOTE]
> We are currently using `0x40`, `0x41` and `0x44`. `0x45` is the only address left over. The jumpers can only tie A0 and A1 to VIN, so the board offers just these four.

What you need to do:

1. Leave the tilt board as it comes. A new board has both jumpers open, so it starts at `0x40`.
2. Solder the **A0** jumper closed on the hip board (`0x41`), and the **A1** jumper closed on the knee board (`0x44`).
3. Label each board with its address, and never put two boards with the same address on one bus.

For why the INA228 was picked and how it connects to the Teensy, see [01 ‐ Current Sensor](https://github.com/artorias961/Robotic-Dog-Electrical/wiki/01-%E2%80%90-Current-Sensor) in the Robotic-Dog-Electrical wiki.


## Useful links
 
- [Robotic-Dog main project](https://github.com/artorias961/Robotic-Dog)
- [Zephyr documentation](https://docs.zephyrproject.org/latest/)
- [Zephyr: PJRC Teensy 4 board](https://docs.zephyrproject.org/latest/boards/pjrc/teensy4/doc/index.html)
- [Zephyr: C++ language support](https://docs.zephyrproject.org/latest/develop/languages/cpp/index.html)
- [PJRC Teensy Loader](https://www.pjrc.com/teensy/loader.html)
 
