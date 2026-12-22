<div align="center">

<a href="https://airframe.itgg.space"><img src="images/banner.jpg" alt="Airframe: take a drone apart in 3D, then plan your own ESP32 build" width="100%"></a>

<br>

<a href="https://airframe.itgg.space"><img src="images/buttons/open.png" alt="Open Airframe at airframe.itgg.space" height="52"></a>

<br>

<b><a href="#features">Features</a></b> &nbsp;·&nbsp; <b><a href="#screenshots">Screenshots</a></b> &nbsp;·&nbsp; <b><a href="#esp32-builds">ESP32 builds</a></b> &nbsp;·&nbsp; <b><a href="#drones">Drones</a></b> &nbsp;·&nbsp; <b><a href="#boards">Boards</a></b> &nbsp;·&nbsp; <b><a href="#how-its-built">How it’s built</a></b> &nbsp;·&nbsp; <b><a href="#author">Author</a></b>

</div>

<br>

Drone tutorials often start with a parts list and assume you already know what each part is for. **Airframe** starts with the drone itself: turn it in 3D, pull it apart, and hover any part to see its name and what it does.

When you know the parts, pick one of 15 **ESP32 designs** and follow it from bare frame to first power-up, with a parts list, pin connections and a step-by-step assembly in 3D. It runs in the browser, with nothing to install and no account.

<p align="center"><a href="https://airframe.itgg.space"><img src="images/hero.jpg" alt="Airframe home page: an FPV racing drone in 3D with its flight controller, motors and camera labelled" width="100%"></a></p>

> [!NOTE]
> **This repository is a showcase.** It holds pictures and information only; the site’s source code is not published.

> [!IMPORTANT]
> **The ESP32 builds are proposed designs for learning.** They have not been built or flight-tested, and their sizes, weights and flight times are targets, not measurements. Airframe is not affiliated with DJI, Antigravity or any other maker.

## Features

<table>
<tr>
<td width="33%" valign="top"><img src="images/icons/cube.svg" width="44" height="44" alt=""><br><b>Drones in 3D</b><br>Six drone types, 15 ESP32 builds and 7 commercial drones. Turn them, or switch between 3D, front, side, top and underside views.</td>
<td width="33%" valign="top"><img src="images/icons/labels.svg" width="44" height="44" alt=""><br><b>Every part explained</b><br>Hover a part to see its name and job. A separate guide explains all 35 parts in plain words and links to the drones that use them.</td>
<td width="33%" valign="top"><img src="images/icons/assemble.svg" width="44" height="44" alt=""><br><b>Take it apart</b><br>Press Explode and the drone separates into its frame, motors, propellers, boards, battery and screws, so you can see how it fits together.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="images/icons/target.svg" width="44" height="44" alt=""><br><b>Build it step by step</b><br>Assemble a drone in 3D, one step at a time. Each step says what to do and which tool it needs, such as a soldering iron or a screwdriver.</td>
<td width="33%" valign="top"><img src="images/icons/wire.svg" width="44" height="44" alt=""><br><b>Wiring and pins</b><br>Each ESP32 build lists its parts and shows which pin connects to what, with notes on what to watch out for and links to the sources.</td>
<td width="33%" valign="top"><img src="images/icons/search.svg" width="44" height="44" alt=""><br><b>A board catalog</b><br>Search 211 boards in 12 families, from ESP32 modules to dedicated flight controllers, by name, chip or use.</td>
</tr>
</table>

## Screenshots

### Taken apart

