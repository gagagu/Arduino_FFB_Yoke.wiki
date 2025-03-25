If the Juper on the Mainboard is set than the Yoke is able to give beep codes for error detection like Motherboards on PC do.
Atm. the beep codes will occur on a faulty calibration process.

### SOS
An error on calibration will indicate by a an SOS beep code (short, short, short, long, long long, short, short ,short),
following by a two part beep code sequence.

### Part 1
Will decribe on which axis the error occurs

| Axis | Beep Code |
|------|-----------|
| Roll | low, high |
| Pitch | high, low |

### Part 2
Will descripe which error occurs

| Error| Beep Code | Description |
|------|-----------|--------|
| Movement Timeout | short, short | The motor should move, but it does not do so for a certain period of time. |
| Calibration Timeout | short, long | The entire calibration takes too long and is aborted. Morot or sensor errors? |
| Motor inverted | long, short | Axis moves to the wrong direction. Invert motor connections. |
| Encoder inverted | long, long | Encoder counts to the wrong direction. Invert A nd B line of Encoder. |