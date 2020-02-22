The Airports file defines Airports for the programmes. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension. The format is as follows:

`ID|ICAO Code|Name|Latitude|Longitude|Aliases|FIR|;Comments`

1.) `ID` - Integer value, must be unique and consecutive.

2.) `ICAO Code` - The ICAO code of the Airport.

3.) `Latitude` - Reference Latitude of the Airport

4.) `Longitude` - Reference Longitude of the Airport

5.) `Aliases` - A comma-delimited list, containing all start codes (other than the aerodrome ICAO) used in callsigns for aerodrome ATC positions at this airport. May be left blank.

6.) `FIR` - The ICAO code of the FIR within which the airport is located.