<table>
<tr>
<td width="50%"><a href="https://airframe.itgg.space/esp32-brushless-drone.html"><img src="images/brushless-exploded.jpg" alt="ESP32 Brushless Drone in exploded view"></a><br><sub>ESP32 Brushless Drone (DR10)</sub></td>
<td width="50%"><a href="https://airframe.itgg.space/dji-mini-4-pro.html"><img src="images/mini-4-pro-exploded.jpg" alt="DJI Mini 4 Pro teaching model in exploded view"></a><br><sub>DJI Mini 4 Pro</sub></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="https://airframe.itgg.space/dji-inspire-3.html"><img src="images/inspire-3-exploded.jpg" alt="DJI Inspire 3 teaching model in exploded view"></a><br><sub>DJI Inspire 3</sub></td>
<td width="50%"><a href="https://airframe.itgg.space/esp32-mini-drone.html"><img src="images/mini-drone-exploded.jpg" alt="ESP32 Mini Drone in exploded view"></a><br><sub>ESP32 Mini Drone (DR01)</sub></td>
</tr>
</table>

### Step-by-step assembly

<p align="center"><a href="https://airframe.itgg.space/esp32-mini-drone.html"><img src="images/assembly.jpg" alt="Assembly view: soldering the motor leads on the ESP32 Mini Drone, step 6 of 12" width="100%"></a></p>

### Different kinds of drone

<table>
<tr>
<td width="50%"><a href="https://airframe.itgg.space/dji-avata-2.html"><img src="images/avata-2.jpg" alt="DJI Avata 2 teaching model"></a><br><sub>DJI Avata 2, a ducted FPV drone</sub></td>
<td width="50%"><a href="https://airframe.itgg.space/dji-inspire-3.html"><img src="images/inspire-3.jpg" alt="DJI Inspire 3 teaching model"></a><br><sub>DJI Inspire 3, a cinema drone</sub></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="https://airframe.itgg.space/agricultural-drones.html"><img src="images/agricultural.jpg" alt="Agricultural spraying drone"></a><br><sub>Agricultural drone with spray tank</sub></td>
<td width="50%"><a href="https://airframe.itgg.space/fixed-wing-uavs.html"><img src="images/fixed-wing.jpg" alt="Fixed-wing UAV"></a><br><sub>Fixed-wing UAV</sub></td>
</tr>
</table>

### Reference pages

<table>
<tr>
<td width="50%"><a href="https://airframe.itgg.space/parts.html"><img src="images/parts.jpg" alt="Drone parts guide"></a><br><sub>35 parts explained</sub></td>
<td width="50%"><a href="https://airframe.itgg.space/boards.html"><img src="images/boards.jpg" alt="Board catalog with search and family filters"></a><br><sub>Board catalog</sub></td>
</tr>
</table>

### On a phone

<p align="center"><img src="images/phone.jpg" alt="ESP32 Mini Drone page on a phone" width="300"></p>

## ESP32 builds

<p align="center"><a href="https://airframe.itgg.space"><img src="images/builds.jpg" alt="The 15 proposed ESP32 builds, DR01 to DR15" width="100%"></a></p>

