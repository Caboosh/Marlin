# Caboosh's Marlin Fork for the SKR Mini E3 V3.0
as BTT Don't publish more than just prebuilt binaries i felt it necessary to have my own fork setup for this board. Firmware here is setup for an Ender 3 Pro.

A Lot of the changes i have done here are inspired by the changes [Taomyn made in their fork.](https://github.com/Taomyn/Marlin/tree/Ender-3-Pro_SKR-Mini-E3-v3)

## Printer Hardware
- Ender 3 Pro
- Creality DD Upgrade (the new carriage that mounts the stepper to it)
- BTT SKR Mini E3 V3.0
- BTT TFT35 V3
- 3DTouch BLTouch Clone

## Build Software
 - VSCode + PlatformIO + AutoMarlinBuilder

## IF FIRMWARE DOES NOT FLASH
I've seen reports of V3.0's not flashing at all from the factory firmware, try the below:
- Download the latest stock firmware from BTT's Github
- Use an SD Card 4GB or Lower, format it to FAT and not FAT32
- Copy the new firmware to the SD Card, make sure its named firmware.bin
- Flash the stock firmware, afterwards you can flash this firmware 

# Marlin Configuration
### `platformio.ini`
- default environment: `STM32G0B1RE_btt`


### `Marlin/Version.h`
- Get rid of "bugfix" in the Version String: `"v2.1.x"`
- Set Build Date to the date/time Firmware was compiled: `__DATE " " __TIME__`


### `Marlin/_Bootscreen.h`
- Copied from the Ender 3 Pro Configuration Archive


### `Marlin/Statusscreen.h`
- Copied from the Ender 3 Pro Configuration Archive


### `Marlin/Configuration.h`
- Author Set to: `"(Cabooshy, E3-Pro with SKR-Mini-E3-V3.0)"`
- Enabled `CUSTOM_VERSION_FILE`
- Enabled `SHOW_CUSTOM_BOOTSCREEN`
- Enabled `CUSTOM_STATUS_SCREEN_MESSAGE`
- Set `MOTHERBOARD BOARD_BTT_SKR_MINI_E3_V3_0`
- Set `SERIAL_PORT 2`
- Set `BAUDRATE 115200`
- Enabled `BAUD_RATE_GCODE`
- Enabled `SERIAL_PORT_2`
- Enabled `BAUDRATE_2`
- Set `BAUDRATE_2 115200`
- Set `CUSTOM_MACHINE_NAME "EVA-01"`
- Set `TEMP_SENSOR_BED 1`
- Enabled `PIDTEMPBED`
- Enabled `PID_EDIT_MENU`
- Enabled `PID_AUTOTUNE_MENU`
- Set `EXTRUDE_MINTEMP` to 180 as 170 could lead to issues with some PLA Blends
- Set `EXTRUDE_MAXLENGTH` to 250 as that is may more than enough with a Direct Drive setup.
- Set X, Y, Z, E0 Driver Types to `TMC2209`
- Enabled `S_CURVE_ACCELERATION`
- Enabled `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` - my specific BLTouch Clone uses the older 8-bit wire setup of 3+2pin to connect, so this needs to be enabled.
- Enabled `USE_PROBE_FOR_Z_HOMING` - Marlin is funky sometimes and it needs this enabled to force the firmware to use the BLTouch for Z Homing, even though supposedly `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` auto enables this.
- Enabled `BLTOUCH`
- Set `NOZZLE_TO_PROBE_OFFSET` to the correct values for my setup, a 3DTouch on the Minimus Backplate.
- Set `PROBING_MARGIN 10`
- Set `XY_PROBE_FEEDRATE (166*60)`
- Set `Z_PROBE_FEEDRATE_FAST (10*60)`
- Enabled `Z_AFTER_PROBING`
- Enabled `Z_MIN_PROBE_REPEATABLILITY_TEST`
- Set `PROBING_NOZZLE_TEMP 0` - no need to preheat the nozzle for probing
- Set `PROBING_BED_TEMP 60` - this makes sure the Bed is preheated before it probes, as you get a more accurate ABL this way.
- Set `INVERT_X_DIR true` and `INVERT_E0_DIR true` - Correct setup for the Ender 3 Pro
- Set `Z_AFTER_HOMING 20` - Leaves more room to see nozzle and bed
- Set `X_BED_SIZE 235` and `Y_BED_SIZE 235` - Correct Setup for the Ender 3 Pro
- Set `Z_MAX_POS 250` - Correct setup for the Ender 3 Pro
- Enabled `DEBUG_LEVELLING_FEATURE` - since the STM32G0B1RE has the RAM, we can make use of this super useful define.
- Set `GRID_MAX_POINTS_X 7` - 5x5 is good, but 7x7 is better
- Enabled `EXTRAPOLATE_BEYOND_GRID`
- Enabled `ABL_BILINEAR_SUBDIVISION`
- Enabled `LCD_BED_LEVELING`
- Enabled `MESH_EDIT_MENU`
- Enabled `LEVEL_BED_CORNERS`
- Enabled `Z_SAFE_HOMING`
- Set `HOMING_FEEDRATE_MM_M { (50*60), (50*60), (10*60) }`
- Enabled `EEPROM_SETTINGS`
- Enabled `NOZZLE_PARK_FEATURE`
- Enabled `PRINTCOUNTER`
- Enabled `SDSUPPORT`
- Enabled `SD_CHECK_AND_RETRY`
- Enabled `INDIVIDUAL_AXIS_HOMING_MENU`
- Enabled `INDIVIDUAL_AXIS_HOMING_SUBMENU`
- Enabled `CR10_STOCKDISPLAY` - This keeps compatibility with the 12864 LCD that the Ender has stock, as well as allowing Marlin Mode with the BTT TFT35 E3 V3 and similar Displays with a Marlin Emulation mode.
- Enabled `FAN_SOFT_PWM`

### `Marlin/Configuration_adv.h`
- Set `WATCH_TEMP_PERIOD 40`
- Set `WATCH_BED_TEMP_PERIOD 90`
- Enabled `HOTEND_IDLE_TIMEOUT`
- Set `HOTEND_IDLE_TIMEOUT_SEC (10*60)`
- Enabled `USE_CONTROLLER_FAN`
- Set `CONTROLLER_FAN_PIN PB15`
- Enabled `CONTROLLER_FAN_EDITABLE`
- Set `E0_AUTO_FAN_PIN PC7`
- Enabled `QUICK_HOME`
- Enabled `XY_FREQUENCY_LIMIT`
- Enabled `ADAPTIVE_STEP_SMOOTHING`
- Enabled `BEEP_ON_FEEDRATE_CHANGE`
- Enabled `PROBE_OFFSET_WIZARD`
- Enabled `PROBE_OFFSET_WIZARD_START_Z`
- Set `PROBE_OFFSET_WIZARD_XY_POS { X_CENTER + 40, Y_CENTER }` - This pushes the probe back to the centre of the bed
- Enabled `LCD_INFO_MENU`
- Enabled `TURBO_BACK_MENU_ITEM` - This makes it so the back option stays highlighted when you're going back through the menu system.
- Set `LCD_TIMEOUT_TO_STATUS 30000` - Stop the screen dimming too quickly
- Enabled `SOUND_MENU_ITEM`
- Disabled `BOOT_MARLIN_LOGO_SMALL`
- Enabled `STATUS_MESSAGE_SCROLLING`
- Enabled `LCD_DECIMAL_SMALL_XY`
- Enabled `LCD_SET_PROGRESS_MANUALLY`
- Enabled `SHOW_REMAINING_TIME`
- Enabled `USE_M73_REMAINING_TIME`
- Enabled `ROTATE_PROGRESS_DISPLAY`
- Enabled `LCD_PROGRESS_BAR`
- Enabled `LCD_PROGRESS_BAR_TEST`
- Enabled `GCODE_REPEAT_MARKERS`
- Enabled `SDCARD_SORT_ALPHA`
- Set `SDSORT_LIMIT 255`
- Set `SDSORT_GCODE true`
- Set `SDSORT_USES_RAM true`
- Set `SDSORT_CACHE_NAMES true`
- Enabled `UTF_FILENAME_SUPPORT`
- Enabled `LONG_FILENAME_HOST_SUPPORT`
- Enabled `SCROLL_LONG_FILENAMES`
- Enabled `AUTO_REPORT_SD_STATUS`
- Set `SDCARD_CONNECTION ONBOARD` - This is correct for the BTT SKR Mini E3 V3.0
- Enabled `XYZ_NO_FRAME`
- Disabled `XYZ_HOLLOW_FRAME`
- Disabled `STATUS_CHAMBER_ANIM` - the Ender 3 Pro is an Open Air printer, it has no Heated Chamber so therefore we don't need to show Chamber Status
- Enabled `STATUS_ALT_BED_BITMAP` and `STATUS_ALT_FAN_BITMAP` as they look nicer imo.
- Set `STATUS_FAN_FRAMES 4`
- Enabled `BOOT_MARLIN_LOGO_ANIMATED`
- Enabled `BABYSTEPPING`
- Set `BABYSTEP_MULTIPLICATOR_Z 4`
- Enabled `DOUBLECLICK_FOR_Z_BABYSTEPPING` - This allows you to get into the Babystepping menu by double clicking the rotary knob (Stock LCD / Marlin Emulation(needs testing it should work.))
- Enabled `BABYSTEP_ZPROBE_OFFSET`
- Enabled `BABYSTEP_ZPROBE_GFX_OVERLAY` - Shows you which way to turn the knob for adjustment
- Set `BLOCK_BUFFER_SIZE 32`, `BUFSIZE 32` and `TX_BUFFER_SIZE 32` - This drastically improves the performance of the printer when using USB Comms, since the stock buffer size can get very easily overwhelmed when printing over USB.
- Enabled `BEZIER_CURVE_SUPPORT`
- Enabled `EMERGENCY_PARSER`
- Enabled `ADVANCED_OK`
- Enabled `SERIAL_FLOAT_PRECISION`
- Enabled `ADVANCED_PAUSE_FEATURE`
- Set `FILAMENT_CHANGE_UNLOAD_FEEDRATE 100`
- Set `FILAMENT_CHANGE_UNLOAD_LENGTH 80`
- Set `FILAMENT_CHANGE_SLOW_LOAD_FEEDRATE 10`
- Set `FILAMENT_CHANGE_SLOW_LOAD_LENGTH 25`
- Set `FILAMENT_CHANGE_FAST_LOAD_FEEDRATE 10`
- Set `FILAMENT_CHANGE_FAST_LOAD_LENGTH 150`
- Set `ADVANCED_PAUSE_CONTINUOUS_PURGE`
- Enabled `PARK_HEAD_ON_PAUSE`
- Enabled `FILAMENT_LOAD_UNLOAD_GCODES`
- Set `X_CURRENT 580`, `Y_CURRENT 580`, `Z_CURRENT 580`, and `E0_CURRENT 650` - Correct Setup for the Ender 3 Pro
- Set `X_CURRENT_HOME X_CURRENT /2`
- Set `Y_CURRENT_HOME Y_CURRENT /2`
- Set `Z_CURRENT_HOME Z_CURRENT /2`
- Set `CHOPPER_TIMING CHOPPER_DEFAULT_24V` - Correct for the Ender 3 Pro with 24V PSU
- Enabled `MONITOR_DRIVER_STATUS`
- Set `Z_HYBRID_THRESHOLD 20`
- Added `DIAG_JUMPERS_REMOVED` - As i don't use Sensorless Homing and none of the Diag Jumpers are installed, adding this define shuts up the warning related to this when compiling.
- Set `X_STALL_SENSITIVITY 72`
- Set `Y_STALL_SENSITIVITY 70`
- Set `Z_STALL_SENSITIVITY 10`
- Enabled `IMPROVE_HOMING_RELIABILITY`
- Enabled `SQUARE_WAVE_STEPPING`
- Enabled `TMC_DEBUG`
- Enabled `M115_GEOMETRY_REPORT`
- Enabled `M114_DETAIL`
- Enabled `M114_REALTIME`
- Enabled `REPORT_FAN_CHANGE`
- Enabled `GCODE_QUOTED_STRINGS`
- Enabled `GCODE_CASE_INSENSITIVE` - GCode can now be either `UPPER` or `lower` 
- Enabled `HOST_ACTION_COMMANDS`
- Enabled `HOST_PAUSE_M76`
- Enabled `HOST_PROMPT_SUPPORT`
- Enabled `HOST_STATUS_NOTIFICATIONS`
- Enabled `CANCEL_OBJECTS` - similar to Klippers' Exclude Objects
- Enabled `FWRETRACT`

<hr>

# ORIGINAL README BELOW
<p align="center"><img src="buildroot/share/pixmaps/logo/marlin-outrun-nf-500.png" height="250" alt="MarlinFirmware's logo" /></p>

<h1 align="center">Marlin 3D Printer Firmware</h1>

<p align="center">
    <a href="/LICENSE"><img alt="GPL-V3.0 License" src="https://img.shields.io/github/license/marlinfirmware/marlin.svg"></a>
    <a href="//github.com/MarlinFirmware/Marlin/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/marlinfirmware/marlin.svg"></a>
    <a href="//github.com/MarlinFirmware/Marlin/releases"><img alt="Last Release Date" src="https://img.shields.io/github/release-date/MarlinFirmware/Marlin"></a>
    <a href="//github.com/MarlinFirmware/Marlin/actions/workflows/ci-build-tests.yml"><img alt="CI Status" src="https://github.com/MarlinFirmware/Marlin/actions/workflows/ci-build-tests.yml/badge.svg"></a>
    <a href="//github.com/sponsors/thinkyhead"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/thinkyhead?color=db61a2"></a>
    <br />
    <a href="//bsky.app/profile/marlinfw.org"><img alt="Follow marlinfw.org on Bluesky" src="https://img.shields.io/badge/Follow%20@marlinfw.org-0085ff?logo=bluesky&logoColor=white"></a>
    <a href="//fosstodon.org/@marlinfirmware"><img alt="Follow MarlinFirmware on Mastodon" src="https://img.shields.io/mastodon/follow/109450200866020466?domain=https%3A%2F%2Ffosstodon.org&logoColor=%2300B&style=social"></a>
</p>

### 🌍 Translations
<table>
<tr>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=an">Aragonés</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=bg">Български</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=ca">Català</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=cs">Čeština</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=da">Dansk</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=de">Deutsch</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=el">Ελληνικά</a></td>
</tr>
<tr>
  <td><a href="//github.com/MarlinFirmware/Marlin">English</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=es">Español</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=eu">Euskara</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=fi">Suomi</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=fr">Français</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=gl">Galego</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=hr">Hrvatski</a></td>
</tr>
<tr>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=hu">Magyar</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=it">Italiano</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=ja">にほんご</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=ko">한국어</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=nl">Nederlands</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=pl">Polski</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=pt">Português</a></td>
</tr>
<tr>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=pt-BR">Português (Brasil)</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=ro">Română</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=ru">Русский</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=sk">Slovenčina</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=sv">Svenska</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=tr">Türkçe</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=uk">Українська</a></td>
</tr>
<tr>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=vi">Tiếng Việt</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=zh-CN">简体中文</a></td>
  <td><a href="//translate.google.com/translate?u=github.com/MarlinFirmware/Marlin&sl=auto&tl=zh-TW">繁體中文</a></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
</tr>
</table>

Additional documentation can be found at the [Marlin Home Page](//marlinfw.org/).
Please test this firmware and let us know if it misbehaves in any way. Volunteers are standing by!

---

## Marlin 2.1 Bugfix Branch

__Not for production use. Use with caution!__

Marlin 2.1 continues to support both 32-bit ARM and 8-bit AVR boards while adding support for up to 9 coordinated axes and to up to 8 extruders.

This branch is for patches to the latest 2.1.x release version. Periodically this branch will form the basis for the next minor 2.1.x release.

Download earlier versions of Marlin on the [Releases page](//github.com/MarlinFirmware/Marlin/releases).

## Example Configurations

Before you can build Marlin for your machine you'll need a configuration for your specific hardware. Upon request, your vendor will be happy to provide you with the complete source code and configurations for your machine, but you'll need to get updated configuration files if you want to install a newer version of Marlin. Fortunately, Marlin users have contributed dozens of tested configurations to get you started. Visit the [MarlinFirmware/Configurations](//github.com/MarlinFirmware/Configurations) repository to find the right configuration for your hardware.

## Building Marlin 2.1

To build and upload Marlin you will use one of these tools:

- The free [Visual Studio Code](//code.visualstudio.com/download) using the [Auto Build Marlin](//marlinfw.org/docs/basics/auto_build_marlin.html) extension.
- The free [Arduino IDE](//www.arduino.cc/en/main/software) : See [Building Marlin with Arduino](//marlinfw.org/docs/basics/install_arduino.html)
- You can also use VSCode with devcontainer : See [Installing Marlin (VSCode devcontainer)](http://marlinfw.org/docs/basics/install_devcontainer_vscode.html).

Marlin is optimized to build with the **PlatformIO IDE** extension for **Visual Studio Code**. You can still build Marlin with **Arduino IDE**, and we hope to improve the Arduino build experience, but at this time PlatformIO is the better choice.

## 8-Bit AVR Boards

We intend to continue supporting 8-bit AVR boards in perpetuity, maintaining a single codebase that can apply to all machines. We want casual hobbyists and tinkerers and owners of older machines to benefit from the community's innovations just as much as those with fancier machines. Plus, those old AVR-based machines are often the best for your testing and feedback!

## Hardware Abstraction Layer (HAL)

Marlin includes an abstraction layer to provide a common API for all the platforms it targets. This allows Marlin code to address the details of motion and user interface tasks at the lowest and highest levels with no system overhead, tying all events directly to the hardware clock.

Every new HAL opens up a world of hardware. At this time we need HALs for RP2040 and the Duet3D family of boards. A HAL that wraps an RTOS is an interesting concept that could be explored. Did you know that Marlin includes a Simulator that can run on Windows, macOS, and Linux? Join the Discord to help move these sub-projects forward!

### Supported Platforms

  Platform|MCU|Example Boards
  --------|---|-------
  [Arduino AVR](//www.arduino.cc/)|ATmega|RAMPS, Melzi, RAMBo
  [Teensy++ 2.0](//www.microchip.com/en-us/product/AT90USB1286)|AT90USB1286|Printrboard
  [Arduino Due](//www.arduino.cc/en/Guide/ArduinoDue)|SAM3X8E|RAMPS-FD, RADDS, RAMPS4DUE
  [ESP32](//github.com/espressif/arduino-esp32)|ESP32|FYSETC E4, E4d@BOX, MRR
  [GD32](//www.gigadevice.com/)|GD32 ARM Cortex-M4|Creality MFL GD32 V4.2.2
  [HC32](//www.huazhoucn.com/)|HC32|Ender-2 Pro, Voxelab Aquila
  [LPC1768](//www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1700-cortex-m3/512-kb-flash-64-kb-sram-ethernet-usb-lqfp100-package:LPC1768FBD100)|ARM® Cortex-M3|MKS SBASE, Re-ARM, Selena Compact
  [LPC1769](//www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1700-cortex-m3/512-kb-flash-64-kb-sram-ethernet-usb-lqfp100-package:LPC1769FBD100)|ARM® Cortex-M3|Smoothieboard, Azteeg X5 mini, TH3D EZBoard
  [Pico RP2040](//www.raspberrypi.com/documentation/microcontrollers/pico-series.html)|Dual Cortex M0+|BigTreeTech SKR Pico
  [STM32F103](//www.st.com/en/microcontrollers-microprocessors/stm32f103.html)|ARM® Cortex-M3|Malyan M200, GTM32 Pro, MKS Robin, BTT SKR Mini
  [STM32F401](//www.st.com/en/microcontrollers-microprocessors/stm32f401.html)|ARM® Cortex-M4|ARMED, Rumba32, SKR Pro, Lerdge, FYSETC S6, Artillery Ruby
  [STM32F7x6](//www.st.com/en/microcontrollers-microprocessors/stm32f7x6.html)|ARM® Cortex-M7|The Borg, RemRam V1
  [STM32G0B1RET6](//www.st.com/en/microcontrollers-microprocessors/stm32g0x1.html)|ARM® Cortex-M0+|BigTreeTech SKR mini E3 V3.0
  [STM32H743xIT6](//www.st.com/en/microcontrollers-microprocessors/stm32h743-753.html)|ARM® Cortex-M7|BigTreeTech SKR V3.0, SKR EZ V3.0, SKR SE BX V2.0/V3.0
  [SAMD21P20A](//www.adafruit.com/product/4064)|ARM® Cortex-M0+|Adafruit Grand Central M4
  [SAMD51P20A](//www.adafruit.com/product/4064)|ARM® Cortex-M4|Adafruit Grand Central M4
  [Teensy 3.2/3.1](//www.pjrc.com/teensy/teensy31.html)|MK20DX256VLH7 ARM® Cortex-M4|
  [Teensy 3.5](//www.pjrc.com/store/teensy35.html)|MK64FX512-VMD12 ARM® Cortex-M4|
  [Teensy 3.6](//www.pjrc.com/store/teensy36.html)|MK66FX1MB-VMD18 ARM® Cortex-M4|
  [Teensy 4.0](//www.pjrc.com/store/teensy40.html)|MIMXRT1062-DVL6B ARM® Cortex-M7|
  [Teensy 4.1](//www.pjrc.com/store/teensy41.html)|MIMXRT1062-DVJ6B ARM® Cortex-M7|
  Linux Native|x86 / ARM / RISC-V|Raspberry Pi GPIO
  Simulator|Windows, macOS, Linux|Desktop OS
  [All supported boards](//marlinfw.org/docs/hardware/boards.html#boards-list)|All platforms|All boards

## Marlin Support

The Issue Queue is reserved for Bug Reports and Feature Requests. Please use the following resources for help with configuration and troubleshooting:

- [Marlin Documentation](//marlinfw.org) - Official Marlin documentation
- [Marlin Discord](//discord.com/servers/marlin-firmware-461605380783472640) - Discuss issues with Marlin users and developers
- Facebook Group ["Marlin Firmware"](//www.facebook.com/groups/1049718498464482/)
- RepRap.org [Marlin Forum](//forums.reprap.org/list.php?415)
- Facebook Group ["Marlin Firmware for 3D Printers"](//www.facebook.com/groups/3Dtechtalk/)
- [Marlin Configuration](//www.youtube.com/results?search_query=marlin+configuration) on YouTube

## Contributing Patches

You can contribute patches by submitting a Pull Request to the ([bugfix-2.1.x](//github.com/MarlinFirmware/Marlin/tree/bugfix-2.1.x)) branch.

- We use branches named with a "bugfix" or "dev" prefix to fix bugs and integrate new features.
- Follow the [Coding Standards](//marlinfw.org/docs/development/coding_standards.html) to gain points with the maintainers.
- Please submit Feature Requests and Bug Reports to the [Issue Queue](//github.com/MarlinFirmware/Marlin/issues/new/choose). See above for user support.
- Whenever you add new features, be sure to add one or more build tests to `buildroot/tests`. Any tests added to a PR will be run within that PR on GitHub servers as soon as they are pushed. To minimize iteration be sure to run your new tests locally, if possible.
  - Local build tests:
    - All: `make tests-config-all-local`
    - Single: `make tests-config-single-local TEST_TARGET=...`
  - Local build tests in Docker:
    - All: `make tests-config-all-local-docker`
    - Single: `make tests-config-all-local-docker TEST_TARGET=...`
  - To run all unit test suites:
    - Using PIO: `platformio run -t test-marlin`
    - Using Make: `make unit-test-all-local`
    - Using Docker + make: `maker unit-test-all-local-docker`
  - To run a single unit test suite:
    - Using PIO: `platformio run -t marlin_<test-suite-name>`
    - Using make: `make unit-test-single-local TEST_TARGET=<test-suite-name>`
    - Using Docker + make: `maker unit-test-single-local-docker TEST_TARGET=<test-suite-name>`
- If your feature can be unit tested, add one or more unit tests. For more information see our documentation on [Unit Tests](test).

## Contributors

Marlin is constantly improving thanks to a huge number of contributors from all over the world bringing their specialties and talents. Huge thanks are due to [all the contributors](//github.com/MarlinFirmware/Marlin/graphs/contributors) who regularly patch up bugs, help direct traffic, and basically keep Marlin from falling apart. Marlin's continued existence would not be possible without them.

Marlin Firmware original logo design by Ahmet Cem TURAN [@ahmetcemturan](//github.com/ahmetcemturan).

## Project Leadership

Name|Role|Link|Donate
----|----|----|----
🇺🇸 Scott Lahteine|Project Lead|[[@thinkyhead](//github.com/thinkyhead)]|[💸 Donate](//marlinfw.org/docs/development/contributing.html#donate)
🇺🇸 Roxanne Neufeld|Admin|[[@Roxy-3D](//github.com/Roxy-3D)]|
🇺🇸 Keith Bennett|Admin|[[@thisiskeithb](//github.com/thisiskeithb)]|[💸 Donate](//github.com/sponsors/thisiskeithb)
🇺🇸 Jason Smith|Admin|[[@sjasonsmith](//github.com/sjasonsmith)]|
🇧🇷 Victor Oliveira|Admin|[[@rhapsodyv](//github.com/rhapsodyv)]|
🇬🇧 Chris Pepper|Admin|[[@p3p](//github.com/p3p)]|
🇳🇿 Peter Ellens|Admin|[[@ellensp](//github.com/ellensp)]|[💸 Donate](//ko-fi.com/ellensp)
🇺🇸 Bob Kuhn|Admin|[[@Bob-the-Kuhn](//github.com/Bob-the-Kuhn)]|
🇳🇱 Erik van der Zalm|Founder|[[@ErikZalm](//github.com/ErikZalm)]|

## Star History

<a id="starchart" href="//star-history.com/#MarlinFirmware/Marlin&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=MarlinFirmware/Marlin&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=MarlinFirmware/Marlin&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=MarlinFirmware/Marlin&type=Date" />
  </picture>
</a>

## License

Marlin is published under the [GPL license](/LICENSE) because we believe in open development. The GPL comes with both rights and obligations. Whether you use Marlin firmware as the driver for your open or closed-source product, you must keep Marlin open, and you must provide your compatible Marlin source code to end users upon request. The most straightforward way to comply with the Marlin license is to make a fork of Marlin on Github, perform your modifications, and direct users to your modified fork.
