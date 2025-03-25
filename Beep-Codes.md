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
| Movement Timeout | short, short ||
| Calibration Timeout | short, long ||
| Motor inverted | long, short ||
| Encoder inverted | long, long ||