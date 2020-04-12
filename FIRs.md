The FIRs file defines FIRs for the program. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension. The format is as follows:

`ICAO Code|Oceanic?|Extension?|Label Latitude|Label Longitude|Coordinate Pair 1|Coordinate Pair 2|...|Final Coordinate Pair`

1.) `ICAO Code` - The ICAO code of the FIR.

_Used in the FIR label._

2.) `Oceanic`? - Must be a `0` or a `1`. `1` indicates an oceanic FIR. `0` indicates a domestic FIR.

_A domestic FIR's label contains its ICAO code only. An oceanic FIR's label contains the its ICAO code, followed by ` Oceanic`_

3.) `Extension`? - Must be a `0` or a `1`. `1` indicates an extension FIR. `0` indicates a normal FIR.

_For most FIR definitions, this should be set to `0`. Extension FIRs are identical to normal FIRs but the ICAO code of the FIR is not displayed. This is primarily used for wrapping around the anti-meridian._

4.) `Label Latitude` - The latitude where the FIR label should be situated on the map.

5.) `Label Longitude` - The longitude where the FIR label should be situated on the map.

6.) `Coordinate Pairs` - A pipe-delimited section, containing the decimal degree coordinates of the corners of the FIR. Each coordinate is a comma-delimited list, containing two values, latitude and longitude.

_Example:_

_-2.000000,44.000000|10.700000,60.000000|-10.000000,60.000000|-10.000000,45.000000|-10.333333,44.000000_