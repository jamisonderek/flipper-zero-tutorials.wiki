# FlipperZero Game Engine (Video Game Engine)

## Overview
The FlipperZero Game Engine is a git submodule that you can include in your own Flipper Zero application. Because it is a sub-module, you should clone applications that use the engine using the `git clone --recursive` option (or `--recurse-submodules`).

The engine is located at [https://github.com/flipperdevices/flipperzero-game-engine](https://github.com/flipperdevices/flipperzero-game-engine) and typically people create a submodule in an **engine** directory.

The game engine contains two main parts:
- Game engine for playing games
  - `Game` has a bunch of `Level`* objects; described by `LevelBehavior`
  - `Level` has a bunch of `Entity`* objects (e.g. player, ball, coin, wall, etc. entity); described by `EntityDescription` 
  - `Entity` can have a rectangular or circular collider
  - `Sprite` (.png transformed to .fxbm image) can be loaded and rendered to Canvas
  - `Vector` (x & y position) and APIs for manipulating the vector
  - `GameManager` for getting `InputState`, switching `Level`, loading `Sprite` objects, showing frames-per-second, overall game context, etc.
- Sensor library for accessing the [Video Game Module](https://github.com/jamisonderek/flipper-zero-tutorials/wiki/Video-Game-Module)
  - Pitch : Assuming screen facing up & IR port facing left, then pitch is the tilt Left(+) / Right(-)
  - Roll : Assuming screen facing up & IR port facing left, then roll is the GPIO ports Down(+) / GPIO ports Up(-) 
  - Yaw : Assuming screen facing up & IR port facing left, then yaw is Counter-Clockwise(+) / Clockwise(-)

## Existing Games
The game engine was used by the [Air Arkanoid](https://lab.flipper.net/apps/air_arkanoid) game.

I wrote the [Air Labyrinth](https://lab.flipper.net/apps/air_labyrinth) game using the game engine.

JBlanked wrote [Flip World](https://lab.flipper.net/apps/flip_world) game using the game engine.

There is also an [example](https://github.com/flipperdevices/flipperzero-game-engine-example) game using the game engine. This example only has one level and does not leverage the Video Game Module for motion.

## Adding to your project
To add the submodule to your project, you typically run the following command in the same directory as your **application.fam** file.
  
`git submodule add https://github.com/flipperdevices/flipperzero-game-engine.git engine`

## IMU (Inertial Measurement Unit)
If you have a Video Game Module (VGM) attached to your Flipper Zero you can access the orientation in your application.  You need all of the code under the [sensors](https://github.com/flipperdevices/flipperzero-game-engine/tree/dev/sensors) folder, but it has no other dependencies.

Your application will need to [`#include "sensors/imu.h"`](https://github.com/flipperdevices/flipperzero-game-engine/blob/dev/sensors/imu.h)

You can then call: `Imu* imu = imu_alloc();` to obtain an Imu* object. When you call this method, it will try to acquire the IMU connected to the VGM (using pins 2-7, plus power [3v3] and GND). If it detects the module, it will also do a calibration. For best results, you should have the device in the expected orientation and not moving during this time. 

Calling `bool imu_present = imu_present(imu);` will return **true** if the IMU was present during the allocation call, otherwise it will return **false**. NOTE: If you are running custom firmware on the Video Game Module, it is possible that the onboard PI may be using the IMU and will be unavailable to the Flipper Zero.

To get orientation data...
```c
float pitch = imu_pitch_get(imu);
float roll = imu_roll_get(imu);
float yaw = imu_yaw_get(img);
```

When you are done with the IMU, you should release the resource using `imu_free(imu);`.