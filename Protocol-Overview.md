# Protocol Overview - probable

See also [smee](https://github.com/smee/nova-s-custom-drills/wiki/Pongbot-Nova-S-%E2%80%90-Reverse-engineering-of-bluetooth-protocol#custom-drill-command)

## Table 1: Header Breakdown

Offset | Bytes | Data Type | Value / Description
-- | -- | -- | --
0 | 1 | Hex | 0x81 Starts new custom drill, 84 change within running drill (without bytes 33445566)
1-2 | 2 | u16 | Packet LengthCalculated as: 4+(Count×24).
3 | 1 | Hex | Mode Type 0x00 (Time), 0x01 (Combos), 0x03 endless, calibration
4 | 1 | Hex | Time / time in minutes / number of combos, 00 in mode 03
5 | 1 | Hex | always 00 ? purpose unknown unknown
6 | 1 | Hex | Mode (Seq/Rand)0x00 = Sequential0x01 = Random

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

## Calibration

Left/right calibration changes drop point values by 1 or -1

Up/down calibration changes height settings values by. -1 or 1

## Drop point coverage 

It has no influence on commands being sent to the robot.





