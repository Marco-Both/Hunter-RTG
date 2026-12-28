# Hunter 360 – Quick Guide

Drive, sail or fly a Hunter vehicle freely across the islands of _Hunter_.
The camera can be turned all the way around the vehicle, tilted and zoomed.

**Requirements:** Amiga with AGA (A1200/A4000), Kickstart 3.0, 68020; 68030/50 with fast RAM recommended.
The file `hunter.dat` must be in the same directory as the program.

**Creating `hunter.dat`:** copy `Disk.1` from your own WHDLoad installation of Hunter (English or German) into
the same directory and start `MakeData`.

## 1. Starting

Double-click the icon or type `Hunter360` in the Shell. The menu appears:

![Menu](images/menu.png)

`Cursor up/down` selects a line, `Cursor left/right` changes the value, `Return` starts, `Esc` quits.

| Line       | Meaning                                                                       |
| ---------- | ----------------------------------------------------------------------------- |
| World      | Hunter's island worlds 1–3 or a world of your own                             |
| Seed       | the number the island is generated from: type `0`–`9`/`A`–`F`, Space = random |
| Vehicle    | one of 20 vehicles                                                            |
| View range | 4–10; smaller = faster                                                        |
| Haze       | haze at the edge of the view range, or off                                    |
| Language   | English (default) or German                                                   |

## 2. Driving

![Jeep from behind, with the on-screen display](images/jeep_drive.png)

| Key                | Function                                                           |
| ------------------ | ------------------------------------------------------------------ |
| `W` / `S`          | accelerate / brake and reverse                                     |
| `A` / `D`          | steer                                                              |
| Joystick in port 2 | same as `W` `A` `S` `D`                                            |
| Space / fire       | get out (only when stopped); on foot: get into the nearest vehicle |
| `Esc`              | back to the menu                                                   |

The top of the screen shows frame rate, number of polygons, position, vehicle and speed.

Land vehicles stay on land, boats on the water. The hovercraft can do both;
helicopters and the aircraft fly anywhere.

## 3. Camera

| Key                                               | Function                                     |
| ------------------------------------------------- | -------------------------------------------- |
| Cursor left/right or mouse                        | turn around the vehicle                      |
| Cursor up/down or right mouse button + mouse      | tilt, from level to almost straight down     |
| `Q` / `E` or keypad `+` / `-`                     | closer / further away                        |
| Mouse left/right, no button                       | Camera turns around the vehicle, full 360°   |
| Hold right mouse button + move mouse forward/back | Camera tilts; moving sideways still turns it |
| Click left mouse button once                      | Camera returns to behind the vehicle         |

## 4. Vehicles and viewing angles

|                                                                                    |                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![Jeep](images/jeep_front.png)<br>Jeep, close up from the front                    | ![Hovercraft](images/hovercraft_side.png)<br>Hovercraft, from the side |
| ![Helicopter](images/helicopter_behind.png)<br>Helicopter, from behind at an angle | ![Helicopter](images/helicopter_top.png)<br>Helicopter, from above     |
| ![Aircraft](images/aircraft_front.png)<br>Aircraft, close up from the front        | ![Bicycle](images/bicycle_side.png)<br>Bicycle, from the side          |
