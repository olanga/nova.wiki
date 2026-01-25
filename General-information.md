# Protocol Overview

See also [smee](https://github.com/smee/nova-s-custom-drills/wiki/Pongbot-Nova-S-%E2%80%90-Reverse-engineering-of-bluetooth-protocol#custom-drill-command)

## Table 1: Header Breakdown (7 bytes)

Offset | Bytes | Data Type | Value / Description
-- | -- | -- | --
0 | 1 | Hex | 0x81 Starts new custom drill, 84 change within running drill (without bytes 33445566)
1 | 1 | - | Packet length calculated as: 4+(Count×24)
2 | 1 | - | 00 - level 1, 02 - level 2 ?
3 | 1 | Hex | Mode Type: 00 (Time), 01 (Combos), 03 endless, calibration
4 | 1 | Hex | time in minutes or number of combos depending on the mode, 00 in mode 03
5 | 1 | Hex | 00 normal, 01 mirror (right/left hand)
6 | 1 | Hex | 00 - sequential, 01 - random

## Table 2: Payload Breakdown (24 Bytes per Ball)
Offset | Bytes | Data Type | Parameter | Remarks
-- | -- | -- | -- | --
0-3 | 4 | u32 | Top Motor Speed |  
4-7 | 4 | u32 | Bottom Motor Speed |  
8-11 | 4 | f32 | Height |  
12-15 | 4 | f32 | Drop Point |  
16-19 | 4 | f32 | Frequency |  
20-23 | 4 | u32 | Repetitions |  

## Formula behind spin and speed settings
Top wheel rpm    = 970 + (630.5 x Speed) + (342 x Spin)

Bottom wheel rpm = 970 + (630.5 x Speed) - (342 x Spin)

Online converter: [Converter](https://olanga.github.io/testnova/converter.html)

## Levels

Enabling "Level 2" applies a 1.2x multiplier to the RPM of both motors for every shot in the sequence. Height and Drop stay identical.

## Calibration

Left/right calibration changes drop point values by 1 or -1

Up/down calibration changes height settings values by. -1 or 1

## Drop point coverage 

It has no influence on commands being sent to the robot.

## Speed to spin dependency, Spinsight measured rps and km/s

Speed | Max Spin | rps | km/h
-- | -- | -- | --
0 | 2 | -- | --
0.5 | 3 | -- | --
1 | 4 | -- | --
1.5 | 5 | -- | --
2 | 6 | -- | --
2.5 | 7 | -- | --
3 | 8 | -- | --
3.5 | 9 | -- | --
4 | 10 | -- | --
4.5 | 10 | -- | --
5 | 9 | -- | --
5.5 | 8 | -- | --
6 | 8 | -- | --
6.5 | 7 | -- | --
7 | 6 | -- | --
7.5 | 5 | -- | --
8 | 4 | -- | --
8.5 | 3 | -- | --
9 | 2 | -- | --
9.5 | 1 | -- | --
10 | 0 | -- | --

## Predefined drills, Spinsight measured rps and km/s

Drill | Level | rps | km/h
-- | -- | -- | --
Push | 1 | 13 | 14
Push | 2 | 19 | 14
Push | 3 | 26 | 14
Drive | 1 | 13 | 19
Drive | 2 | 13 | 19
Drive | 3 | 13 | 19
Loop | 1 | 19 | 17
Loop | 2 | 26 | 16
Loop | 3 | 32 | 17

</body></html>


