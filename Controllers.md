The Controllers file defines all valid positions for the sector pack. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension. The format is as follows:

`ID|Start|End|Frequency|FIR|Callsign;Comments`

1.) `ID` - Any string value. Must be unique, not required to be sorted or contiguous.

2.) `Start` - The section of the logon callsign before the first `_` character.

3.) `End` - The section of the logon callsign after the final `_` character.

4.) `Frequency` - The primary frequency of the position, recorded as a decimal value with 3 decimal places. Used to differentiate between multiple positions with the same start/end combination. A value of 199.998 will result in the position being ignored.

5.) `FIR` - The code of FIR within which the position lies (Must match a code from the [FIRs](FIRs) file.

6.) `Callsign` - The radio callsign of the position.