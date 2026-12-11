# 5-IR Sensor Array Line Follower

Arduino line-following robot controller using a 5-channel digital IR sensor array and dual PWM-controlled DC motors (`simple_line_follower.ino`).

## Overview

The controller reads five active-low IR sensors (`0` = black line detected, `1` = white surface) and drives two DC motors through an H-bridge motor driver (`e1`/`e2` PWM enable pins and `m1`–`m4` direction pins), handling straight tracking, gentle turns, sharp pivot turns, and all-black stop conditions.

## Pinout

| Component | Arduino Pin | Notes |
| --- | --- | --- |
| Right Motor (`m1`, `m2`, `e1`) | `4`, `7`, `9` (PWM) | `MA1`, `MA2`, `EA` |
| Left Motor (`m3`, `m4`, `e2`) | `3`, `2`, `10` (PWM) | `MB1`, `MB2`, `EB` |
| IR Array (`ir1`–`ir5`) | `A0`–`A4` | Left-most (`A0`) to right-most (`A4`) |

## Usage

1. Open `simple_line_follower.ino` in the Arduino IDE.
2. Adjust the PWM speed (`analogWrite(e1, 255)`) if needed for your track and battery voltage.
3. Upload to your Arduino board.
