# Maze Solver

Arduino firmware for a line-following robot that is meant to solve a maze drawn with a black line.

This is an academic hobby project from 2016. It is not maintained, and the maze-solving part is unfinished (see [Status](#status)).

## What it does

- Reads five line sensors and steers with a PID controller to stay on the line.
- When the outer sensors detect a sharp turn, it stops the PID drive, turns, and waits for a sensor interrupt to signal that the turn is complete.
- Aims to solve the maze with a wall-following style rule. At a junction the priority is left turn, then straight, then right turn. At a dead end it makes a U-turn.
- In the planned design, the robot records the correct turns on a dry run and replays them on the next run.

## Hardware

- An Arduino-compatible board (the pin numbers in the code use `A4`/`A5`-style digital pins 18 and 19, so an Uno or Nano class board is likely).
- Five digital line sensors on pins 2, 3, 4, 5 and 6.
- Two DC motors with an H-bridge driver: left enable 10, inputs 18 and 19; right enable 11, inputs 14 and 15.
- A serial connection at 9600 baud for debug output.

## Software requirements

- Arduino IDE
- The [EnableInterrupt](https://github.com/GreyGnome/EnableInterrupt) library

## Files

| File | Purpose |
| --- | --- |
| `Advanced-Line-follower.ino` | Main sketch: PID loop, turn handling and interrupts |
| `Sensor.h` | Reads the five sensors and computes the line-position error |
| `DCMotors.h` | Motor driver wrapper (drive, turn, stop) |
| `maze_test.h` | Junction patterns for detecting a node (T-turns and U-turns) |

## Build and upload

1. Install the EnableInterrupt library from the Arduino Library Manager.
2. Open `Advanced-Line-follower.ino` in the Arduino IDE. Keep the `.h` files in the same folder.
3. Select your board and port, then upload.

The PID gains (`Kp`, `Ki`, `Kd`) and the base motor speed (`spConst` in `DCMotors.h`) were tuned by hand for one robot. Expect to retune them for yours.

## Status

The sketch is a work in progress and I have not re-tested it:

- `Advanced-Line-follower.ino` contains a stray `maze_` token near the top that stops it from compiling until it is fixed or removed.
- `maze_test.h` is not yet connected to the main loop, and the code does not yet store or replay turns.
- The sensor error and turn logic is what is implemented. The full maze-solving behaviour described above is the intended design.

## License

Apache License 2.0. See [LICENSE](LICENSE).
