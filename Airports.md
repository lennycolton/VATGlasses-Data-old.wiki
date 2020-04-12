The Airports file defines Airports for the programmes. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension. The format is as follows:

`ID|ICAO Code|Name|Latitude|Longitude|Aliases|FIR|Top-Down 1|Top-Down 2|...|Final Top-Down;Comments`

1.) `ID` - Integer value, must be unique and consecutive.

2.) `ICAO Code` - The ICAO code of the Airport.

3.) `Name` - The human-readable Name of the Airport.

4.) `Latitude` - Reference Latitude of the Airport

5.) `Longitude` - Reference Longitude of the Airport

6.) `Aliases` - A comma-delimited list, containing all start codes (other than the aerodrome ICAO) used in callsigns for aerodrome ATC positions at this airport. May be left blank.

7.) `FIR` - The ICAO code of the FIR within which the airport is located.

8.) `Top-Down Controllers` - A pipe-delimited section, allowing an Airport entry to have a variable length, above the minimum 7 sections.

_Each entry in this section references a `Controller` who may provide top-down control of the field. The `Controller`s are listed by `ID` in descending order of priority, through the format `<Pack ID>/<Controller ID>`._

_For each Airport, VATGlasses will automatically advise pilots to contact the first staffed position from the following list:_

* _Clearance Delivery (\_DEL)_
* _Ground Control (\_GND)_
* _Local Control (Tower/\_TWR)_

_If none of the above are online, VATGlasses will recommend the first staffed position in the top-down list. If none of the positions in the top-down list are staffed, the pilot is advised to monitor UNICOM (122.800)._