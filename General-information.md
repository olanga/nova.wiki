# Protocol Overview

See also [smee](https://github.com/smee/nova-s-custom-drills/wiki/Pongbot-Nova-S-%E2%80%90-Reverse-engineering-of-bluetooth-protocol#custom-drill-command) for the login (handshake) and the original captures.

Tested with: serial O38250600071, hardware V01, firmware 30.0.5-30.0.6 (December 2026, test page `proto-test.html` in olanga/testnova3). Entries marked *(smee)* come from smee's notes and were not tested here; *(?)* means not confirmed.

## Commands (phone → robot)

All commands are written to characteristic `...ff01`, all answers arrive as notifications on `...ff02`.

Opcode | Command | Payload | Answer | Status
-- | -- | -- | -- | --
`01` | Version info | `01 00 00` | serial, hardware and firmware version (see below) | tested
`02` | Device status | `02 00 00` | `00 02 03 00 ss 01 00`, ss = status code | tested
`03` | Unknown, returns two numbers | `03 00 00` | `00 03 08 00` + two float32 (here 2.6 and -0.643) | tested, meaning unknown (calibration values?)
`06` | Unknown, returns one byte | `06 00 00` | `00 06 01 00 00` | tested, meaning unknown
`07` | Login: request challenge | `07 00 00 00` | serial + one-time code | *(smee)*, used by every app
`08` | Login: send MD5 answer | `08 20 00` + 32 hex chars | | *(smee)*, used by every app
`60` | Firmware update (OTA) | | | *(smee)*, **never send**
`80` | Control | `80 01 00 xx` | `00 80 00 00` | tested, see table below
`81` | Start a new drill | header + balls | `00 81 00 00` (ok) or `01 81 00 00` (error) | tested
`82` | Unknown | `82 00 00` | `00 82 00 00` (ok), nothing visible happened | tested
`83` | Heartbeat | `83 00 00` | `00 83 00 00` | tested
`84` | Change the running drill | `84` + length (2 bytes) + balls | `00 84 00 00` | tested: works without a gap
`85` | Unknown | `85 00 00` | `00 85 00 00` (ok), nothing visible happened | tested
`86` `87` `88` `8a` | Unknown | `xx 00 00` | `01 xx 00 00` (error, probably needs a payload) | tested: these opcodes exist
`89` | Unknown | `89 00 00` | `00 89 00 00` (ok), nothing visible happened | tested
`04` `09`-`1f` `8b`-`8f` | – | `xx 00 00` | no answer (probably not a command) | tested

### Control `80 01 00 xx`

Command | Meaning | Status
-- | -- | --
`80 01 00 00` | Sent after login (wake up / ready) | used by every app
`80 01 00 01` | Stop | tested. Often **one more ball** is thrown after Stop, then status 05 → 03
`80 01 00 02` | Pause | tested. Status changes to 06; the drill keeps its position
`80 01 00 03` | Continue | tested. Status 04, the drill continues where it paused, the ball counter continues

## Answers (robot → phone)

Every answer starts with `aa bb cc dd`: aa = 00 ok / 01 error, bb = opcode it answers, cc dd = length of the rest (uint16, little-endian).

### Status codes (`00 02 03 00 ss 01 00`)

Also sent by the robot on its own whenever the state changes.

Code | Meaning | Status
-- | -- | --
02 | Just connected / ready | tested
03 | Idle | tested
04 | Running | tested
05 | Drill finished or stopped (followed by 03) | tested, this is the "done" message
06 | Paused | tested

### Ball report (`00 05 07 00 ...`), sent after every ball

Bytes | Meaning | Status
-- | -- | --
4-5 | Seconds since start (uint16) | tested at 30 / 60 / 90 BPM
6-7 | Current repetition (combo), counting from 0 (uint16) | tested
8-9 | Balls thrown so far in this drill (uint16) | tested
10 | Position of the ball in the sequence (0 = first) | tested

Example, 2 balls left/right: `0005070003000100030000` = 3 s, repetition 1 (the second), ball 3, position 0.

### Version info (`00 01 1f 00 ...`)

`0c 03 0d` = lengths of the three texts that follow: serial (12), hardware (3), firmware (13).
Example: `O38250600071` + `V01` + `30.0.5-30.0.6`.

## Table 1: Header Breakdown (7 bytes) of `81`

Offset | Bytes | Data Type | Value / Description
-- | -- | -- | --
0 | 1 | Hex | `81` start new drill (`84` = change running drill, see below)
1-2 | 2 | uint16 LE | Length of the rest: 4 + balls × 24. Byte 2 is the high byte, so it is 00 for up to 10 balls. Tested: byte 2 = 01 → error, 02 → connection lost. **Not** a level.
3 | 1 | Hex | Mode: `00` minutes, `01` repetitions (combos), `03` endless (until Stop)
4-5 | 2 | uint16 LE | Minutes (mode 00) or repetitions (mode 01), 0 in mode 03. Tested: byte 5 = 01 with byte 4 = 03 played far more than 3 repetitions, consistent with 0x0103 = 259. (It is **not** a mirror flag.)
6 | 1 | Hex | `00` sequential, `01` random

### Modes (tested)

* **Minutes (00):** 1 minute = 60 balls at 60 BPM, then the robot stops by itself (status 05 → 03).
* **Repetitions (01):** the robot repeats the whole sequence the given number of times **without any gap** between repetitions.
* **Endless (03):** plays until Stop.

### Random (byte 6 = 01, tested)

Each ball is picked **at random from the sequence**, with repeats possible. Example with 3 balls, 6 repetitions: `[0,0,1] [0,2,0] [2,1,0] [2,1,1] [0,0,2] [0,1,0]`. This is not a shuffle (each ball once per repetition).

### Number of balls per drill (tested)

Balls in packet | Packet size | Result
-- | -- | --
5, 8, 9 | 127 / 199 / 223 bytes | all balls played
10 | 247 bytes | not reliable: only the first 8 (first test) or 9 (second test) played, no error
11 | 271 bytes | error `01 81 00 00`
15, 20 | 367 / 487 bytes | write fails, connection lost

So the robot plays **at most 9 balls** per drill. A 10th ball is never played.

## Table 2: Payload Breakdown (24 Bytes per Ball)
Offset | Bytes | Data Type | Parameter | Remarks
-- | -- | -- | -- | --
0-3 | 4 | u32 | Top Motor Speed |  
4-7 | 4 | u32 | Bottom Motor Speed |  
8-11 | 4 | f32 | Height |  
12-15 | 4 | f32 | Drop Point |  
16-19 | 4 | f32 | Frequency |  
20-23 | 4 | u32 | Repetitions |  

## Change a running drill (`84`, tested)

Format: `84`, length of the balls (uint16 LE, balls × 24), then the balls (same 24-byte format, no mode bytes).
Example, one ball moved to drop -6 while the drill runs endless: `84 18 00 50100000 f80a0000 00002041 333353c1 0000803f 01000000`.
The robot switches to the new values from the next ball on, **without a gap or restart**; the ball counter continues.

## Timing (tested at 30, 60, 75 and 90 BPM)

* The first ball comes **one ball interval + about 0.06 s** after the robot accepted the drill (60 BPM: about 1.05 s).
* Ball interval: as set, ±30 ms.
* The status 05 ("done") comes about 0.1 s after the last ball.
* Sending one repetition per packet and waiting for "done" adds about **0.2 s** per repetition (60 BPM: 8 balls in 10 s instead of 10). Mode 01 / 03 avoids this.

## Formula behind spin and speed settings
Top wheel rpm    = 970 + (630.5 x Speed) + (342 x Spin)

Bottom wheel rpm = 970 + (630.5 x Speed) - (342 x Spin)

Online converter: [Converter](https://olanga.github.io/testnova/converter.html)

## Levels

Enabling "Level 2" applies a 1.2x multiplier to the RPM of both motors for every shot in the sequence. Height and Drop stay identical. (Levels are calculated by the app; there is no level byte in the header.)

## Calibration

Left/right calibration changes drop point values by 1 or -1

Up/down calibration changes height settings values by. -1 or 1

## Drop point coverage 

It has no influence on commands being sent to the robot.

## Open questions

* `03`: what are the two numbers (2.6 / -0.643)? Idea: change the calibration in the official app and read `03` again.
* `06`: what does the single byte mean?
* `82`, `85`, `89` accept an empty payload, `86`, `87`, `88`, `8a` answer error: which payload do they expect?
* Bytes 5-6 of the status message are always `01 00`.
* Is the repetition count really 2 bytes? (Test: byte 4 = 00, byte 5 = 01 should give 256 repetitions.)

## Speed to spin dependency, Spinsight measured rps and km/h (backspin)

Speed | Max Spin | rps | km/h
-- | -- | -- | --
0 | 2 | -- | --
0.5 | 3 | -- | --
1 | 4 | -- | --
1.5 | 5 | 28 | 13
2 | 6 | 36 | 17
2.5 | 7 | 43 | 19
3 | 8 | 52 | 20
3.5 | 9 | 56 | 23
4 | 10 | 61 | 24
4.5 | 10 | 66 | 25
5 | 9 | 59 | 29
5.5 | 8 | 53 | 29
6 | 8 | 53 | 33
6.5 | 7 | 46 | 34
7 | 6 | 42 | 36
7.5 | 5 | 33 | 39
8 | 4 | 28 | 40
8.5 | 3 | 21 | 42
9 | 2 | 16 | 46
9.5 | 1 | 13 | 47
10 | 0 | 0 | 48

## Predefined drills, Spinsight measured rps and km/h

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
