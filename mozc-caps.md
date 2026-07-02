# Google Caps

<table><tr><td>

![caps](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/images/caps.webp)
</td><td>

![Gboard CAPS version](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/header.jpg)
</td></tr>
<tr><td colspan="2">

- [Blog](https://g.co/CAPS)
- [Promotional video](https://www.youtube.com/watch?v=6vib77CUxNM)
- [Announce](https://japan.googleblog.com/2023/10/caps.html)
- Source: [/mozc-caps](https://github.com/aeryli/google-caps/tree/main/mozc-caps)
- Release date: Oct 1st, 2023
- Date  Edited: July 1st, 2026
</td></tr>
</table>

This directory contains the firmware and hardware design for Gboard CAPS, released on **Oct 1, 2023**.
This is not an officially supported Google product.

# Contents

- hardware:  Building, parts
- firmware:  Software.

# Hardware

## Parts

- [M5StickC Plus](https://shop.m5stack.com/products/m5stickc-plus-esp32-pico-mini-iot-development-kit)
- [SS-10GL13 micro switch](https://www.digikey.com/en/products/detail/omron-electronics-inc-emc-div/SS-10GL13/369863)
- [INC-100 bump cap insert](https://www.midori-helmet.jp/pickup/inc-100/)
- [Grove connector cable](https://akizukidenshi.com/catalog/g/gC-16938/)
- [M3x10mm screw x 8](https://www.amazon.com/Phillips-Machine-Stainless-Hardware-Fastener/dp/B0FM8DHKKP/)
- [M2x8mm screw x 2](https://www.amazon.com/uxcell-Notebook-Computer-Phillips-Fastener/dp/B082XXRTPK/)
- [rubber band x 4](https://www.google.com/search?q=rubber%20bands)
- [hot glue](https://www.acehardware.com/departments/tools/fastening-tools/glue-guns/2801595)
- heat shrink tubing
- top plate (160mm x 160mm x T2.5mm MDF board or a 3D printed part)

## Building

### Step 1: Prepare required parts
<table><tr> 3D printed parts: <td>

- [bump cap insert mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/hardware/bump_cap_insert_mount.stl) x 2
  \
  ![bump cap insert mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/bump_cap_insert_mount.png)
</td><td>

- [sliding plate](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/hardware/sliding_plate.stl) x 2
  \
  ![sliding plate](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/sliding_plate.png)
</td><td>

- [top plate angle bracket mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/hardware/top_plate_angle_bracket_mount.stl) x 2
  \
  ![top plate angle bracket mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/top_plate_angle_bracket_mount.png)
</td><td>

- [switch mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/hardware/switch_mount.stl) x 1
  \
  ![switch mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/switch_mount.png)
</td><td>

- [top plate](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/hardware/top_plate.stl) x 1
  \
  ![top plate](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/top_board.png)
</td></tr></table>

### Step 2: Wiring
<table><tr><td colspan="4">

![switch with wire harness](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/switch_harness.jpg)
</td><td>

Connect the NO and the C terminals of the micro switch to the black and yellow
wires of the Grove cable, in any order. (These will be connected to port G33 and
GND of M5StickC Plus.)
</td></tr></table>

### Step 3: Build
<table><tr><td>

1. Put 2 rubber bands across the two latches on the sliding plates.
   \
   ![a](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/attach_rubber_band.jpg)
</td><td>

2. Attach one of the top plate angle bracket mounts to one of the sliding plates
   and fasten using M3 screws. Repeat for the other set.
   \
   ![outer_rail to top_plate_holder](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/assembly_1.png)
</td><td>

3. Fasten the angle bracket mount and sliding plate assemblies to the top plate
   using M3 screws \
   ![top_plate_holder to top_plate 1](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/assembly_2.png)
   \
   ![top_plate_holder to top_plate 2](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/assembly_3.png)
</td><td>

4. Screw the micro switch to the switch mount.
   \
   ![micro switch screwed on to a mount](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/switch_with_mount.jpg)
</td></tr><tr><td>

5. Glue the switch mount to one of the sliding plates. Check that the switch can
   be pressed by testing using one of the bump cap insert mounts.
   \
   ![a](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/switch_pressed.jpg)
</td><td>

6. Attach the mounts to the left and right side of the cap, and adhere using hot
   glue. \
   ![a](https://raw.githubusercontent.com/aeryli/google-caps/refs/heads/main/mozc-caps/images/mount_inner_rail.jpg)
</td><td>

7. Combine the two parts by attaching the sliding plates to the rails on the
   bump cap insert mounts.
</td><td>

8. Attach M5StickC Plus and connect the other side of the Grove connector that
   is attached to the micro switch.
</td></tr></table>

## Firmware

### Step 1: Environment setup

- Arduino IDE
- Libraries
  - [Madgwick library](https://github.com/arduino-libraries/MadgwickAHRS)
    - You can install from Arduino IDE's Library Manager.
  - [ESP32 BLE Keyboard library](https://github.com/T-vK/ESP32-BLE-Keyboard)
    - You can download zip file from github and install from Sketch -> Include
      Library -> Add .ZIP Library menu in Arduino IDE.
  - [IMU Library](https://github.com/yamaguchi-am/m5stack-examples)
    - Download
      [imu.h](https://github.com/yamaguchi-am/m5stack-examples/blob/main/imu/imu.h)
      and
      [imu.cpp](https://github.com/yamaguchi-am/m5stack-examples/blob/main/imu/imu.cpp)
      from this repository and put them into firmware/ directory.

### Step 2: Compile and upload

- Compile and upload the mozc-caps.ino firmware to the M5StickC Plus using
  Arduino IDE.

### Step 3: Calibration

- IMU (gyro sensor) calibration
  - After powering on the M5StickC Plus, the firmware will run calibration for
    the IMU.
  - While the display shows "calibrating" message, keep the device still.
  - You can also trigger the calibration process by long-pressing Button A.
- Setting the origin direction
  - When Button A is pressed, the origin direction is set to the current
    orientation of the device.

### Step 4: Connect

Connect the keyboard via Bluetooth to a PC or other device that has Google
Japanese Input/Gboard installed.

Note: This keyboard keeps sending keycodes even before you press the key. It is
for showing a preview of the selected character to be input on the connected
device.