New to this? Start with the [ESP32 Mini Drone](https://airframe.itgg.space/esp32-mini-drone.html).

| | Build | Chip | Level | What it is |
|---|---|---|---|---|
| **DR01** | [ESP32 Mini Drone](https://airframe.itgg.space/esp32-mini-drone.html) | ESP32 | Beginner | The first drone to build: a 3D-printed frame, four coreless motors and a classic ESP32 dev board. |
| **DR02** | [ESP32-S2 Micro Drone](https://airframe.itgg.space/esp32-s2-micro-drone.html) | ESP32-S2 | Beginner | The circuit board is the frame: one PCB carries the controller, sensor and motor drivers. |
| **DR03** | [ESP32-S3 Quadcopter](https://airframe.itgg.space/esp32-s3-quadcopter.html) | ESP32-S3 | Intermediate | A dual-core ESP32-S3 runs flight control on one core and Wi-Fi telemetry on the other. |
| **DR04** | [XIAO Micro Drone](https://airframe.itgg.space/xiao-micro-drone.html) | XIAO ESP32-S3 | Beginner | A thumb-sized Seeed XIAO ESP32-S3 on a tiny 65 mm PCB frame. |
| **DR05** | [ESP32-CAM FPV Drone](https://airframe.itgg.space/esp32-cam-fpv-drone.html) | ESP32 + ESP32-CAM | Intermediate | An ESP32 flies it; a separate ESP32-CAM streams live video to your phone. |
| **DR06** | [ESP32 Tiny Whoop](https://airframe.itgg.space/esp32-tiny-whoop.html) | ESP32-S3 | Intermediate | Ducted props and a tiny FPV camera: an indoor whoop that bounces off walls. |
| **DR07** | [ESP32 Indoor Drone](https://airframe.itgg.space/esp32-indoor-drone.html) | ESP32-S3 | Intermediate | Prop guards, a downward distance sensor and gentle flight modes for classrooms and halls. |
| **DR08** | [ESP32 Altitude Hold Drone](https://airframe.itgg.space/esp32-altitude-hold-drone.html) | ESP32-S3 | Intermediate | Let go of the throttle and it stays put in height, using a barometer and a laser ranger. |
| **DR09** | [ESP32 Optical Flow Drone](https://airframe.itgg.space/esp32-optical-flow-drone.html) | ESP32-S3 | Advanced | Holds its position indoors without GPS by watching the floor move. |
| **DR10** | [ESP32 Brushless Drone](https://airframe.itgg.space/esp32-brushless-drone.html) | ESP32-S3 | Advanced | Carbon frame, brushless motors, a 4-in-1 ESC and an ExpressLRS receiver: real power. |
| **DR11** | [ESP32 Tricopter](https://airframe.itgg.space/esp32-tricopter.html) | ESP32 | Advanced | Three motors and a tail servo that tilts the rear motor to steer yaw. |
| **DR12** | [ESP32 Hexacopter](https://airframe.itgg.space/esp32-hexacopter.html) | ESP32-S3 | Advanced | Six motors for lifting power and a little redundancy, with GPS on a mast. |
| **DR13** | [ESP32 Educational Drone](https://airframe.itgg.space/esp32-educational-drone.html) | ESP32-S2 | Beginner | A tough, guarded PCB drone for classrooms, programmable from a browser. |
| **DR14** | [ESP32 Environmental Monitoring Drone](https://airframe.itgg.space/esp32-environmental-monitoring-drone.html) | ESP32-S3 | Advanced | Measures air quality, temperature and humidity at height and logs it with GPS position. |
| **DR15** | [ESP32 Custom PCB Drone](https://airframe.itgg.space/esp32-custom-pcb-drone.html) | ESP32-S3 | Advanced | Design your own flight-controller board with an ESP32-S3 module soldered right on the frame. |

## Drones

### Types

| Type | What it is for |
|---|---|
| [FPV drones](https://airframe.itgg.space/fpv-drones.html) | Fly from the drone's point of view: live video to goggles, full manual control. |
| [Camera drones](https://airframe.itgg.space/camera-drones.html) | Stable, GPS-guided platforms that carry a stabilised camera on a gimbal. |
| [Agricultural drones](https://airframe.itgg.space/agricultural-drones.html) | Heavy-lift multirotors that spray, spread and scout crops. |
| [Micro drones](https://airframe.itgg.space/micro-drones.html) | Palm-sized drones for indoor flying, learning and swarms. |
| [Fixed-wing UAVs](https://airframe.itgg.space/fixed-wing-uavs.html) | Wings for lift: long range and long flight times. |
| [Industrial drones](https://airframe.itgg.space/industrial-drones.html) | Rugged platforms that carry LiDAR, thermal cameras and other payloads for work. |

### Commercial drones

These are unofficial teaching models. Their figures come from published specs, and the boards and wiring inside are a typical layout, not a copy of the real drone.

| Drone | What it is |
|---|---|
| [DJI Mini 4 Pro](https://airframe.itgg.space/dji-mini-4-pro.html) | A sub-249 g folding camera drone with a 3-axis gimbal and vision sensors facing every way. |
| [DJI Mini 3](https://airframe.itgg.space/dji-mini-3.html) | The simpler Mini: same 3-axis gimbal and folding arms, with downward sensing only. |
| [DJI Mini 5 Pro](https://airframe.itgg.space/dji-mini-5-pro.html) | A 1-inch camera in a sub-250 g folding drone, with a forward LiDAR added to its vision sensors. |
| [DJI Lito 1](https://airframe.itgg.space/dji-lito-1.html) | An entry-level folding drone that senses in every direction with single (monocular) cameras. |
| [DJI Avata 2](https://airframe.itgg.space/dji-avata-2.html) | A ducted FPV cinewhoop: built-in prop guards, a single-axis camera and a 4-cell battery. |
| [Antigravity A1](https://airframe.itgg.space/antigravity-a1.html) | An 8K 360° drone: one lens looks up, one looks down, and the drone stitches itself out of the picture. |
| [DJI Inspire 3](https://airframe.itgg.space/dji-inspire-3.html) | A cinema drone: a full-frame 8K camera on a 3-axis gimbal, and arms that lift out of the shot after takeoff. |

## Boards

The [board catalog](https://airframe.itgg.space/boards.html) lists 211 microcontrollers, single-board computers and flight controllers used to build and fly drones.

| Family | Boards | Family | Boards |
|---|:-:|---|:-:|
| Espressif ESP | 12 | Nordic Semiconductor | 8 |
| Raspberry Pi | 14 | Orange Pi | 10 |
| Arduino | 14 | NVIDIA Jetson | 8 |
| STM32 | 16 | Other single-board computers | 37 |
| Seeed Studio XIAO | 11 | Other microcontroller families | 41 |
| Teensy | 7 | Dedicated flight controllers | 33 |

## How it’s built

| Area | How it works |
|---|---|
| **3D models** | The ESP32 builds and drone types are built in the browser from part builders: frames, motors, propellers, boards, wires and screws. Some commercial drones are adapted from detailed 3D files with the logos removed. |
| **Rendering** | three.js and WebGL, with real-time lighting and shadows. Graphics are prepared in the background so the page stays responsive while a drone loads. |
| **Pages** | Static pages, one per drone, generated from the drone data. The text is in the page itself, so it can be read before the 3D loads. |
| **Checks** | An automated check goes over all 28 models for loose wire ends, parts that overlap and parts that don’t separate when exploded. |
| **Sources** | Build and category pages link to the documentation for the firmware and parts they mention, such as ESP-Drone, ESP-FC and Espressif’s chip guides. |

## Safety

Bench-test with the propellers off. Fly where it’s legal and away from people; many countries need registration above a weight limit. Store and charge LiPo batteries in a fire-safe bag, and never charge them unattended.

## Author

Made by **Geevarghese K Thomas**. Read about the project on [my portfolio’s Airframe page](https://www.itgg.space/projects/airframe.html). Airframe sits alongside [Pinout](https://pinout.itgg.space), the [ESP32 Workshop](https://esp32.itgg.space), the [Flipper Zero Workshop](https://flipper.itgg.space) and the [Pi 5 Workshop](https://rpi5.itgg.space).

<p><a href="https://www.itgg.space/projects/airframe.html"><img src="images/buttons/portfolio.png" alt="Airframe on my portfolio, itgg.space" height="44"></a>&nbsp;<a href="https://www.linkedin.com/in/geevarghese-k-thomas"><img src="images/buttons/linkedin.png" alt="LinkedIn" height="44"></a>&nbsp;<a href="https://github.com/geevarghesekthomas84-sys"><img src="images/buttons/github.png" alt="GitHub" height="44"></a>&nbsp;<a href="https://buymeacoffee.com/geevarghes2"><img src="images/buttons/coffee.png" alt="Buy me a coffee" height="44"></a></p>

<sub>Pictures and text in this repository © Geevarghese K Thomas, all rights reserved. All product names, logos and brands belong to their owners; Airframe is not affiliated with or endorsed by any of them.</sub>
