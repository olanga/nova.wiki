# Nova Remote: Bluetooth protocol

How the handheld remote of the Nova S Pro talks to the robot. Everything here comes from Bluetooth captures made with an nRF52840 Dongle and Wireshark, using one robot and one remote.

Each finding is marked as **confirmed** (seen directly in a capture) or **likely** (fits the captures, but not proven).

## Summary

- The remote uses Bluetooth Low Energy and the **same commands as the app** (`01`, `02`, `80`, `81`).
- **The robot connects to the remote.** With the app it is the other way round: the phone connects to the robot.
- The connection is **not encrypted**, and the remote does **not log in** (no `07`/`08`).
- The robot keeps advertising after the remote has connected, so the app may be able to connect at the same time (not tested).

## Roles

| | App | Remote |
|---|---|---|
| Who advertises | Robot (service `FEFF`) | Remote (as a keyboard) |
| Who connects | Phone | Robot |
| Commands are sent as | Write to the robot | Notification from the remote |
| Replies are sent as | Notification from the robot | Write to the remote |
| Login `07`/`08` | Yes | No |

## Advertising

The remote advertises about every 55 ms. It sends no name. Three different packets were seen:

| Data | Meaning | When |
|---|---|---|
| `02 01 05 03 19 C1 03` | Limited discoverable, type "keyboard" (`03C1`) | After switching on, while searching |
| `02 01 05 03 02 40 18` | Limited discoverable, service `1840` | For 8 to 14 s in between, reason unknown |
| `02 01 06 03 19 C1 03` | General discoverable, type "keyboard" | Likely after the robot has connected |

## Connecting

1. The remote is switched on and advertises.
2. The robot sends a connection request (interval 15 ms, timeout 3 s).
3. The remote asks for pairing (Security Request). The robot does not respond, so there is no pairing and no encryption.
4. The robot reads the list of services and characteristics. It does not read any values.
5. Both sides agree on an MTU of 247.
6. The remote asks for version and status, then wakes the robot.

From connection request to "idle" took about 6.5 s.

### How does the robot recognise its remote?

This happens before the connection, using only what the remote advertises. No key, password or login was seen.

- **Likely:** the robot has stored the remote's Bluetooth address.
- **Not ruled out:** the robot accepts any device that advertises as a keyboard.

## Services of the remote

| Handles | Service | Use |
|---|---|---|
| 0001-0009 | `1800` Generic Access | Standard |
| 000A-000D | `1801` Generic Attribute | Standard |
| 000E-0029 | `1812` Human Interface Device | Keyboard, not used by the robot in the capture |
| 002A-0034 | `02f00000-0000-0000-0000-00000000fe00` | Same service UUID as on the robot, not used in the capture |
| 0035-0046 | `FFF0` | **Commands and replies** |

Characteristics in service `FFF0`:

| Handle | UUID | Properties | Use |
|---|---|---|---|
| 0037 | `0783b03e-8535-b5a0-7140-a304d2495cb8` | Read, notify | **Remote to robot** (commands) |
| 003B | `0783b03e-8535-b5a0-7140-a304d2495cba` | Read, write | **Robot to remote** (replies) |
| 003E | `FFF3` | Write | Not used in the capture |
| 0041 | `FFF4` | Write, notify | Not used in the capture |
| 0045 | `FFF5` | Read, write | Not used in the capture |

## Commands from the remote

| Bytes | Meaning |
|---|---|
| `01 00 00` | Ask for version. Repeated after 3 s if there is no answer |
| `02 00 00` | Ask for status |
| `80 01 00 00` | Wake |
| `81 1F 00 ...` | Start drill, see below |
| `80 01 00 01` | Stop |

The app also uses `80 01 00 02` (pause) and `80 01 00 03` (continue). They have not been captured from the remote yet.

No heartbeat (`83`) was seen, even while the connection was idle for 27 s.

## Replies from the robot

| Bytes | Meaning |
|---|---|
| `00 01 1F 00 0C 03 0D` + 28 characters | Version: serial number and firmware version as text. The meaning of `0C 03 0D` is unknown |
| `00 80 00 00` | Command `80` accepted |
| `00 81 00 00` | Command `81` accepted |
| `00 02 03 00 ss 01 00` | Status, `ss` = `02` connected, `03` idle, `04` running, `05` done, `06` paused (`06` not captured here) |
| `00 05 07 00` + 7 bytes | Ball report, sent after every ball |

The first answer to `02 00 00` was `00 02 03 00 00 00 00`.

### Ball report

| Bytes | Meaning |
|---|---|
| 4-5 | Seconds since start, rounded |
| 6-7 | Repetitions completed before this ball |
| 8-9 | Balls so far |
| 10 | Position in the drill, starting at 0 |

## Example: basic drill

The start command from the remote (31 bytes):

```
81 1F 00 03 00 00 00
D9 0D 00 00  81 08 00 00  55 55 55 41  00 00 30 41  33 33 33 3F  01 00 00 00
```

| Bytes | Value | Meaning |
|---|---|---|
| `81` | | Start drill |
| `1F 00` | 31 | Length |
| `03` | | Mode: endless |
| `00 00` | 0 | Count, not used in endless mode |
| `00` | 0 | Normal order |
| `D9 0D 00 00` | 3545 | Top motor |
| `81 08 00 00` | 2177 | Bottom motor |
| `55 55 55 41` | 13.33 | Height, 50 in the app |
| `00 00 30 41` | 11.0 | Drop point, +5 in the app |
| `33 33 33 3F` | 0.7 | Balls per second, 42 BPM |
| `01 00 00 00` | 1 | Repetitions of this ball |

**Difference in the length field:** the remote counts the whole packet, including the first 3 bytes (31 for one ball). The original app counts only what follows them (28 for one ball). The robot accepts both.

### Full sequence

| Time | From | Bytes | Meaning |
|---|---|---|---|
| 0.0 s | Remote | `81 1F 00 ...` | Start |
| 0.0 s | Robot | `00 81 00 00` | Accepted |
| 0.0 s | Robot | `00 02 03 00 04 01 00` | Running |
| 1.5 s | Robot | `00 05 07 00 01 00 00 00 01 00 00` | Ball 1 |
| 3.0 s | Robot | `00 05 07 00 03 00 01 00 02 00 00` | Ball 2 |
| 4.4 s | Robot | `00 05 07 00 04 00 02 00 03 00 00` | Ball 3 |
| 5.3 s | Remote | `80 01 00 01` | Stop |
| 5.3 s | Robot | `00 80 00 00` | Accepted |
| 5.9 s | Robot | `00 05 07 00 06 00 03 00 04 00 00` | Ball 4, reported after the stop |
| 6.0 s | Robot | `00 02 03 00 05 01 00` | Done |
| 6.0 s | Robot | `00 02 03 00 03 01 00` | Idle |
